# Legacy review: `../notion-pm-legacy`

A summary of the legacy Go + Bubble Tea app, written 2026-12-12. It is a reference for
the rebuild, so nobody has to re-read the 6.6k lines. The legacy code itself is untouched.
Never read its `.env`.

## Shape

- `main.go`: loads `.env` (godotenv), logs to `debug.log`, and runs `explore.Model` in alt-screen.
- Component tree:
  ```
  explore (project picker)
  └─ project (tabs: Objective | Notebook | Bug Report | Technology)
     ├─ objective (panel: Version | Milestone | Task)
     │   ├─ version   (horizontal strip, h/l)
     │   ├─ milestone (left 30%)
     │   └─ task      (right 70%)
     └─ notebook (notes list | reader viewport / textarea editor with vim emulation)
  ```
- Naming map, legacy → new: *version* → **phase**, *task* → **issue**, *objective* tab → **Plan**,
  *notebook* → **Notes**. Legacy had no sprints view.
- `notion/` package (~1.8k lines):
  - The client returns `tea.Cmd`s directly.
  - `queryDatasource[T]` generic helper, using data source IDs.
  - Config came from 6 environment variables: token, version, URL, and 5 data source IDs.
  - It also read `.notion`, which holds the project page ID.

## Worth keeping (concepts, not code)

- **Hesitate-then-commit browsing.** Moving the version strip didn't fetch anything until you
  left it. The new design replaces the strip with pickers that only load on commit.
- **Live preview.** Moving the milestone cursor swapped in that milestone's cached issues.
- **Collapsible status groups:**
  - Group headers show a count, with `+` when more pages exist.
  - Inline "load more" rows.
- **Optimistic updates with rollback:**
  - temp IDs (`temp-N`), swapped for the real ID when the request succeeds;
  - a revert path for every mutation.
- **Per-row fetch glyphs:** `◌` idle, `↻` pending, `⚠` failed.
- **Mode-dependent help bar.** Keymaps were joined in `util/keymap/joined.go`.
- **Styling:**
  - Tokyo-Night palette (`styles/styles.go`): primary `#c0caf5`, muted `#565f89`, accent
    `#76FF83`, selected bg `#1d1d1f`, error bg `#2d1a1a`, border `236`.
  - Rule from `docs/lipgloss-background-styling-guide.md`: style each segment with the background
    **before** joining them.
- `docs/gh-dash-architecture-analysis.md` (legacy repo) recommends a central `ProgramContext`
  (size, theme, errors), a shared section/base model and centralized styles. Adopt this.

## Problems to design out (don't port)

**Broken at the time of review**
- The last commits left the task panel half-refactored (`FocusState` → `Mode`/`SelectCtx`). The
  tree **likely doesn't compile**. Not verified by building.

**Architecture**
- No app shell or shared context. Window size and two separate Notion clients were threaded by
  hand.
- Every child received every message, so messages were effectively broadcast.
- Async results were routed by **list index**, which mis-routes them after a collapse or
  rebuild. Route by ID instead.

**Data bugs**
- Rebuilding the milestone list (any rename, add, delete or toggle) **wiped every milestone's
  cached tasks**.
- Milestone "load more": the returned cmd was discarded, so it never loaded anything.
- Task status PATCH was malformed: it sent an int and had no `status` wrapper.
- Milestone delete ran `TrashPage` **synchronously inside Update**, blocking the UI.

**Crashes and stuck states**
- Panics: a project with no versions (index and modulo by 0); a milestone with an empty title
  array.
- Byte-slicing styled multibyte titles to truncate them.
- `enter` on a milestone with 0 tasks left it stuck on `↻` forever.

**Errors and keys**
- Errors were mostly only logged. Only the notebook showed them on screen.
- Key conflicts:
  - `ctrl+j/k` meant both panel focus and "jump 5".
  - `ctrl+h` is backspace in many terminals.
  - `esc` **saved**; it should cancel.
  - The tab shell captured `tab` and `?` while a note was being edited.
- No way back from a project to the picker.

**Notebook**
- Every note was fetched twice: a recursive block tree for reading, and markdown for editing.
- The reader rendered h1, to-dos, quotes and tables as "Unhandled".
- The vim emulation was fragile; `p` typed a literal "v".

**Leftovers**
- `util/list/group.go` was a generic group helper that was never used. The milestone and task
  delegates were near-duplicates.

## Legacy data loading (for the caching design)

- Projects: 25 per query, no paging. Versions: 10.
- Milestones: 3 queries per version, one per status group, page size 5.
- Tasks: 4 queries per milestone, one per status, page size 5.
  - Tasks for every under-development milestone were prefetched.
  - Others loaded on `enter`.
- Notes: up to 100 listed. Content prefetched for the **first 5 only**, both blocks and markdown.
- No disk cache. No refresh except on version change.
