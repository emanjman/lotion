# Handoff — where the design stands (written 2026-12-16)

For the next agent picking this up cold. Read this first, then `spec.md`, then
`ui-discussion.md` ("Current state" block at the top). `backlog.md` holds later ideas.

## Project in one paragraph

A keyboard-first TUI (working name **lotion**, repo dir `notion-pm`) over a Notion workspace that
models Linear-style project management. Reference implementation is `../notion-pm-legacy` (Go +
Bubble Tea); we keep its concept and feel, not its code. **No source code has been written.** The
spec says no code until a section is marked *locked* and the user approves explicitly.

## Working rules the user has set

- No code, commits or pushes without explicit approval. Docs and HTML mockups are fine to edit when asked.
- Never read `.env` files. The Notion token is a proxy-managed placeholder in `NOTION_TOKEN`; real
  calls work through the sandbox proxy. Read-only API calls have been used to check the schema.
- Don't run `npm install` / `go mod download` unprompted.
- The user wants **options with pros and cons, not one layout**, and honest opinions, including
  pushback. Several times they said "discuss before you touch anything": when they do, don't edit.
- Keep old mockup files; don't delete earlier options. They want to collect them for reference.
- Say plainly what you did not verify. Browsers are not available here, so HTML mockups have only been
  syntax-checked and smoke-tested headlessly, never looked at.
- The user's terminal can't show the Excalidraw connector's inline view. Don't rely on it; use HTML files.

- The user is new to caching and concurrency topics and wants them taught: explain step by step,
  with a concrete timeline, and write the explanation that made it click into the docs
  (`caching.md` and `edit-conflicts.md` follow this style).
- The user asks many "why" questions to learn. Answer the question first, then the design
  consequence. Correct your own earlier claims plainly when they turn out wrong.

## Where things are

| File | What it is |
|---|---|
| `docs/spec.md` | Source of truth: decisions (§3 views, §4 editing), open questions (§9), decision log (§11) |
| `docs/ui-discussion.md` | Layout discussion; "Current state" block first, older option sketches below |
| `docs/schema.md` | Real Notion schema (read via API) + proposed template changes |
| `docs/backlog.md` | Later ideas: sprint rollover, strict delete confirmation, icon status marks, … |
| `docs/caching.md`, `docs/edit-conflicts.md` | Cache and save-conflict designs, written as learning docs for the user |
| `docs/legacy-review.md` | Summary of the legacy app: structure, what to keep, bugs not to port, how it loaded data |
| `docs/ui/layouts-v2.html` | **Current mockup**: Plan, Sprint, Notes (N1–N3), Sprint planning (PL1–PL3) in one page |
| `docs/ui/plan-layouts.html` | Older: Plan options A–G (kept for reference; outdated fields) |
| `docs/ui/sprint-layouts.html` | Older: Sprint options S1–S4 (kept for reference; assumed a mine/everyone toggle) |

Open a mockup on the user's Mac with `open /Users/eman/dev/projects/notion-pm/docs/ui/layouts-v2.html`
(not from inside the sandbox).

## Decided (all recorded in `spec.md` and its decision log)

- **Three views:** Plan, Sprint, Notes. A "My Issues" view was considered and dropped; Sprint has an
  `m` filter for your own issues.
- **Plan and Sprint share one shape:** left pane = containers (milestones / sprints), right pane =
  their issues, `l` on an issue opens the page in a centered dialog. Phase is the only picker
  (`space`); project is `p`. There is no sprint picker.
- **Panes follow terminal width only** (two panes at about 100+ columns, otherwise one at a time).
  No toggle key, no compact mode.
- **Plan left pane:** milestones grouped by the `Active state` formula (Active / Idle / Done), progress
  from the `Issue completion` rollup (a 0–1 number, so show a percentage, not `done/total`).
- **Sprint left pane:** Active (pinned) / Planned / Done, **computed in the app** from today vs the
  `Date window` (no status property). Done is paged, most recent first, with a "+ load more" row.
  Per-sprint progress comes from the new `Issue completion` rollup on Sprints.
