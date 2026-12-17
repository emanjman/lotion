# Backlog — later, not now

Ideas and features we want eventually but are **not** working on. Kept out of `spec.md` so the
spec stays about what we are deciding and building now. Nothing here is urgent. Claude should remind
the user of these when the surrounding area is being worked on.

---

## Sprint rollover automation

Roll unfinished issues into the next sprint automatically (Linear does this when a new cycle
starts). Previously listed under "Parked" in the spec.

- Likely runs outside the TUI (an unattended job, which suits an internal connection rather than a
  PAT; see `spec.md` §8).
- Revisit once the Sprint view and the write paths are settled.

## Stricter delete confirmation (configurable)

Today's decision (spec §4): every delete opens a yes/no confirmation dialog. Later, a setting that
makes deletion **harder** for chosen entity types, for example projects:

- Per entity type (project, phase, milestone, sprint, issue, note), the user picks which ones get
  the strict rule.
- Strict rule: the user must type the page's **name**, or its **Notion ID**, to confirm.
- Not decided: name vs ID, defaults, where the setting lives.

## Icon-style status marks (alternative to colored diamonds)

Today's decision (spec §3.5): status is a colored diamond only. Later, an optional setting to show
an icon per status instead, the way another TUI the user likes does. Needs a decision on glyph set
(and a fallback for terminals without the font).

## Reload on terminal focus regain

From the list-refresh design (spec §6): reload lists when the terminal window regains focus. The
user was indifferent; parked.

## Progress graphs (burndown)

Linear's cycle view has a scope/progress graph. Notion keeps no per-day history, so this would
need the app to record its own snapshots. Not planned.

## Sprint planning view

Not backlog yet: this is an **open question** in `spec.md` §9 (how issues are moved into and out of
sprints). Listed here so it isn't lost if we decide to defer it.
