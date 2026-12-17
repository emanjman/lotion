# How notion-pm caches page content

Learning doc + design record. Status: **in discussion** (not locked).
Scope: page **bodies** (markdown) of leaves — issues and notes. Properties come from list queries
and aren't cached here (yet; see "Later").

---

## 1. Why cache at all

Fetching one page body = one HTTP request to Notion: ~200–800 ms of waiting, and it spends rate
limit (≈180 requests/min per token on non-Business plans). Most of the time you're re-opening a
page that hasn't changed. A cache is a saved copy we can reuse instead of asking again.

## 2. The version stamp: `last_edited_time`

Every Notion page has `last_edited_time`. It changes whenever the page is edited.
The **list query** (the one that fills the left pane) already returns it for every row — so one
cheap request gives us the version stamp of every visible page.

Compare stamps → know whether our saved copy is still current, without downloading the body.

### ⚠ It's rounded down to the minute (verified)

**The explanation that made it click (the walkthrough):**

Two different times are involved:
- **the stamp** (`last_edited_time`) — Notion's record of *when the page was last edited*, kept
  only to the minute (14:02:05 and 14:02:55 both read `14:02`);
- **the fetch time** (`fetched_at`) — our record of *when we downloaded our copy*, to the second.

The stamp only changes when someone edits. Visit a page 100 times with nobody editing and it says
`14:02` every time — correct, and those visits are cache hits.

The problem, as a story (you and a teammate on the same note):

| Time     | What happens                       | Stamp Notion reports | Our copy |
|----------|------------------------------------|----------------------|----------|
| 14:02:05 | Teammate edits                     | `14:02`              | —        |
| 14:02:20 | You open it; we download it        | `14:02`              | has the 14:02:05 edit |
| 14:02:40 | Teammate edits **again**           | still `14:02`        | **missing** this edit |
| 14:05    | You come back to the note          | `14:02`              | stamps match → looks current, but isn't |

The 14:02:40 edit didn't move the stamp because it was in the same minute. Comparing stamps alone,
we'd never notice it.

The fix — compare our fetch time to the stamp:
- fetched in a **later minute** than the stamp → **confirmed**: any edit after our download would
  have moved the stamp to a later minute, so a matching stamp really means "unchanged";
- fetched in the **same minute** as the stamp → **unconfirmed**: someone may have edited later in
  that minute without moving the stamp.

What happens to an unconfirmed copy: nothing is queued, no timer. Views still within that minute
show the copy with no request (a download during that minute would be just as uncertain). The first
view at/after the next minute downloads once → confirmed, and it now includes any missed edit.
In the story above, your 14:05 visit does that one download and picks up the 14:02:40 edit.

**Analogy first.** Imagine a document that's stamped only with the *date* it was last edited, never
the time. You photocopy it on Monday at 10:00; it says "last edited: Monday". Someone edits it
Monday at 15:00 — it still says "last edited: Monday". Looking only at the stamp, your 10:00 copy
looks current, but it isn't. Now suppose instead you'd made your copy on **Tuesday**: any Monday
edit is already in your copy, and any edit after your copy would change the stamp to Tuesday or
later. So a copy made on a *later day* than the stamp can be trusted; a copy made on the *same day*
can't. Notion's stamp is the same idea with **minutes** instead of days.

Notion rounds `last_edited_time` (and `created_time`) **down to the minute** for pages, databases
and blocks (Notion changelog, June 2021). So `14:02:05` and `14:02:55` both read `14:02:00`.

The trap: we fetch a body at 14:02:10 (stamp `14:02`). Someone edits at 14:02:40. The stamp is
still `14:02` → we'd think our copy is current and never notice the edit.

**Fix — "confirmed" vs "unconfirmed" entries.** Alongside each saved copy we store `fetched_at`
(taken from the HTTP response's `Date` header, i.e. Notion's clock, so a wrong laptop clock can't
fool us):

- If `fetched_at` is in a **later minute** than `last_edited_time` → **confirmed**. Any edit after
  our fetch would land in a later minute and bump the stamp, so a matching stamp really means
  "unchanged".
