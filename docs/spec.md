# lotion (working name) — spec

Living document. Records what we've **decided**, what's **open**, and what's **parked**.
No source code is written until a section is marked *locked* and explicitly approved.

Reference implementation: `../notion-pm-legacy` (Go + Bubble Tea). We keep its concept and feel,
not its code.

---

## 1. Purpose

A keyboard-first TUI over a Notion workspace that models Linear-style project management.
The Notion workspace is meant to become a shareable template; this TUI is the developer-workflow
companion to it.

## 2. Domain model

```
Project ─┬─ Phase ─┬─ Milestone ── Issue
         │         └─ Note
         ├─ Milestone (phase-less) ── Issue
         └─ Note (phase-less)

Sprint ── Issue   (cross-project; an issue belongs to at most one sprint at a time)
```

| Entity    | Kind      | Has page body in TUI | Notes |
|-----------|-----------|----------------------|-------|
| Project   | container | no                   | `Description` property |
| Phase     | container | no                   | the project's "identity" at a point in time (e.g. `v2 · Opus`); `Description` property |
| Milestone | container | no                   | a feature goal; may be phase-less; `Description` property |
| Sprint    | container | no                   | time window; cross-project; `Goal`/`Description` property |
| Issue     | **leaf**  | **yes**              | smallest unit of work; one assignee |
| Note      | **leaf**  | **yes**              | free-form docs; under a project, optionally scoped to a phase |

- **Leaves** (issues, notes): the page is opened first (a dialog in Plan and Sprint, the right pane
  in Notes); the body is then editable with `e` (§4). There is no edit key outside an open page.
- **Containers**: scope their children. The TUI shows their `Description` property only; it never
  loads or edits their page body (in the Notion GUI those bodies hold linked database views, which
  don't round-trip through markdown). Containers have no body to edit, but their properties can be
  edited and they can be created and deleted (§4).

Exact property names/types: see [`schema.md`](schema.md) (read 2026-12-14). Proposed template
changes in `schema.md` §3 are pending approval.

## 3. Views & layout

Three top-level views, switched with number keys:

| Key | View   | Scope                         |
|-----|--------|-------------------------------|
| `1` | Plan   | current project + phase       |
| `2` | Sprint | selected sprint (cross-project)|
| `3` | Notes  | current project + phase       |

- Plan and Notes **share** the selected project + phase.
- Header shows current context only, e.g. ` Keycloak Migration › v2 · Opus        1 Plan · 2 Sprint · 3 Notes`.
- **No horizontal strips.** Project and phase are chosen from a vertical **picker** overlay.
  Milestones (Plan) and sprints (Sprint) are a persistent left pane, not pickers.
- Principle, applied in all three views: *containers/list on the left, the selection on the right.*
- A fourth "My Issues" view was considered and dropped (2026-12-16): Sprint filters to your own
  issues with `m` instead (§3.4).
- No kanban board.

### 3.1 Pickers (decided in principle; keys tentative)

One reusable overlay component: vertical list, type-to-filter, `enter` commit, `esc` cancel.
Nothing reloads until commit.

| Key (tentative) | Picks | Available in |
|-----------------|-------|--------------|
| `p`     | project | Plan, Notes |
| `space` | phase | Plan, Notes |

Phase picker includes a **General** entry = phase-less milestones and notes.
There is no sprint picker: sprints are the left pane of the Sprint view (§3.4).

### 3.2 Plan (layout decided: G; refined 2026-12-16 — see [`ui-discussion.md`](ui-discussion.md))

- **Left pane: milestones** of the current phase, grouped by the `Active state` formula
  (Active / Idle / Done); groups toggle with `enter`. Each row: name, progress bar and a percentage
  from the `Issue completion` rollup (a 0 to 1 number, so there is no `done/total`).
- **Right pane: the selected milestone's issues**, grouped (`g` cycles status / assignee /
  priority). The milestone's `Description` is a dim block at the top. Rows: `ISS-n`, status
  diamond, title, tag, priority, assignee.
