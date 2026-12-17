# Edit conflicts (`ctrl+e` while someone else edits)

Learning doc + design record. Status: **direction agreed**; presentation decided (git-style markers, 2026-12-14); details open.

---

## 1. The problem

`ctrl+e` opens a page's markdown in `$EDITOR`. You might be in there for minutes. If a teammate
edits the same page in that time and we then save your file as the whole page body, **their edit is
silently erased**.

## 2. Requirements (from discussion)

- Tell the user when the page changed while they were editing.
- Keep **both** people's work. "Overwrite theirs" / "discard mine" alone are not acceptable choices.
- Apply your changes automatically when they don't collide with theirs.
- When they do collide: keep your version safe, take the fresh Notion version, and let you resolve
  it by hand. The app doesn't need to track whether you resolved it "correctly".

## 3. The three versions

Every conflict involves three texts:

| Name       | What it is |
|------------|-----------|
| **base**   | the page as it was when you pressed `ctrl+e` (we save a snapshot + its stamp) |
| **mine**   | your file when you close the editor |
| **theirs** | the page as it is in Notion right now |

Comparing **base → mine** tells us what *you* changed. Comparing **base → theirs** tells us what
*they* changed. This is a **three-way merge** — the same thing `git merge` does for files.

- Changes in **different places** → both can be applied: a **clean merge**.
- Changes to the **same lines** → a **conflict**: only a human can decide.

## 4. Save flow (proposed)

```
editor closes
  │
  ├─ mine == base? ── yes ──► nothing changed, nothing to save
  │
  ▼
save "mine" to a local draft file (always — your work is never only in memory)
fetch theirs (current markdown + stamp)
  │
  ├─ theirs == base? ── yes ──► no one else edited → save mine → delete draft → done
  │
  ▼
three-way merge(base, mine, theirs)
  │
  ├─ clean ──► prompt:  "@alex edited this page while you were editing (14:03).
  │                       Your changes don't overlap with theirs."
  │                      [s] save merged   [r] review merged in editor   [c] cancel (keep draft)
  │
  └─ conflicts ──► prompt: "@alex edited this page while you were editing.
                            2 places conflict with your changes."
                           [r] resolve in editor   [c] cancel (keep draft)
                       → opens a file with both versions marked (see §5);
                         on close, run this same flow again (someone may have edited meanwhile)
```

Saving the result: either send the whole merged body (`replace`-style) or translate the diff into
targeted `update_content` find/replace operations. Note: Notion's `update_content` **applies the
operations that match and skips the rest** (reported as `no_match` warnings), which could leave a
half-applied edit — so the merge happens **locally** first, and we only send a result we've already
verified. Exact request shape to finalize when implementing.

Small remaining race: someone could edit between our final check and our write. The window is
a fraction of a second; we accept it (Notion has no "save only if unchanged" option that we've found).

## 5. Presenting a conflict — options

**A. Conflict markers in one file (how git does it).** Your editor opens the merged page; only the
conflicting spots show both sides:
```
<<<<<<< mine
Export realms one at a time, newest first.
=======
Export realms in parallel, max 3 at once.
>>>>>>> theirs (@alex, 14:03)
```
You keep/combine what you want, delete the markers, save. If markers remain, the app warns before
saving. Familiar to developers; everything non-conflicting is already merged.

**B. Two files (your original idea).** Open the fresh Notion version in the editor; your version is
saved alongside as a draft file (path shown), and you copy your changes in by hand.
Simple to understand, but you redo all your non-conflicting changes by hand too.

**Decision (2026-12-14): A — git-style conflict markers.** The draft file from step 4 is kept until
a save succeeds, so B remains available as a manual fallback.

## 6. Open questions

1. ~~A vs B~~ → A (decided). Marker labels: who/when on the `theirs` side (proposed).
2. ~~Where drafts live~~ → a `drafts/` folder in the app's **data** dir (decided 2026-12-14), not the
   cache dir — OSes may clear caches, and drafts must never be silently deleted.
   (`~/Library/Application Support/notion-pm/drafts/` on macOS, `~/.local/share/notion-pm/drafts/` on Linux.)
   Still open: listing/recovering drafts from inside the TUI.
3. ~~Whole-body vs `update_content`~~ → **merge locally, write the whole body** (decided 2026-12-14).
   Pre-write check compares **content**, not the stamp: re-fetch the markdown and confirm it's
   identical to the `theirs` we merged against (a stamp check would miss same-minute edits). If it
   differs, run the merge flow again.
4. ~~Warn before opening the editor?~~ → **No** (decided 2026-12-14). The "recently edited"
   indicator already shows it; warn only at save time.