- **Sprint right pane:** issues for everyone; `g` cycles grouping; group headers show progress.
  `g`, `m`, `{` `}` act only when the right pane has focus.
- **Status = colored diamond only.** Icon-style alternative is in `backlog.md`.
- **Lists are read-only.** To edit, open the page first. While a page is open: `h`/`l` move across the
  vivid editable properties, `enter` edits the selected one, `j`/`k` scroll the body, `e` edits the
  body in `$EDITOR`, `esc` closes. **`ctrl+e` is removed**; `h` no longer closes the dialog.
- **Containers** (project, phase, milestone, sprint) can be created, renamed, edited and deleted.
  Every delete opens a yes/no confirmation dialog (the legacy "highlight the row" is dropped).
- **Help bar** shows each action's name with the key's letter highlighted (the `e` in "edit"); keys not
  in the word show beside the label.
- Schema facts: issues have `@Project` rollup (added), Sprints `@Tasks` renamed to `@Issues`, Sprints
  got the `Issue completion` rollup. Issue `ID` (`ISS-n`) is shown. Priority order Urgent→Low.

## Open (as of this handoff)

1. **Header grouping and key order (last thing discussed, awaiting answer).** The user noticed Plan
   and Notes belong together (project-scoped) and Sprint / Sprint planning belong together
   (sprint-scoped). Claude's recommendation: **keep a flat set of views**, don't add a second
   navigation level. Group visually in the header (`1 Plan · 2 Notes │ 3 Sprint`) and **reorder keys so
   related views are adjacent** (today it is Plan 1, Sprint 2, Notes 3). Treat planning as a **mode
   inside Sprint**, not a top-level view. Revisit if either side grows to 3+ views. Questions put to the
   user: is visual grouping enough, and should planning be a mode or its own view? **Not yet in the
   spec or mockup.**
2. **Notes layout:** N1 list | content pane, N2 list | page dialog, N3 recency groups | content pane.
   Also sort order, where `↻` refreshing and `✎ 1m ago @alex` indicators go, which properties show.
3. **Sprint planning** (later feature, mockup only): PL1 backlog | sprint, PL2 sprint over backlog,
   PL3 backlog | sprint | load. Questions: is an explicit planning mode OK as the one place lists are
   not read-only; next sprint only or any; backlog from all projects or just one; is an issue count
   enough as "capacity" (there is no estimate property).
4. Which properties are editable and how to move an issue between milestones / sprints (relation pickers).
5. Where the container create/rename/delete keys live.
6. Plan prefetch policy (no body visible while scrolling), dialog size, narrow-mode threshold (about
   100 cols in the mockup) and whether the dialog is full-screen when narrow.
7. Startup screen (Plan, Sprint, or last used); sprint stats placement is shown in the mockup
   (header + goal on top of the issues pane), awaiting confirmation.
8. Final keymap, agent authentication, token storage outside the sandbox, cache store details
   (`spec.md` §9).

## Infra / API thread (a parallel session, folded in here)

Decided there (details in `spec.md` §5–§8b, `caching.md`, `edit-conflicts.md`):
- **Auth:** PAT only, read from `NOTION_TOKEN`.
  - The user's PAT is stored with `sbx secret` and verified: `GET /v1/users/me` returns bot
    `notion-pm-eman`, owner user Eman Pecson, workspace **SDLC Template**.
  - The 6 data source IDs are in `schema.md` §1.
- **Notion MCP connector ≠ template workspace.** The claude.ai Notion connector reaches the user's
  *personal* workspace ("Hideout" / `db`), not SDLC Template. For the template, use the REST API
  with `$NOTION_TOKEN` (curl + jq). Don't search the template with the MCP tools.
- **Page bodies:** markdown endpoint only, with `markdown_version=v2`.
  - Loading: properties render first; cursor settles 150 ms; prefetch current + 2 ahead + 1 behind.
  - Truncation only happens at about 20k blocks.
