# Notion schema — SDLC Template workspace

Read via the API on 2026-12-14 with the user's PAT (`notion-pm-eman`, workspace **SDLC Template**).
This is the template's **current** shape. Proposed changes are in §3 and need the user's approval
before anyone edits the template.

## 1. Data sources

All six databases sit at the **workspace root**. No single page contains them.

| Database   | Data source ID                         | Rows (2026-12-14) |
|------------|----------------------------------------|-------------------|
| Projects   | `432d4ef0-7423-8018-9050-000bd43f3ed9` | 3  |
| Phases     | `432d4ef0-7423-801b-8d80-000b694ac8b7` | 5  |
| Milestones | `adfd4ef0-7423-83be-bcd0-0747c1f0aa96` | 12 |
| Issues     | `e9ed4ef0-7423-83fc-9e31-87c3ca439ef7` | 48 |
| Sprints    | `432d4ef0-7423-8059-bd40-000b26e7c79f` | 6  |
| Notes      | `432d4ef0-7423-8015-add6-000b2566b937` | 3  |

The workspace also has `People` and `Memories` data sources. Notion AI created them automatically, and
they are **not part of this app** (confirmed). Discovery follows relations from Projects, so the
app never sees them anyway.

## 2. Properties

Relation properties use an `@` prefix. Every relation is two-way, and the name in brackets is the
matching property on the other side.

**Projects**
| Property | Type | Notes |
|---|---|---|
| Name | title | |
| Description | rich_text | |
| @Phases | relation → Phases (`@Project`) | |
| @Milestones | relation → Milestones (`@Project`) | |
| @Notes | relation → Notes (`@Project`) | |

**Phases**
| Property | Type | Notes |
|---|---|---|
| Name | title | e.g. `v2 · Opus` |
| Description | rich_text | |
| Status | status | To-do: Planning · In progress: Pre-alpha / Alpha / Beta / Stable · Complete: Deprecated / End of life |
| Date sort | date | ordering |
| @Project | relation → Projects (`@Phases`) | |
| @Milestones | relation → Milestones (`@Phase`) | |
| @Notes | relation → Notes (`@Phase`) | |

**Milestones**
| Property | Type | Notes |
|---|---|---|
| Name | title | |
| Description | rich_text | |
| @Project | relation → Projects (`@Milestones`) | |
| @Phase | relation → Phases (`@Milestones`) | empty means the milestone has no phase ("General") |
| @Issues | relation → Issues (`@Milestone`) | |
| Issue completion | rollup: @Issues.Status, `percent_per_group` | a single number from 0 to 1. This is the progress bar; no need to fetch the issues |
| Issue tags | rollup: @Issues.Tags, `show_unique` | |
| Active state | formula (string) | added 2026-12-14. Output `⚡ Active` / `💤 Idle` / `🎉 Done`. **Milestones are grouped on this.** See §3.2 |

**Issues**
| Property | Type | Notes |
|---|---|---|
| Name | title | |
| ID | unique_id, prefix `ISS` | `ISS-12`. **Shown in the TUI** (decided) |
| Status | status | To-do: Backlog / Todo · In progress: In Progress / In Review · Complete: Done / Canceled |
| Priority | select | Urgent, High, Medium, Low (keep this order). Ascending sort follows option order, so Urgent comes first (verified) |
| Tags | multi_select | Feature, Optimize, Refactor, Design, Research, Chore. Legacy had one "type" |
| Assignee | people | one person, by convention |
| @Milestone | relation → Milestones (`@Issues`) | |
| @Sprints | relation → Sprints (`@Issues`) | |
| @Project | rollup: @Milestone.@Project, `show_original` | added 2026-12-14; value is an array holding one relation item |

**Sprints**
| Property | Type | Notes |
|---|---|---|
| Name | title | |
| Description | rich_text | the sprint goal |
| Date window | date (start → end) | the app **computes** Active / Planned / Done from today's date against this window. There is no status property to read |
| Active state | formula | text shown in the Notion GUI ("Active now", "Active in 3d", "Active 2d ago"). The app won't use it |
| @Issues | relation → Issues (`@Sprints`) | renamed from `@Tasks` on 2026-12-14 |
| Issue completion | rollup: @Issues.Status, `percent_per_group` | added 2026-12-16 (verified by reading the data source). A 0 to 1 number, same as on Milestones. Drives the progress bar on sprint rows, so no issues need fetching just to draw the list |

**Notes**
| Property | Type | Notes |
|---|---|---|
| Name | title | |
| @Project | relation → Projects (`@Notes`) | |
| @Phase | relation → Phases (`@Notes`) | empty means the note has no phase ("General") |
| Created time / Created by | created_time / created_by | |
| Last edited time / Last edited by | last_edited_time / last_edited_by | every page also has these as built-in fields |

## 3. Findings and proposed template changes (pending approval)

1. **There is no root page.** Instead of configuring a root page, the app could take one ID, the
   Projects data source, and follow the relations to find the rest: Projects leads to Phases,
   Milestones and Notes, Milestones leads to Issues, and Issues leads to Sprints. Every
   relation's schema includes the target data source ID.
2. **Milestone state → `Active state` formula (decided 2026-12-14, user).** The milestone is a
   grouping of its issues: its state is derived from the issues, so nobody sets it by hand. This is
   the same pattern as the `Issue tags` rollup.
   - Active: any issue is In Progress or In Review.
   - Done: the milestone has issues **and** all of them are Done or Canceled.
   - Idle: anything else, including a milestone with no issues (fixed 2026-12-14).
   - Output is plain text, `Active` / `Idle` / `Done` (icons removed 2026-12-14). It still has
     `.style("c","default")`. Styling only changes how the Notion GUI displays the value, and the API
     returns the bare string (verified).
   - The app maps those three words to its own groups and icons. Startup checks confirm that every
     value is one of them (see `spec.md` "Startup checks").
   - Template caveat: the formula hardcodes the issue status option names. If issue statuses are
     renamed, the formula must be updated too.
3. ~~Issues have no Project~~ → **done**: rollup `@Project` added on Issues (2026-12-14).
4. ~~Naming~~ → **done**: Sprints' `@Tasks` renamed to `@Issues` (2026-12-14).
5. **Referencing properties.** The app will refer to properties by name and check the schema at
   startup, with a clear error if something is missing or renamed. Whether property IDs survive
   when someone duplicates the template is untested.

## 4. API checks

- PAT: `GET /v1/users/me` returns the bot `notion-pm-eman` with `owner.type = user` (Eman Pecson)
  and workspace `SDLC Template`.
- `filter_properties`: both `filter_properties=X` and `filter_properties[]=X` work.
- A relation property value includes `has_more`, so a relation with many items may need a separate
  property fetch.
