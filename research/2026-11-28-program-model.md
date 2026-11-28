# Program model: what it does to the schema

Read from platform, sail-team and csc-website `origin/main` (2026-11-28) and prod Directus.

## 1. Today

**Catalog (`schemas/core.yaml`)**

- `products` (core.yaml:135): anything CSC sells. `programs` (core.yaml:265) is the subtype for kind Program: name, ages, color, sort, and `team` (boolean, core.yaml:2559).
- `program_areas` (core.yaml:161): the planning and money grouping. Prod has Summer, Learn to Sail, Doublehanded, Singlehanded, Adventure Sailing, High Performance.
- `offerings` (core.yaml:291): one product for one dated period, on a `registration_form` (one Clubspot camp).

**Website (`schemas/website.yaml`)**

- `website_categories` (website.yaml:291): category pages at `/program-category/<slug>`. The home page shows every one as a card (csc-website `src/pages/index.astro:16`). Prod has 9: Summer Sailing Camps, Adult Sailing Classes, Junior Race Teams, then Doublehanded / Opti / ILCA Race Team (the team categories from the Nov 21 decision), Community Boating (coming soon), Performance Clinics (closed), Adventure Sailing (closed, no programs).
- `website_programs` (website.yaml:161): 15 pages at `/program/<slug>`. Each links to catalog programs through `website_programs_catalog_programs` (website.yaml:213). 10 are one page per program: the 7 summer pages, Adult Learn to Sail, and the 2 clinics. 4 race-team pages each cover several programs: Doublehanded = J/K/L Pod, Opti = Opti Development / Opti / Opti Regional, ILCA = ILCA Development / ILCA Regional, and 420 = 420 Race Team. Summer Sailfest links to no catalog program.
- `website_program_groups` (website.yaml:135): headings on a category page. Only Summer uses them: Guppies, Youth Sailing, Teen Sailing.
- `website_categories_programs` (website.yaml:317) lists a category's pages.

**Teams, rosters and Google Groups**

- **Team:** `programs.team = true`. 9 programs have it: J/K/L Pod, 420, two ILCA, and three Opti.
- **Google Group:** `programs.google_group_id` (gsuite.yaml:674, an extension field on a catalog table). `optis@` is shared by 3 programs, `ilcas@` by 2, and each pod and 420 has its own.
- **Roster membership:** a confirmed registration in a team program's offering that ended within the last 12 months (`TEAM_REGISTRATION`, platform `stacks/backend/community-rules.ts:68-108`). The Team role hook uses the same rule (`stacks/backend/group-policies.cjs:344`).
- **The roster page** (sail-team `/roster`) treats a **program area** as "the team" and each team program as a "division" (`src/model/roster.ts:164`, `src/directus/roster.ts:57,111`). It shows only if you can read `programs.team` (`src/directus/access.ts:57`).
- **Crew jobs:** `crew_terms.program_id` (crew.yaml:787). In prod, the 9 Parent Coordinator terms on J/K/L Pod are the only ones set. gsuite-sync puts each holder in the program's group.
- gsuite-sync still fills program groups from `clubspot_classes.program_id` (`src/syncs/gsuite/membership.ts:105`), not catalog offerings.

