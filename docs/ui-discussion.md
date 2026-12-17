# UI discussion — resume doc

Purpose: pick up the layout conversation in a fresh thread. Read this + `spec.md` §2–3 first.
Nothing here is locked unless it says so.

---

## Current state (2026-12-16) — read this first

Supersedes anything below that conflicts. Decisions are in `spec.md` (§3, §4, decision log).
Mockups: `ui/layouts-v2.html` (current), `ui/plan-layouts.html` and `ui/sprint-layouts.html`
(earlier options, kept for reference).

- Three views: Plan, Sprint, Notes. "My Issues" was considered and dropped; Sprint has an `m` filter.
- Plan and Sprint share one shape: **left pane = containers** (milestones / sprints), **right pane =
  their issues**, `l` on an issue opens its page in a centered dialog.
- Pane visibility follows terminal width only: two panes if wide enough, otherwise one at a time.
- Lists are read-only. Editing happens only in an open page: `e` = body in `$EDITOR`, properties
  edited in the dialog. `ctrl+e` is gone. Deletes always open a yes/no confirmation dialog.
- Status = colored diamond only. Help bar shows the key's letter highlighted inside the action word.
- Sprint list: Active (pinned) / Planned / Done (paged, most recent first), computed from the date window.
- Open page rule (decided): `h`/`l` across properties, `enter` edits one, `j`/`k` scroll, `e` edits
  the body, `esc` closes (Topic 5).
- Still open: Notes layout (options N1–N3 in the mockup), Topic 6 (sprint planning, options
  PL1–PL3 in the mockup, later feature), startup screen, narrow threshold, container edit keys.

## Earlier agreements (from spec; superseded where they conflict with the above)

- Three views on number keys: `1` Plan · `2` Sprint · `3` Notes.
- Plan & Notes are project-scoped and **share** project + phase; Sprint is cross-project.
- Header shows current context only, e.g.
  ```
   Keycloak Migration › v2 · Opus                       1 Plan · 2 Sprint · 3 Notes
   Sprint › SPRINT-4                                    1 Plan · 2 Sprint · 3 Notes
  ```
- **No strips.** Project / phase / sprint chosen from a vertical, filterable **picker** overlay;
  nothing reloads until you commit. Phase picker has a **General** entry (phase-less milestones +
  notes).
- Leaves (issues, notes) show **properties header → divider → markdown body**; `e` (in an open
  page) edits the body in `$EDITOR`. Containers show `Description` only, no body.
- Notes: list on the left, content on the right; `l`/`enter` focus content pane, `h` back.
- Sprint: two intents — overview (everyone) and mine; `g` cycles grouping status/assignee/project.
- No kanban.
- Guiding principle (proposed): **list on the left, the selection on the right.**

Picker sketch:

```
        ╭ Phase ───────────────────────╮
        │ > op_                         │   ← type to filter
        │ ▸ v2 · Opus        12 ms  ●   │   ● active  ✓ done
        │   v1 · Haiku        8 ms  ✓   │
        │   General           3 ms      │
        ╰──────────────────────────────╯
```

---

## Topic 1 — Plan: milestone → issue → issue body (main open question)

Legacy had: phase strip on top, milestones (30%) | issues (70%). Issues now also have bodies, so
there's a third level to place.

**A. Sliding columns** — 2 panes visible; the window slides right as you go deeper.

```
╭ Milestones ──╮╭ Issues ──────────╮   →l→   ╭ Issues ──────╮╭ wire OIDC… ──────────╮
│▸🔐 SSO  4/7  ││▸◆ wire OIDC…     │         │▸◆ wire OIDC… ││ ◆ dev · feat · @eman  │
│ 📦 Pack 2/8  ││ ◆ token race     │         │ ◆ token race ││ ───────────────────── │
```

- roomy panes; same shape as Notes/Sprint. − milestone leaves view while reading (header can
  carry `› 🔐 SSO`).

**B. Three fixed columns**

```
╭ Milestones ╮╭ Issues ──────────╮╭ wire OIDC callback ─────╮
│▸🔐 SSO 4/7 ││▸◆ wire OIDC…     ││ ◆ dev · feat · @eman     │
```

- everything visible. − needs ~150+ cols; cramped titles/bodies.

**C. Three columns, collapsing rail** — milestones shrink to an icon/progress rail when focus
moves to issues.