- `l` on an issue opens its page (properties, divider, markdown body) in a centered **dialog**;
  `h`/`esc` closes it back to the same cursor.
- Phase is the only picker (`space`); milestones are persistent content, not a scope.
- Pane visibility follows terminal width (§3.5). Lists are read-only (§4).
- Open: Plan prefetch policy (no body is visible while scrolling, so fetch on dialog open or after
  a longer settle), dialog size, `j`/`k` scroll vs next/previous issue inside the dialog.

### 3.3 Notes (decided in principle)

- Left: notes for the selected phase (or General).
- Right: **properties header**, divider, then **markdown body**.
- Header renders immediately from the list query; body fills in when loaded.
- `l`/`enter` opens the page. While it is open: `h`/`l` move across the properties, `j`/`k` scroll,
  `e` edits the body in `$EDITOR`, `esc` returns to the list (§4).
- Layout options N1 (list | content pane), N2 (list | page dialog, like issues) and N3 (recency
  groups | content pane) are in `ui/layouts-v2.html`: **open**. Also open: sort order, where the
  refreshing and "recently edited" indicators sit, which properties show in the header.

### 3.4 Sprint (decided 2026-12-16; mockup `ui/layouts-v2.html`)

- **Left pane: sprints**, grouped **Active** (pinned first), **Planned** (nearest first) and **Done**
  (most recent first). The group is **computed in the app** from today's date and the `Date window`.
  There is no status property to read, and the Notion `Active state` formula is not used.
- **Done is paged:** the most recent few are shown, then a "+ load more" row fetches older ones,
  newest to oldest. Groups toggle with `enter`. Several sprints can be active if windows overlap.
- Each sprint row shows its dates and a progress bar from the `Issue completion` rollup on Sprints
  (added 2026-12-16), so no issues have to be fetched just to draw the list.
- **Right pane: the selected sprint's issues** for everyone, with the sprint `Description` (the
  goal) at the top. `g` cycles grouping (now/next/later, status, project, assignee). Group headers
  show a progress bar and `done/total`. `{` and `}` jump between groups.
- `m` filters to your own issues. It is a filter on this view, not a separate view. A dedicated
  "My Issues" view was considered and dropped (2026-12-16) so nobody wonders where to find their work.
- `g`, `m` and `{`/`}` act only when the right pane has focus.
- `l` on an issue opens the page dialog, showing the issue's location (project › phase ›
  milestone). `o` jumps to the issue in Plan (tentative).
- Sprint stats (dates, `done/total`) in the header, goal at the top of the issues pane: shown in the
  mockup, awaiting confirmation.
- Open: **sprint planning**, i.e. how issues are moved into and out of sprints (§9).

### 3.5 Responsive panes, status marks, key hints (decided 2026-12-16)

- **Panes follow the terminal width; nothing is toggled by hand.** Wide enough for two panes
  (about 100 columns; threshold to tune): left and right side by side. Too narrow: one pane at a
  time, the one with focus. `l` shows the right pane and `h` goes back to the left. The right
  pane's title carries the selected milestone or sprint so context isn't lost.
- **Status is a colored diamond (`◆`) and nothing else:** backlog gray, todo blue, in progress
  yellow, in review purple, done green, canceled pink. An icon-style alternative is in
  [`backlog.md`](backlog.md).
- **Key hints in the help bar** name the action and highlight the key's letter inside the word,
  for example the `e` in "edit". When the key isn't a letter in the word (`j/k`, `enter`), the key
  is shown next to the label. The bar changes with the focused pane.

## 4. Editing

- Built-in vim editor: **dropped**.
- **Lists are read-only** (decided 2026-12-16). In every view a list is for navigation only; there
  are no edit keys on list rows. To change anything you **open it first**, so you can see what you
  are editing.
- **Page content** (issues, notes): open the page, press `e` → `$EDITOR` on a temp `.md` file → on
  exit, PATCH only if the file changed → delete temp file. **`ctrl+e` is removed.**