- **Cache:** a memory map over a disk store, keyed by page ID, with `last_edited_time` as the
  version stamp. Stale copies are shown and re-fetched (stale-while-revalidate).
  - **`last_edited_time` is rounded down to the minute (verified).** Hence confirmed/unconfirmed
    entries: an entry fetched in the same minute as its stamp gets re-fetched once after that
    minute ends. Only one fetch per page at a time.
- **List refresh:** every view switch reloads. Auto-interval setting `off` / `1m` / `5m`
  (default) / `10m`. A manual refresh key exists in every mode.
- **Edit conflicts:**
  - Three-way merge done locally (base / mine / theirs).
  - Conflicts shown with git-style markers in `$EDITOR`.
  - Your version is kept in a `drafts/` folder in the app **data** dir (not the cache dir) until
    the save succeeds.
  - The whole body is written, after a pre-write **content** comparison. No warning when the page
    opens; the "recently edited by someone else" indicator covers that.
- **Permissions:** reactive only. A refused write rolls back and shows a toast. There is no API to
  ask what you're allowed to do, and permission admin stays in the Notion GUI.
- **Startup:** load the saved schema map and render, then re-run the checks in the background.
  - One `POST /v1/search` filtered to data sources returns every data source with its full
    schema (verified).
  - `lotion doctor` runs the checks in the foreground and prints ✓/✗ with fix hints.
- **Config:** there is no root page, so the app follows relations from the Projects data source to
  find the other five.
- **Name:** `lotion` is the working name. Other projects already use it: Dashibase/lotion (a
  Notion UI clone) and puneetsl/lotion (a Notion desktop wrapper). No CLI or Homebrew package
  with that name was found. `motion` was rejected because of usemotion.com, a commercial
  project-management app, and motion.dev, an animation library.

Still unverified there:
- The exact markdown write body. The 2026-03-11 docs show `type: "update_content"` with
  `content_updates[{old_str,new_str}]`. That kind of update applies the matches and **skips misses**
  (`no_match` warnings), so it's unsafe for whole-body saves. Legacy used `replace_content`; check
  that it still exists in 2026-03-11 before relying on it.
- Whether editing a page's *body* bumps its `last_edited_time`.
- Template caveat: the Milestones `Active state` formula hardcodes the issue status option names.

**The user's last message in that thread went unanswered.** It was the same topic as Open item 1
below: should Sprint and Sprint planning be a separate area from Plan and Notes, or is that too
much system complexity? Answer it, together with Open item 1, before updating the spec.

## Reminders the user asked for

- **Sprint rollover automation** (unfinished issues roll into the next sprint) is wanted *later*, not
  urgent. It's in `backlog.md` and `spec.md` §10. Remind the user when Sprint and the write paths are settled.
- **Stricter, configurable delete confirmation** (type the name or Notion ID, per entity type) and
  **icon-style status marks** are in `backlog.md`.

## Known gaps and cautions

- The mockups are untested in a real browser. `layouts-v2.html` passed a headless smoke test (about
  580 keypresses across all views, options and widths; no exceptions) and a syntax check.
- The older mockups (`plan-layouts.html`, `sprint-layouts.html`) use outdated assumptions
  (severity numbers, a single "type", a mine/everyone toggle). Don't build from them.
- The Sprint query side is unverified: how Notion's date filter treats a start→end range, and paging the
  Done group with cursors, need testing before relying on them.
- `spec.md` decision-log rows dated 2026-12-12 still mention `ctrl+e`. They're history; newer rows supersede them.
- The `spec.md` decision log has one row out of date order (the Plan layout G row). Cosmetic.
- Web research on Linear / Jira / Azure DevOps sprint planning came from search summaries, not full pages.

## Suggested next steps

1. Get the user's answer on header grouping / key order / planning-as-mode, then update `spec.md` §3,
   the mockup header and key order in one pass.
2. Settle the Notes layout, then the page-editing details (editable properties and relation pickers).
3. Only after those, discuss which spec sections can be marked *locked* and whether to start code.