```
╭──╮╭ Issues ─────────────╮╭ wire OIDC callback ───────╮
│🔐││▸◆ wire OIDC…        ││ ◆ dev · feat · @eman       │
│📦││ ◆ token race        ││ ─────────────────────────  │
```

- keeps orientation, body gets width. − relies on emoji to tell milestones apart.

**D. Two columns + bottom preview** — body in a horizontal split below.

- closest to legacy. − terminals are short; inconsistent with Notes/Sprint.

**E. Two columns + full-screen issue view** — `enter` opens body full-screen, `esc` back.

- simplest, max reading room. − no preview while scrolling issues.

**F. Milestone as a picker** — milestone becomes a scope like phase (picker rows carry progress);
screen is **issues | body**.

- all three views share one layout. − loses the always-visible milestone overview.

**G. Milestones | issues + page dialog** (new, added 2026-12-14) — left: milestones, right: their
issues; `l` on an issue opens its page in a centered dialog (Notion-style peek), `h`/`esc` closes.
Phase stays the only picker, so the hierarchy is unambiguous (phase scopes the screen, milestones
live inside it).

**DECISION (2026-12-14): G.** Mockup: `docs/ui/plan-layouts.html`. Still open on G: prefetch
policy for Plan (no body visible while scrolling → fetch on dialog open / longer settle),
`j/k` scroll vs next/prev issue inside the dialog, dialog size, whether Sprint/Notes also get
the dialog or keep a right-hand body pane.

Earlier lean (superseded): C, degrading to A below a width threshold.

Sub-questions:

- Where does a milestone's `Description` show? (Proposed: top of the issues pane.)
- Milestone row content: icon, title, progress bar, `done/total`, fetch glyph — keep all?
- Issue row content: `◆ status · type · title … sev [n]` + assignee? (Plan is single-project.)
- Status grouping in both panes (collapsible headers with counts, `+` for more) — keep?

## Topic 2 — Sprint view details (superseded: see Current state and `spec.md` §3.4)

The sketch below is the old pane-on-the-right idea; the current design is sprints on the left,
issues on the right, page in a dialog.

```
 Sprint › SPRINT-4                                    1 Plan · 2 Sprint · 3 Notes
╭ Issues · by status · everyone ───────────────────────╮╭ wire OIDC callback ──────╮
│ ▼ ◆ in progress (4)                                   ││ Keycloak › v2 › 🔐 SSO    │
│ ▸ ◆ feat  wire OIDC callback   Keycloak  @eman sev 3  ││ ◆ in progress · feat · 3  │
│   ◆ fix   cache stampede       Blog      @agent sev 4 ││ @eman                     │
│ ▶ ◆ todo (14)                                         ││ ───────────────────────── │
╰──────────────────────────────────────────────────────╯╰──────────────────────────╯
```

Open:

- Where sprint stats live (dates, done/total, goal/description): header? a summary line above the
  list? only in the picker?