- If `fetched_at` is in the **same minute** as `last_edited_time` → **unconfirmed**. Treat it as
  stale the next time the page is viewed (show it, but revalidate). After that refetch (now in a
  later minute) it becomes confirmed.

Cost: at most one extra fetch for pages edited within the last minute. Correctness: no missed edits.

To verify empirically once we have workspace access: that editing a page's **body** (not just its
properties) bumps the page's `last_edited_time`.

## 3. What's stored

```
key:   page ID
value: {
  last_edited_time  // stamp of the version we saved
  fetched_at        // Notion server time of our fetch (from HTTP Date header)
  markdown          // the body
}
```

## 4. Two layers: memory and disk

| Layer  | What it is | Lives | Speed |
|--------|-----------|-------|-------|
| Memory | a Go `map[pageID]entry` inside the running app | until the app quits | nanoseconds, no I/O |
| Disk   | files under the OS cache dir (`~/Library/Caches/notion-pm/` on macOS, `~/.cache/notion-pm/` on Linux) | across restarts | sub-millisecond to a few ms, plus decoding |

Lookup order: **memory → disk → network.**

**In plain terms:** the memory layer is just a variable in the program — e.g. a field on the model
like `bodies map[string]entry`. The legacy app already did this informally: each note list item
held its fetched markdown in a field, and the view rendered from that field. What's new is the
disk layer underneath it, and the rules (stamps, confirmed/unconfirmed) that decide when a saved
copy can be trusted.

### Why both, if disk already survives restarts?

Disk is the source of truth for the cache; memory is a fast working copy of the part you're using
right now. Memory earns its place because:

1. **Rendering happens constantly.** Bubble Tea redraws the view on every keypress, tick and
   message. The view needs the current note's markdown — and ideally its already-*rendered*
   (styled, wrapped) text — every frame. Reading a file and parsing it each redraw would be
   wasteful and could stutter; reading a map is free.
2. **It can hold things disk shouldn't.** E.g. the rendered output for the current pane width,
   or "fetch in flight" flags. Those are only meaningful while the app runs.
3. **Disk is touched only at the edges.** Read from disk once, the first time a page is needed
   this session (that's the "promote to memory" step). Write to disk once, when a fresh body
   arrives. Everything in between is memory.

Analogy: disk is your notebook in the bag; memory is the page open on your desk. You don't re-pull
the notebook out of the bag every time you glance at it.

Could we skip memory and read disk every time? It would work at small scale — but we'd be paying
I/O and decode cost on every redraw for no benefit. Could we skip disk? Yes, but every launch
would start empty and re-download everything.

## 5. The flow when you land on a page

```
cursor rests on a page for ~150 ms
        │
        ▼
 in memory? ──no──► on disk? ──no──► MISS: show properties + spinner, fetch body
    │yes               │yes                                   │
    ▼                  ▼ (load into memory)                    ▼
 compare stamps (cached last_edited_time vs list query's, + confirmed?)
    │
    ├─ fresh & confirmed ──► HIT: render instantly, no request
    │
    └─ stale / unconfirmed ─► STALE-WHILE-REVALIDATE:
                              render old copy now + "refreshing" indicator,
                              fetch body, swap in new copy, save to memory + disk
```

### What "show it, then refetch in the background" means

Concretely, for a stale or unconfirmed entry, at the moment you land on the page:

```
t = 0 ms     render the cached (old) markdown right away + a small "↻ refreshing" mark
             and fire the fetch as a tea.Cmd (Bubble Tea runs it on another goroutine)
t = 0–600 ms you can keep reading / scrolling / moving — the UI isn't waiting on anything
t ≈ 600 ms   the fetch's result arrives as a message → Update() swaps in the new markdown,
             removes the mark, saves to memory + disk
```

"In the background" = the request runs while the UI stays fully usable, instead of the pane
showing a spinner until the network answers. If the new body is identical, nothing visibly
changes except the mark disappearing. If you've moved to another page by the time it arrives,
the result still updates the cache (keyed by page ID) — it just isn't on screen.

The same flow serves prefetch (current + 2 ahead + 1 behind), except prefetches don't show
anything — they just fill the cache.

Note: "unconfirmed" is **internal bookkeeping**, not a claim that someone is still editing. It only
means "this copy was downloaded in the same minute as the last edit, so recheck it once that minute
is over". The user normally never sees it. (A visible "recently edited by someone else" indicator is
a separate feature — see `spec.md` §4.1.)