- **Properties** (issues, notes): edited from the open page (decided 2026-12-16, "Option A"). In
  the properties header the editable fields are shown in vivid colors and the read-only ones muted.
  While a page is open: `h`/`l` move across the editable properties, `enter` edits the selected one
  (a small picker, or a text input for the name), `j`/`k` scroll the body, `e` edits the body, and
  **`esc` closes** (`h` no longer closes). The same rule applies to a note's content pane.
- **Containers** (projects, phases, milestones, sprints): can be created, renamed, edited and
  deleted from the TUI. Where those keys live is **open**.
- **Every delete opens a confirmation dialog** that makes the user answer yes or no. The legacy
  behavior (highlighting the row) is dropped. A stricter, configurable confirmation (type the name
  or ID, per entity type) is in [`backlog.md`](backlog.md).

### 4.1 Concurrent edits — **open**

- **"Recently edited" indicator (proposed, user's idea):** list rows already carry
  `last_edited_time` + `last_edited_by`. If someone *else* edited a leaf within the last few
  minutes, show e.g. `✎ 1m ago · @alex` in the row/header — a heads-up that the page is in flux.
  This is a user-facing feature, separate from the cache's internal confirmed/unconfirmed flag.
- **"Recently edited" indicator: agreed.** Exact display (row glyph vs header line, time window) open.
- **Save conflicts: direction agreed** — notify, never lose either side, auto-merge non-overlapping
  changes, hand-resolve real conflicts. Design + options: [`edit-conflicts.md`](edit-conflicts.md).

## 5. Content loading

- **Only** the markdown endpoint for page bodies (`GET /v1/pages/{id}/markdown?markdown_version=v2`).
  No recursive block-tree fetching anywhere.
- Properties come from data source queries and render immediately.
- **Prefetch window:** current item, then 2 ahead (in direction of travel), then 1 behind.
- **Settle delay:** cursor must rest ~150 ms before anything is fetched; requests for rows the
  cursor has left are dropped from the queue.
- **Unknown/truncated blocks:** truncation only happens above ~20,000 blocks per page, so it's
  effectively never for notes/issues. Unknown blocks also appear for content the token can't access.
  Strategy: render what arrived with `<unknown>` shown as a placeholder line; for truncation,
  fetch each `unknown_block_ids` subtree in the background and splice it in at its placeholder.
  Permission-unknowns stay as placeholders.

## 6. Caching — **in discussion**

Full design + explainer: [`caching.md`](caching.md).

Summary: page bodies cached by page ID with `last_edited_time` as the version stamp; memory layer
over a disk layer (survives restarts); stale-while-revalidate (show old copy + "refreshing", swap
in new). `last_edited_time` is **rounded down to the minute** (verified) → entries fetched in the
same minute as the stamp are "unconfirmed" and revalidated on next view.

### List refresh (how fresh the app is) — **decided**

Body-cache checks compare against stamps from the last **list query**, so the list refresh policy
sets overall freshness. Legacy: lists reloaded only on view switch.

**Decision (2026-12-14): a user setting.** Reload-on-switch **always** happens (switching to a
view reloads its lists). The setting controls an *additional* automatic interval:
- `1m`, `5m` (**default**), `10m`: also reload the **visible** view's lists on that interval.
- `off`: no automatic interval — reload on switch + manual refresh only (good for solo work).
Cost ≈ 1–3 list queries per tick — negligible against rate limits.

Plus a **manual refresh key** in every mode (decided) — never the *only* way to get fresh data.

Open: reload on terminal focus regain (user indifferent — parked).

## 7. Notion API conventions

- `Notion-Version: 2026-03-11`, base `https://api.notion.com/v1`.
- Use **data source IDs** (`/v1/data_sources/{id}/query`), `parent: { data_source_id }` on create.
- Trash with `in_trash` (`archived` is gone in 2026-03-11).
- Markdown: always `markdown_version=v2`. Update-body shape (`update_content` vs legacy
  `replace_content`) **to verify** before implementing.
- `filter_properties`: repeated param; both `filter_properties=X` and `filter_properties[]=X` verified to work.
- Rate limits: ~3 req/s for data source queries; 180 req/min per token on non-Business plans.
  All requests go through one queue; on 429/529 honour `Retry-After`, then exponential backoff
  with jitter, capped retries; retry 5xx only for idempotent GETs.
- `"me"` in people filters resolves to the token's user for PATs/public connections, **not** for
  internal connections.

## 8. Setup / auth

Both credential types are just a bearer token; reading/writing works the same with either.

| | Internal connection | Personal access token (PAT) |
|---|---|---|
| Acts as | a workspace bot (shared identity) | the person who created it |
| Sees | only pages explicitly shared with the connection | everything that person can see |
| Edits attributed to | the bot | the person |
| `"me"` filters | match nothing | the person |
| Lifetime | until revoked | expires (≤ 1 year) |

Note: we don't know which type the legacy app used — its code just sends `NOTION_API_TOKEN`
and would work with either (the `.env` isn't readable by Claude).

**Decision (2026-12-12): PAT only.** Gives attribution and "mine". Known caveat: Business/Enterprise
workspaces restrict PAT creation by default (a workspace owner must enable it) — document this in
the template's setup instructions. Internal connections remain the right tool for unattended jobs
(e.g. future sprint rollover), outside the TUI.

- PATs can't list workspace users → assignee lists come from assignees seen in issues.
- Expired token → clear error + re-auth hint.
- The app reads the token from the `NOTION_TOKEN` env var. In this dev sandbox that variable holds
  a placeholder and the sandbox proxy injects the real PAT (stored via `sbx secret`) on requests to
  `api.notion.com`. Never put the PAT in a `.env` file in the repo.

Config: the template has no root page (all six databases sit at the workspace root). Proposed:
configure the **Projects data source ID** and discover the rest by following relations (`schema.md` §3.1).

## 8a. Permissions — **in discussion**

**What Notion's API offers (researched 2026-12-12):**
- No public endpoint found that answers "what may this user do on this page/database". You learn
  it from the response: `403 restricted_resource` (no permission) or `404 object_not_found` (page
  doesn't exist *or* isn't visible to you).
- Page sharing/permissions are not manageable through the regular public API. (Notion has an
  org-level *Admin API* for some permission objects, e.g. custom agents — out of scope.)
- Page objects carry `is_locked` (page locked from editing in the Notion UI) — usable as a hint.
→ An in-TUI permissions admin screen is **out of scope**; permissions are managed in the Notion GUI.

**Authority:** with a PAT every request runs with the user's own Notion permissions; Notion
enforces them. The app never *grants* anything.

**Showing only keys the user can use — options:**
1. **Reactive only.** Try → optimistic UI → on 403 roll back + toast. Simple; user may hit the
   same wall twice.
2. **Learn and remember.** Same as 1, but record each refusal per (data source, action), persist it
   in the cache dir, and hide/dim that key in the help bar from then on. Reset on manual refresh or
   after N days. Never wrong for long; zero setup.
3. **Advisory roles in the template.** A small `Members` database (person → role) the maintainer
   keeps; the app reads your role at startup and shows keys accordingly. Notion still enforces.
   Risk: drifts from the real Notion permissions if not kept in sync.
Note on 3: Notion does **not** report your permissions. Option 3 would be a database the
maintainer fills in by hand; the app reads it like any other data. It's a self-declared label,
not Notion's actual permissions.

**Decision (2026-12-12): option 1 — reactive.** Every refused write rolls back and shows a toast.
No remembered refusals, no roles database.

Other points:
- Intended model: maintainer = full access; developers = view containers, edit leaves. Which levels
  Notion offers per database depends on the plan — **to research**.
- The TUI never edits container bodies (by design). Editing container **properties** — open.
- `<unknown>` blocks from permissions render as a dim placeholder.
- Agents: likely a dedicated Notion account per agent with its own PAT — **to research later**.

## 8b. Startup checks — **agreed in principle**

At launch the app checks that the workspace looks the way it expects. If something is wrong, it
fails early with a clear list of problems and how to fix them, instead of breaking halfway through
a session. Proposed checks:

1. The token works (`GET /v1/users/me`) and is a PAT, i.e. it belongs to a person.
2. Starting from the configured Projects data source, the relations lead to all six data sources.
3. Every property the app needs exists with the expected type (`schema.md`).
4. The status properties (Issues `Status`, Phases `Status`) have options in all three groups.
5. Milestones `Active state` only produces known values (`Active` / `Idle` / `Done`). Unknown
   values are reported, and at runtime they go into an "Other" group.

**What is saved, and why.** The checks produce:
- a verdict (pass, or a list of problems);
- what the app needs in order to run: the six data source IDs, plus a map of the property names,
  types and status options it relies on (the "schema map").

The app needs the schema map on every launch anyway, to know which data source holds issues,
which property is Priority, and so on. Saving it to disk means the app can start without fetching
anything first. Nothing guarantees the saved map is still correct, so it is checked again on every
launch (below).

**Cost.** The checks are cheap. A single `POST /v1/search` filtered to data sources returns every
data source **with its full property schema and `last_edited_time`** (verified 2026-12-14). A full
check is about 3 requests: `users/me`, the search (or six data source retrieves sent in parallel),
and one small query to sample `Active state` values.

**Startup flow (proposed): show the saved copy, then re-check.** This is the same pattern as the
page cache.
1. Launch. Load the saved schema map and render right away.
2. Run the checks in the background against the live workspace.
3. If they pass, update the saved map quietly.
4. If they fail, show a banner: "workspace setup changed: 1 problem, run `lotion doctor`". Features
   that depend on the broken part are disabled.
5. First launch, with nothing saved: run the checks in the foreground (spinner), then continue.

Separately, if a request fails at runtime because of the schema (e.g. `validation_error` naming a
property), trigger the same re-check.

**`lotion doctor` (decided 2026-12-14).** Runs every check in the foreground and prints a report
(✓/✗ per check, with a fix hint for each failure). It refreshes the saved schema map and exits
non-zero if anything failed. The name follows `brew doctor` / `flutter doctor`.

## 9. Open questions

1. ~~Plan layout~~ — decided: G (milestones | issues, page in dialog). Remaining details in [`ui-discussion.md`](ui-discussion.md).
2. Startup screen: Plan, Sprint, or last-used view?
3. Sprint stats placement: header + goal on top of the issues pane (in the mockup; awaiting confirmation).
4. Final keymap (incl. conflicts legacy had: `ctrl+h` = backspace in some terminals; `esc` should
   cancel, not save).
5. Property editing: which properties are editable, and moving an issue between milestones and
   sprints (relation pickers). How to reach properties is decided (§4).
6. Cache: store format, size cap, list caching (see `caching.md` §7).
7. ~~Can containers be edited?~~ Decided yes (create / rename / edit / delete, deletes confirmed, §4). Open: where the keys live.
8. Agent authentication.
10. Concurrent edits: "recently edited" indicator + save-conflict handling (§4.1).
9. Token storage for end users outside the sandbox (env var vs OS keychain).
11. Sprint planning: how issues are moved into and out of a sprint (§3.4). Later feature; layout
    options PL1–PL3 are in the mockup (`ui/layouts-v2.html`, "Sprint planning" tab).
12. Narrow-mode threshold (about 100 columns in the mockup) and whether the page dialog goes full-screen when narrow.

## 10. Parked

Parked and later ideas live in [`backlog.md`](backlog.md) (sprint rollover, stricter delete
confirmation, icon-style status marks, …).

- Kanban view (rejected).

## 11. Decision log

| Date       | Decision |
|------------|----------|
| 2026-12-12 | Drop Bug Report + Technology tabs. |
| 2026-12-12 | Drop built-in vim editor; `$EDITOR` via `ctrl+e`. |
| 2026-12-12 | Views: Plan / Sprint / Notes; Plan & Notes share project+phase. |
| 2026-12-12 | Vertical pickers instead of strips; General entry for phase-less items. |
| 2026-12-12 | No kanban. Single assignee per issue. |
| 2026-12-12 | Leaves (issues, notes) have bodies + `ctrl+e`; containers don't. |
| 2026-12-12 | Markdown endpoint only; properties first; prefetch 1 + 2 ahead + 1 behind; 150 ms settle. |
| 2026-12-12 | No code or commits without explicit approval. |
| 2026-12-12 | Verified: `last_edited_time` rounds down to the minute → confirmed/unconfirmed cache entries. |
| 2026-12-12 | App enforces no permissions itself; Notion is the authority, writes roll back on 403/404. |
| 2026-12-14 | Plan layout = G: milestones \| issues, issue page in a centered dialog; phase is the only picker. |
| 2026-12-12 | Permissions UX: reactive only (rollback + toast every time). Permission admin stays in Notion GUI. |
| 2026-12-12 | Credential: PAT only. |
| 2026-12-12 | List refresh: user setting — `on-switch` (default) or `every <N>s`. Details open. |
| 2026-12-12 | Manual refresh key exists in every refresh mode. |
| 2026-12-12 | Show "recently edited by someone else" indicator on leaves. |
| 2026-12-12 | Edit conflicts: three-way merge; clean → prompt + save; conflict → keep draft, resolve by hand. |
| 2026-12-12 | Cache refetch caps: one in flight per page; unconfirmed entries refetched once after the minute ends. |
| 2026-12-14 | Edit conflicts presented git-style (conflict markers in one file); draft kept until save succeeds. |
| 2026-12-14 | Drafts in a `drafts/` folder under the app data dir. Merge locally, write whole body; pre-write content check. No on-open warning. |
| 2026-12-14 | Refresh: always reload on view switch; auto-interval setting `off` / `1m` / `5m` (default) / `10m`; manual key always. |
| 2026-12-14 | PAT verified (workspace SDLC Template). Schema read → `schema.md`. |
| 2026-12-14 | Template: Issues got `@Project` rollup; Sprints `@Tasks` → `@Issues`. Show issue `ID` (ISS-n) in TUI. Priority order stays Urgent→Low. |
| 2026-12-14 | Milestones grouped on `Active state` formula (derived from issues; plain `Active`/`Idle`/`Done`). Startup schema checks agreed in principle. |
| 2026-12-14 | Working name: **lotion**. Diagnostics subcommand: `lotion doctor`. |
| 2026-12-14 | Startup: show saved schema map, re-check in the background; first run checks in the foreground. |
| 2026-12-16 | Three views only. A "My Issues" view was considered and dropped; Sprint has an `m` filter instead. |
| 2026-12-16 | Plan and Sprint share one shape: left pane of containers (milestones / sprints), right pane of issues, page in a dialog. There is no sprint picker. |
| 2026-12-16 | Pane visibility follows terminal width (two panes if wide enough, otherwise one at a time). No toggle key, no compact mode. |
| 2026-12-16 | Status is a colored diamond only. Icon-style alternative goes to `backlog.md`. |
| 2026-12-16 | Sprint Active / Planned / Done is computed in the app from the `Date window`. Done is paged (most recent first), Active pinned on top. |
| 2026-12-16 | Rollup `Issue completion` added on Sprints (verified in the schema). |
| 2026-12-16 | Lists are read-only. Edit only from an open page: `e` edits the body, properties edited in the dialog. `ctrl+e` removed. |
| 2026-12-16 | Containers can be created, renamed, edited and deleted. Every delete opens a yes/no confirmation dialog. |
| 2026-12-16 | `g`, `m` and group-jump keys act only with the right pane focused. |
| 2026-12-16 | Help bar shows each action's name with the key's letter highlighted (e.g. the `e` in "edit"). |
| 2026-12-16 | `backlog.md` created for later ideas (rollover, strict delete confirmation, icon status marks). |
| 2026-12-16 | Open page: `h`/`l` across properties, `enter` edits one, `j`/`k` scroll body, `e` edits body, `esc` closes (`h` no longer closes). |
| 2026-12-16 | Mockup `ui/layouts-v2.html` now holds Plan, Sprint, Notes options (N1–N3) and Sprint planning options (PL1–PL3, later feature) in one page. |