- `m` everyone ⇄ mine, plus "pick any assignee" (assignee list built from the sprint's issues).
- Row columns: project name (no short codes — parked), assignee, priority.
- `o` = open this issue in Plan (switch project/phase/milestone, cursor on it).

## Topic 3 — Notes view details (options N1–N3 are in `ui/layouts-v2.html`)

- **N1** list | content pane (the sketch below). **N2** list as a full-width table, page in a dialog
  (like issues). **N3** like N1 but the list is grouped by recency (Today / This week / Older).
- Open: sort order, indicator placement (`↻` refreshing, `✎ 1m ago @alex` recently edited by someone
  else), which properties show in the header.

```
 Keycloak Migration › v2 · Opus                       1 Plan · 2 Sprint · 3 Notes
╭ Notes ────────────────────╮╭ Realm export strategy ───────────────────────────╮
│ ▸ 📄 Realm export strategy ││ created Dec 3 · edited 2h ago by @eman · v2       │
│   📄 Token TTL findings    ││ ──────────────────────────────────────────────── │
│   📄 Rollback checklist  ↻ ││ ## Goal                                           │
│   📄 Vendor call notes   ⚠ ││ Export realms one at a time…                      │
╰───────────────────────────╯╰──────────────────────────────────────────────────╯
```

Open:

- Which properties appear in the header.
- "Refreshing" indicator placement (stale-while-revalidate).
- Sort order of notes (newest first?).

## Topic 4 — Global

- **Startup screen:** Plan (last project), Sprint › mine (current sprint), or last-used view?
- **Keymap.** Tentative: `1/2/3` views, `p` project picker, `space` scope picker (phase/sprint),
  `h/j/k/l` navigation, `enter`, `e` edit body (open page only), `g` group, `m` mine, `o` open in
  Plan, `?` help. (Phase picker `space`; there is no sprint picker any more.)
  Known legacy pitfalls: `ctrl+h` is backspace in many terminals; `ctrl+j/k` were overloaded;
  `esc` should **cancel**, not save.
- **Help bar** that changes with the mode (legacy feature) — keep?
- **Errors & loading:** where errors appear (status line? toast?), per-row glyphs `◌ ↻ ⚠`.
- **Narrow terminals:** decided: one pane at a time below about 100 columns (threshold to tune).
  Still open: minimum supported width at all.
- **Inline property editing:** decided: **no editing in lists**. Edit from the open page (Topic 5).
  Legacy `<`/`>` status moves and `dd` with a red row are dropped; deletes use a confirmation dialog.

## Topic 5 — Reaching properties in the page dialog (open)

Constraints (user, 2026-12-16): `j`/`k` must keep scrolling the body; `e` edits the body; lists are
read-only; editable properties are shown in vivid colors and read-only ones muted; moving
horizontally across the editable properties is liked.

Editable in the dialog (from `schema.md`): Name (text), Status, Priority, Tags (multi), Assignee
(pick from assignees seen), Milestone and Sprint (relations: moves). A PAT can't list users.

- **A. Always-live property cursor.** One property is always highlighted; `h`/`l` move across them,
  `enter` edits the highlighted one, `j`/`k` scroll, `e` edits the body, `esc`/`q` closes. No mode.
  − `h` no longer closes the dialog, unlike everywhere else.
- **B. Mode key `p`.** `p` puts focus on the properties bar; `h`/`l`/`enter` work there; `esc` returns
  to the body. + `h` keeps meaning "close" in body mode. − one more mode.
- **C. Direct letter per property**, highlighted in the label (`Status`, `Priority`, `Assignee`,
  `Tags`, `Milestone`…); pressing it opens that picker. + fastest, no mode, matches the key-hint
  style. − collisions (`s` Status vs Sprint) and many keys to remember.
- **D. `tab` toggles** focus between the properties bar and the body; `h`/`l`/`enter` in the bar.
  + like B but uses a key nothing else needs. − less mnemonic.
- **E. `e` opens an "edit what?" menu** (body, title, status, …) with highlighted letters.
  + one key for all editing. − changes the decision that `e` goes straight to the body.

**DECISION (2026-12-16): A.** `h` no longer closes the dialog; `esc` does. `e` edits the body,
`j`/`k` scroll it, `h`/`l` move across the properties, `enter` edits the selected one. The same
rule holds for a note's content pane. Implemented in `ui/layouts-v2.html`.

## Topic 6 — Sprint planning (open; raised 2026-12-16)

How other tools handle it (searched 2026-12-16; summaries, not full pages):
- **Linear:** no dedicated planning page found. An issue is moved into a cycle from the issue itself;
  teams can auto-add started issues and have open issues roll over; a cooldown between cycles blocks
  assignment; the cycle graph shows scope and progress. Advice from third-party sources: sort the
  backlog by priority first, leave a buffer, don't add issues mid-cycle.
- **Jira:** the Scrum backlog is the planning view: backlog and sprints as stacked panels, drag issues
  in (or drag a divider to move many), right-click "send to", and a footer with issue count and total
  estimate, with a warning when a sprint is over capacity.
- **Azure DevOps:** a Planning view of the current and next sprints, plus per-person capacity
  (hours per day, days off) with bars that show who is at or over capacity.

Our constraints: lists are read-only, there is no estimate property (so no story points; capacity
could only be issue counts per assignee), and the Sprint relation is on the issue.

- **P1. Dialog only.** Change an issue's Sprint from its property bar. Zero new UI; slow for many moves.
- **P2. A deliberate planning mode** (one key): two lists, backlog candidates | the chosen sprint, move
  with keys, per-assignee counts, `esc` leaves. Fits Jira's idea; conflicts with "lists are read-only"
  unless the mode is explicit and visibly different.
- **P3. Planning for next sprint only**, a variant of P2 limited to the next Planned sprint.

## Excalidraw notes

- Suggested: save the file in this repo (e.g. `docs/ui/layouts.excalidraw`) and/or export PNGs
  next to it, so they can be read in the next thread.