**The `teams` collection was never built.** It isn't in any schema on `origin/main`, and no branch or PR has it. [cyc-seattle/platform#332](https://github.com/cyc-seattle/platform/issues/332)'s "Left" list still has it: nested teams, each pod a team, taking the Google Groups and the team flag off programs. It waits on [cyc-seattle/platform#334](https://github.com/cyc-seattle/platform/issues/334)'s gsuite-sync change, and that issue is still open.

## 2. Proposed schema

These mirror each other:

| Planning (catalog)                | Families (catalog)                                              | Website only                                                           |
| --------------------------------- | --------------------------------------------------------------- | ---------------------------------------------------------------------- |
| `program_areas`: money, directors | **`teams`**: roster, Google Group, coaches, parent coordinators | `website_categories` (home cards), `website_program_groups` (headings) |

A program has one area, and at most one team. A web page belongs to a program or a team. `website_programs` goes away.

### `teams` (new, catalog, `core.yaml`)

| Field             | Type                                   | Note                                                                          |
| ----------------- | -------------------------------------- | ----------------------------------------------------------------------------- |
| `id`              | uuid                                   |                                                                               |
| `name`            | string                                 | Opti Race Team, J Pod                                                         |
| `parent_id`       | m2o `teams`, nullable                  | J, K and L Pod under Doublehanded Race Team (rev. 4 of the Nov 21 decision)   |
| `sort`            | integer                                |                                                                               |
| `archived_at`     | timestamp                              | soft delete                                                                   |
| `google_group_id` | m2o `google_groups` (in `gsuite.yaml`) | moves off `programs`. `optis@` and `ilcas@` stop being shared by several rows |

- `programs.team_id` (m2o `teams`, nullable) replaces `programs.team`. A program is on a team when it's set. This drops a flag that only labels a subset.
- `crew_terms.team_id` replaces `crew_terms.program_id`. Parent Coordinators and coaches hold a term on a team. The 9 prod terms move to the J/K/L Pod teams.
- **No link from offerings to teams.** The path is offering → product → program → team. A season's roster is the team's programs' offerings in that window, so a team lasts across years.
- **Roster membership doesn't change in kind.** It's still a confirmed registration in a team program's offering, within 12 months. The filter becomes `programs.team_id` not null.
- Proposed rows:
  - Doublehanded Race Team, with child teams J Pod, K Pod and L Pod
  - 420 Race Team
  - Opti Race Team (programs: Opti Development, Opti, Opti Regional; group `optis@`)
  - ILCA Race Team (programs: ILCA Development, ILCA Regional; group `ilcas@`)

### Page fields: on programs and teams, declared in `website.yaml`

These are extension fields, the way `gsuite.yaml` adds `programs.google_group_id` and `crm.yaml` adds `offerings.confirmed_count`. Both `programs` and `teams` get:

- `website_slug`: a page exists only when this is set. This is how a page is opt-in.
- `website_summary`
- `website_card_image`
- `website_banner`
- `website_body`
- `website_gallery`: a files junction
- On programs only, `website_group_id` (m2o `website_program_groups`)

The page's title is the program's or team's `name`. To use public names, rename three programs: Guppies Sailing to Guppies, ILCA Clinics to ILCA Performance Clinics, and Opti Clinics to Opti Performance Clinics.

Dropped, not moved:

- `status`: no slug means no page. Not being in a category means no card.
- `subtitle`: the site works out ages from the catalog.
- `card_link`, `card_button_label`, `registration_url`, `registration_label`: Register already comes from offerings and Clubspot (website.yaml:2457, 2623). [cyc-seattle/platform#332](https://github.com/cyc-seattle/platform/issues/332) had already listed these to drop.

### Website collections

- **`website_categories`** keeps its fields. Its rows drop to Summer Sailing Camps, Junior Race Teams and Adult Sailing Classes, plus Community Boating and Adventure Sailing only when they have programs. Its junction now lists **catalog programs and teams**, as `website_categories_programs` and `website_categories_teams`.
- **`website_program_groups`** stays website-only (`category_id`, `sort`, `title`) and gains **`team_id`** (m2o `teams`, nullable).
  - A group with a team takes its heading and contents from the team, so nothing is copied.
  - A group with no team, such as Youth Sailing or Teen Sailing, keeps its own title, and programs join it by `website_group_id`.
  - So yes: a race team **is** the catalog entity, and the website group points at it.

## 3. What changes and what goes away

**platform**

- **Migration 1 (teams):**
  - Create `teams`, `programs.team_id` and `crew_terms.team_id`.
  - Make the team rows above.
  - Move the Google Groups to teams, and move the 9 Parent Coordinator terms.
  - Drop `programs.team`, `programs.google_group_id` and `crew_terms.program_id`.
- **Code for migration 1:**
  - `community-rules.ts`: the team rules read `teams` instead of `programs.team` and `google_group_id` (lines 75, 101, 106, 214).
  - `group-policies.cjs:344`.
  - gsuite-sync (`run.ts`, `audit.ts`, `access-groups.ts`, `membership.ts`): a group's members become the team's registrations plus its crew terms. A child team's group nests in its parent's (`docs/google-groups-nesting.md`).
  - `src/schema/index.ts`.
  - The docs: planning-schema.md:14,89; crm-schema.md:19-21,84; crew-schema.md:69; access.md:20,61-67.
  - This is the part blocked on [cyc-seattle/platform#334](https://github.com/cyc-seattle/platform/issues/334): gsuite-sync has to read offerings, not `clubspot_classes.program_id`.
- **Migration 2 (pages):**
  - Add the page fields, then copy each `website_programs` row onto its program, or onto its team for the 4 race-team pages.
  - Point the category junctions at programs and teams, and set `team_id` on the new race-team groups under Junior Race Teams.
  - Delete the 3 team categories.
  - Drop `website_programs`, `website_programs_files` and `website_programs_catalog_programs`.
  - Update the Website Build policy and `WEBSITE_CATALOG_READS` (website-publish) so they read and watch `teams` and the programs' `website_*` fields.
  - Update `docs/website.md:15-17,33-48`.

**sail-team: a "Race Team" feature**

- **Routes:**
  - `/teams`: the teams you can see.
  - `/teams/$teamId`: the overview, with its Google Group, coaches and Parent Coordinators, and this season's offerings.
  - `/teams/$teamId/roster`: today's roster narrowed to one team, with child teams or programs as divisions.
  - `/roster`, `/roster/$teamId` and `/rosters` redirect to your own team's roster.
- **Model:** `buildTeams` groups by top-level team, not by program area (`src/model/roster.ts:164`). `src/directus/roster.ts` reads `programs.team_id` and `teams`.
- **Permissions:** the Team policy reads `teams` (name, parent, Google Group) for the teams you're on, as it reads team programs today. Crew read all teams. `canSeeRosters` becomes "can read `teams`" (`access.ts:57`).
- Update `features/rosters.feature`.

**csc-website**

- `snapshot.ts:239-278` and `model.ts:700-745` read programs, teams and groups in place of `website_programs`.
- New `src/pages/team/[slug].astro`. `program/[slug].astro` reads programs.
- The home page needs no change: it shows 3 cards once the categories are trimmed.
- **Redirects** (301s in `firebase.json`):
  - `/program/doublehanded-race-team`, `/program/opti-race-team`, `/program/laser-race-team` and `/program/420-race-team` go to `/team/...`.
  - `/program-category/doublehanded-race-team`, `/program-category/opti-race-team` and `/program-category/ilca-race-team` go to `/program-category/junior-race-teams`.
  - Program pages keep their `/program/` slugs.
- This touches [cyc-seattle/csc-website#18](https://github.com/cyc-seattle/csc-website/issues/18)'s design, which is in progress.

## 4. Questions for the maintainer

1. **Are pods their own teams?**
   - **Recommend:** yes, nested under Doublehanded Race Team, as decided Nov 21. Each pod has its own Google Group and Parent Coordinators.
   - Alternative: one Doublehanded Race Team, with the pods as its programs. Then each pod's group would have to stay on its program, which goes against "team fields off programs".
2. **Does a team last across seasons and years, or is there one per year?**
   - **Recommend:** it lasts, like a program. Seasons come from its offerings' dates.
   - Alternative: one team per year. That means copying every team each year, and the Google Groups would churn.
3. **Are Youth Sailing and Teen Sailing website-only?**
   - **Recommend:** yes, as headings on the Summer page. They have no roster, group or coaches of their own, and planning already has Summer as an area.
   - Alternative: a catalog "program group" for everything, which would need a kind enum and has no use outside the website.
4. **Where does 420 go?**
   - **Recommend:** its own top-level team (it has its own group, `420s@`), shown beside Doublehanded Race Team under Junior Race Teams.
   - Alternative: a child team of Doublehanded Race Team, like the pods.
5. **Where do team pages live?**
   - **Recommend:** `/team/<slug>`, with redirects from the old `/program/` addresses.
   - Alternative: keep `/program/<slug>` for teams too. That avoids redirects, but programs and teams then share one address space that Directus can't check.
6. **What happens to Performance Clinics and Summer Sailfest?**
   - **Recommend:** Performance Clinics becomes a heading under Junior Race Teams. Summer Sailfest gets a catalog program under Community Boating, or moves to a fixed page.
   - Alternative: Performance Clinics stays a fourth category card.

## Decided by the maintainer, 2026-11-28

1. **Pods are child groups.** J, K and L Pod sit under Doublehanded Race Team, each with its own Google Group and coordinators.
2. **Groups last across years,** like programs. A season comes from the offerings' dates.
3. **Program groups are a catalog concept,** for Youth Sailing and Teen Sailing as well as the race teams. This replaces the website-only `website_program_groups` and the separate `teams` table proposed above.
4. **One table.** A race team is a program group that also has team features: a roster, a Google Group, coaches and coordinators, and an optional parent group for the pods. 420 Race Team is its own top-level group.
5. **Short URLs for categories and groups,** such as `/summer-camps`, `/race-teams`, `/adult-sailing` and `/opti-race-team`. The old URLs redirect, because short URLs are better for search and for QR codes.
6. **Performance Clinics becomes a group under Junior Race Teams.** Summer Sailfest gets a catalog program under Community Boating, or becomes a fixed page.

Also decided: `website_programs` goes away, its page fields move onto catalog programs and groups, and a page is opt-in. Program categories stay website-only, the cards on the home page.

## Design

Answers to what the decisions above leave open, each agreed with the maintainer. Point 2 was revised on 2026-11-28: program categories became top-level program groups.

### 1. A race team is a subtype of a program group

- `program_groups` has a required `kind`: Group (`group`) or Race team (`race_team`). Its choices are fixed in the schema, like `products.kind`.
- `race_teams` is its subtype collection, per AGENTS.md: its own `id`, and `program_group_id`, a unique, required M2O whose picker filters on `kind` = `race_team`, restricting delete. It holds the team-only fields: the Google Group, and the Crew terms that link to it.
- `program_groups` reads it back through a one-row O2M alias, `race_teams`. In the Data Studio the alias is hidden unless `kind` is `race_team` (a field condition, like `products.program_area_id`), so a Group shows no team fields.
- Crew terms (coaches, Parent Coordinators) link to the race team. The Team role and roster rules key off the subtype: a registration counts when its offering's program's group has a `race_teams` row.
- `test/subtypes.test.ts` lists the new subtype.

### 2. Categories are the top of one tree of program groups

- Program groups form a tree: `program_groups.parent_id`, one parent each. Categories become top-level groups, and `website_categories`, its link tables and `website_program_groups` go.
  - Summer Camps > Guppies (a group of one, keeping its heading), Youth Sailing, Teen Sailing > their programs
  - Junior Race Teams > Opti Race Team, Doublehanded Race Team > J, K and L Pod, 420 Race Team, ILCA Race Team, Performance Clinics
  - Adult Sailing Classes > Adult Learn to Sail
  - Community Boating and Adventure Sailing, with no programs yet
- A program is in one group at most, at any level (`programs.program_group_id`). A group or program is on one page.
- A home page card is a top-level group with a page, not archived, with at least one program somewhere below it. So Community Boating and Adventure Sailing show only once they have programs. Cards sort by `sort`. No flag marks a card.
- A race team's parent team is its group's parent, when that's a race team. Sail Team's top-level teams are race teams whose parent isn't one.
- Directus can't stop a cycle. The site's build and Sail Team refuse one.
- The tree is what families see. Program areas are how programs are planned and booked, and the two needn't match. The notes say so.
- Google Group nesting follows `google_groups.parent_id` from Workspace. The sync never reads the tree.

### 3. Fields

**`program_groups`** (`core.yaml`, Catalog folder):

- `id`
- `name`, required: Summer Camps, Youth Sailing, Opti Race Team
- `kind`, required: Group (`group`) or Race team (`race_team`), validated like `products.kind`
- `parent_id`: M2O `program_groups`, nullable, restricting delete. Empty for a top-level group.
- `children`: O2M alias
- `race_teams`: one-row O2M alias, hidden unless `kind` is `race_team`
- `programs`: O2M alias of `programs.program_group_id`
- `sort`
- `archived_at`: soft delete

**`race_teams`** (`core.yaml`):

- `id`
- `program_group_id`: unique, required M2O, its picker filtered to `kind` = `race_team`, restricting delete
- `google_group_id`, declared in `gsuite.yaml`, set null on delete. It moves off `programs`.
- `crew_terms`: O2M alias of `crew_terms.race_team_id`, declared in `crew.yaml`, restricting delete, which replaces `crew_terms.program_id`

**`programs`** gains `program_group_id`, and loses `team` and `google_group_id`.

**Page fields**, the same on `programs` and `program_groups`, declared in `website.yaml` as extension fields in a collapsed Website field group:

- `website_slug`: nullable, unique in its collection. The page exists only when it's set.
- `website_summary`: the card's text
- `website_card_image`, `website_banner`: files
- `website_body`: Markdown, above the list of programs
- `website_bottom`: Markdown, below it
- `website_testimonial`
- `website_gallery`: sorted files M2M
- `website_faq_topics`: sorted M2M to `website_faq_topics`
- `website_crew_section_id`: M2O `website_crew_sections`

The page's title is the row's name. Dropped: `website_programs`' `status`, `subtitle`, `card_link`, `card_button_label`, `registration_url` and `registration_label`, and `website_categories.status`: the Register button comes from what's on sale. The migration renames Guppies Sailing to Guppies, ILCA Clinics to ILCA Performance Clinics, and Opti Clinics to Opti Performance Clinics.

Website Build reads `program_groups`, `race_teams.program_group_id` and the page fields, but not the Google Group. `website-publish` watches both.

### 4. URLs

- Top-level and other groups are at the root, `/<slug>`: `summer-camps`, `race-teams`, `adult-sailing`, `opti-race-team`, `doublehanded-race-team`, `ilca-race-team`, `420-race-team`, `performance-clinics`. A group has a page only if one is turned on.
- Programs stay at `/program/<slug>`.
- Fixed pages share the root (`[page].astro`). Directus checks group slugs among themselves; the site's build fails when a group and a fixed page collide.
- csc-website's `firebase.json` has a hand-written list of 301s, each straight to its new page, with no chains.

### 5. gsuite-sync moves with the race teams

- gsuite-sync re-keys from program to race team in the same PR as the `race_teams` migration, so the Team role, the roster and the Google Group move together.
- It keeps reading Clubspot. A team's members are the confirmed entries in classes whose program is in the team's group, their guardians, and the holders of crew terms on the team. A parent team gets only its own; its children's Google Groups reach it by nesting.
- Switching gsuite-sync to catalog offerings and registrations is a follow-up.

### 6. Summer Sailfest is a fixed page

It's a `website_pages` row at `/summer-sailfest`. Community Boating stays hidden until it has programs.

### 7. PR 2 switches the website's data at once

The pages migration copies `website_programs` and `website_categories` onto programs and groups, and drops the website-only collections in the same step. Today's site then fails to build, so the live static site, with its old addresses, stays up until csc-website's PR publishes the new one with its redirects.