Note: the refetch is not scheduled on a timer. Nothing happens at 14:03:00 by itself. The next
time you *view* the page (or it's prefetched) after the minute has ended, that view does the one
confirming fetch.

### Why not just compare the content instead?

Comparing the actual markdown is 100% reliable — but to compare it you have to **download it**,
and avoiding that download is the whole point of the cache. The stamp is free (it comes with the
list query we already make); the content isn't. Notion doesn't offer a content hash/ETag we could
check cheaply instead (none found).

So each check is used where its cost fits:
- **Browsing (read cache):** happens constantly → use the free stamp + the confirmed/unconfirmed
  rule. The one "confirming" download *is* effectively a content check.
- **Saving (edit conflicts):** happens rarely and must be exactly right → pay one request and
  compare content (see `edit-conflicts.md`).

### Avoiding repeated refetches of the same page

Rules that cap how often one page can be refetched:

1. **One in flight per page.** If a fetch for page X is already running, don't start another;
   the running one will update the cache for everyone.
2. **Unconfirmed → at most one more fetch, after the minute ends.** An unconfirmed entry
   (fetched in the same minute as its stamp) is **not** refetched again during that same minute,
   because a fetch made inside that minute can't confirm anything either. The first view *after*
   the minute boundary refetches once → the entry becomes confirmed (or picks up the edit).
   Worst case per page: the original fetch + one confirming fetch.
   Trade-off: someone else's edit made in that same minute can show up to ~60 s late.
3. **Explicit refresh always fetches.** A manual refresh key bypasses all of the above.

Example: you view note X five times between 14:02:10 and 14:02:50 (stamp `14:02`):
fetch at 14:02:10 → unconfirmed; views at :20, :30, :40, :50 render from memory with no request;
first view at/after 14:03:00 → one fetch → confirmed. Total: 2 requests, not 5.

### Important limit: the cache is only as fresh as the last list query

The stamps we compare against come from the **list query**. If the list was loaded 20 minutes ago,
its stamps are 20 minutes old, and the cache check can't see edits made since. So *when the list
query is re-run* (on view switch? on a timer? manual only?) decides how fresh the app is overall.
→ Decided direction: user-selectable refresh mode — see `spec.md` §6 "List refresh".

## 6. Housekeeping (the easy-to-forget parts)

- **Our own edits.** After `ctrl+e` → save, the PATCH response returns the updated markdown.
  Store it immediately so we don't refetch what we just wrote. Mark it **unconfirmed** (we don't
  get the new page stamp from that response); the next list query provides the new stamp.
- **Deleted / trashed pages.** If a page disappears from list results (or comes back with
  `in_trash: true`), delete its cache entry.
- **Size cap.** Cap total disk usage (e.g. 50 MB, TBD). When over, evict least-recently-viewed
  entries first (LRU).
- **Format/version changes.** Store a cache schema version; if the app's format changes, wipe the
  old cache instead of misreading it.
- **Per-workspace / per-user separation.** Key the cache directory by workspace (and user), so two
  tokens or workspaces never see each other's content.
- **Privacy.** Cached markdown is plaintext on disk with the user's file permissions (0600/0700).
  Provide a `--clear-cache` command.
- **Corruption.** A file that fails to decode is treated as a miss and deleted — never crash on it.

## 7. Open questions

1. Disk format: one JSON file per page (simple, easy to inspect/delete) vs a single embedded DB
   file (fewer files, atomic writes). Leaning: one file per page to start.
2. Size cap value.
3. List refresh policy: when do we re-run list queries to get fresh stamps (view switch, timer,
   manual refresh, on focus regain)? Each re-run costs one query per list (~3 req/s limit).
4. Cache list query results too, for an instant first paint on launch? (Same
   stale-while-revalidate idea, applied to the left pane.)
