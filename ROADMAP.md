# Roadmap

What we're building to help run CYC Community Sailing Center (CSC), and where each piece stands. It's a map of issues across every cyc-seattle repo. An issue is still the source of truth for its own plan. This page only says what exists, what's next, and what's missing.

Update it when an issue opens, closes, or changes priority. Keep each line to one sentence and a link.

**Status:** ✅ shipped · 🚧 in progress · 📋 captured in an issue, not started · 💡 idea, no issue yet

## Dates that drive the work

The 2027 season sets the order. These come from CSC's 2027 strategic plan.

| When        | What has to be ready                                                                          |
| ----------- | --------------------------------------------------------------------------------------------- |
| Dec 1, 2026 | The 2027 Financial Model built in sail-team's Planning, to show the board                     |
| Dec 15      | Board sets 2027 direction: priorities, program schedule and capacity, pricing, capital list   |
| Dec 23      | Website updated with 2027 Summer and Adult Learn to Sail programs and prices                  |
| Jan 2027    | Board approves the 2027 budget. Instructor applications open                                  |
| Feb 2027    | Launch go/no-go: pricing live, registration tested, households told, staff hired, boats ready |
| Feb 22      | Summer camp and spring race team registration opens. Parent roster live for the season        |
| Summer 2027 | Camp runs: coaches need rosters, attendance, and medical information on the dock              |

## Website launch, Dec 23

The public website leaves Wix with the 2027 programs and prices. Its pages come from the platform's own data, and its forms reach tools CSC runs itself ([cyc-seattle/platform#150](https://github.com/cyc-seattle/platform/issues/150)). Everything below is P1. Backups ([cyc-seattle/platform#170](https://github.com/cyc-seattle/platform/issues/170)) aren't needed by then. The preview is at csc-website.web.app.

1. ✅ Crew tracks volunteers and staff, and the site's Our Crew and Meet Our Crew come from it ([cyc-seattle/platform#263](https://github.com/cyc-seattle/platform/issues/263)). ✅ Each crew member is put on the lists and pages they show on, which splits the coaches into doublehanded and singlehanded ([cyc-seattle/platform#464](https://github.com/cyc-seattle/platform/issues/464)).
2. ✅ Program pages keep the site's structure and link to one catalog of offerings, with three team categories ([cyc-seattle/platform#332](https://github.com/cyc-seattle/platform/issues/332)).
3. 🚧 Dates, prices, ages, spots and Register come from the catalog and Clubspot ([cyc-seattle/platform#333](https://github.com/cyc-seattle/platform/issues/333)). The 2027 offerings go in after the Dec 15 vote, then the Clubspot camps are made from them.
4. 🚧 FreeScout runs in prod as the shared inbox ([cyc-seattle/platform#182](https://github.com/cyc-seattle/platform/issues/182)). Left: the inbox@ user, buying its modules, and connecting info@.
5. 🚧 Listmonk runs on the platform for the newsletter ([cyc-seattle/platform#180](https://github.com/cyc-seattle/platform/issues/180)). Left: the AWS account and SES, the DNS move, and importing Mailchimp's list.
6. ✅ The contact form emails info@, and the newsletter form signs up to Listmonk ([cyc-seattle/csc-website#9](https://github.com/cyc-seattle/csc-website/issues/9)). They work on the public domain once DNS moves.
7. 📋 DNS in Cloud DNS with Google DKIM ([cyc-seattle/platform#210](https://github.com/cyc-seattle/platform/issues/210)), then the domain moves to the new site and Wix is cancelled ([cyc-seattle/platform#211](https://github.com/cyc-seattle/platform/issues/211)).
8. ✅ The site publishes on each content change ([cyc-seattle/csc-website#8](https://github.com/cyc-seattle/csc-website/issues/8)). 🚧 The Google Analytics tag ([cyc-seattle/csc-website#10](https://github.com/cyc-seattle/csc-website/issues/10)).
9. ✅ One consistent design on every page, with new schedule views for camps and race teams ([cyc-seattle/csc-website#18](https://github.com/cyc-seattle/csc-website/issues/18)). Picking it round by round from previews.
10. ✅ Plans link to the catalog, and the approved 2027 plan reaches it through a sync from Sail Team, with each offering's schedule and activities ([cyc-seattle/platform#395](https://github.com/cyc-seattle/platform/issues/395)). Plan keys go away.
11. ✅ Program groups and race teams in the catalog, with program pages on programs and groups and short addresses like /summer-camps ([cyc-seattle/platform#404](https://github.com/cyc-seattle/platform/issues/404)). Sail Team gets a Race Team feature with Roster as one page. 📋 Managing groups and race teams in Sail Team ([cyc-seattle/sail-team#150](https://github.com/cyc-seattle/sail-team/issues/150), P3).
12. 🚧 Each program shows its last season until the next is on sale, and Register goes grey once Clubspot sign-ups close ([cyc-seattle/csc-website#30](https://github.com/cyc-seattle/csc-website/issues/30)).
13. 🚧 Site-wide polish: notice cards and white panels instead of text on grey, Contact Us with a map, one photo and crew card style with a pop-up album, program page tops, footer icons ([cyc-seattle/csc-website#33](https://github.com/cyc-seattle/csc-website/issues/33)).

## Where things stand

### Planning and finance

- ✅ Planning model, engine, and saved plan versions in Directus ([cyc-seattle/workplace#6](https://github.com/cyc-seattle/workplace/issues/6) phase 2).
- ✅ Planning pages in sail-team: each plan's P&L, versions, compare, live draft numbers, reports on real data ([cyc-seattle/sail-team#58](https://github.com/cyc-seattle/sail-team/issues/58), [cyc-seattle/sail-team#67](https://github.com/cyc-seattle/sail-team/pull/67)).
- 🚧 Build the 2027 plan with a planner's agent. This is the MVP's last step ([cyc-seattle/workplace#6](https://github.com/cyc-seattle/workplace/issues/6) step 13).
- ✅ Start next year's plan as a copy of this year's, for the agent to move the dates ([cyc-seattle/platform#369](https://github.com/cyc-seattle/platform/issues/369)).
- 🚧 Planning as a set of easier reports ([cyc-seattle/sail-team#63](https://github.com/cyc-seattle/sail-team/issues/63)).
- ✅ The planning overview links to the program pages, and both pages share the same reports ([cyc-seattle/sail-team#206](https://github.com/cyc-seattle/sail-team/issues/206)).
- ✅ Revenue and expenses explains every line on hover, with sublines, the MTDC share shown once, and a Net | Bonus base view of the Performance Director's bonus ([cyc-seattle/platform#552](https://github.com/cyc-seattle/platform/issues/552), [cyc-seattle/sail-team#215](https://github.com/cyc-seattle/sail-team/issues/215)).
- ✅ Explanations are built from stored values (quantities, average rates, share percentages), never from text, and the bonus base charges shared costs on bonus direct costs ([cyc-seattle/platform#554](https://github.com/cyc-seattle/platform/issues/554)).
- ✅ Edit offerings' fees, targets and capacity with the assumptions, not in the offerings table, and every page saves with one bar ([cyc-seattle/sail-team#207](https://github.com/cyc-seattle/sail-team/issues/207)).
- 📋 Free-text rules and a planning agent that assigns staff and boats ([cyc-seattle/platform#149](https://github.com/cyc-seattle/platform/issues/149)).
- ✅ Separate instructor and coach boat ratios, with coach boat warnings that name the time ([cyc-seattle/platform#471](https://github.com/cyc-seattle/platform/issues/471)).
- ✅ Trip costs (airfare, lodging, miles, fees) as allocations on activities ([cyc-seattle/platform#477](https://github.com/cyc-seattle/platform/issues/477)).
- 🚧 Each offering's hours on the water, for money per hour on the Offerings and Programs tables ([cyc-seattle/platform#506](https://github.com/cyc-seattle/platform/issues/506), P1).
- ✅ On and off the water as times on the activity, money per hour on activity time, and a two-tone bar on the plan calendar ([cyc-seattle/platform#538](https://github.com/cyc-seattle/platform/issues/538)).
- ✅ Frozen plans are never recalculated or unlocked, their inputs follow schema changes that keep their meaning, and an old plan is updated by re-planning it as a new version ([cyc-seattle/platform#540](https://github.com/cyc-seattle/platform/issues/540)).
- ✅ A block with no offerings charges a program area, for camp setup and other work with no camp to charge ([cyc-seattle/platform#542](https://github.com/cyc-seattle/platform/issues/542)).
- ✅ Boats can be out without being on the water, for boats at anchor overnight ([cyc-seattle/platform#544](https://github.com/cyc-seattle/platform/issues/544)).
- ✅ Save a checkpoint of a draft plan, and start a new draft from it to recover from a bad edit ([cyc-seattle/platform#547](https://github.com/cyc-seattle/platform/issues/547)).
- 📋 How many sailors are on the water at once, as a cap or a share, for rotations and regattas ([cyc-seattle/platform#496](https://github.com/cyc-seattle/platform/issues/496), P1).
- 📋 Say who provides each activity's boats: CSC, a charter, participants or a regatta host ([cyc-seattle/platform#532](https://github.com/cyc-seattle/platform/issues/532), P1).
- 📋 Say "participants", not "sailors", in fields, warnings and labels ([cyc-seattle/platform#495](https://github.com/cyc-seattle/platform/issues/495)).
- 🚧 Edit a program area's assumptions in the app ([cyc-seattle/sail-team#119](https://github.com/cyc-seattle/sail-team/issues/119)).
- 📋 A QuickBooks Online sync into `actuals`, the step before tracking against the plan ([cyc-seattle/platform#274](https://github.com/cyc-seattle/platform/issues/274)).
- 📋 Plan offerings on screen, and track each term against its plan ([cyc-seattle/sail-team#30](https://github.com/cyc-seattle/sail-team/issues/30)). The Tracking page's journeys are written and pending ([cyc-seattle/sail-team#37](https://github.com/cyc-seattle/sail-team/pull/37)).
- 📋 Screens for the rates and shared costs every plan uses ([cyc-seattle/sail-team#31](https://github.com/cyc-seattle/sail-team/issues/31)).
- ✅ Two kinds of planners: Plan Admin sets the rules (Operations Plan, freezing, plans active from a date), and Plan Writers plan programs ([cyc-seattle/platform#251](https://github.com/cyc-seattle/platform/issues/251)).
- 📋 Safety rules, such as coach boats per sailboat, set by the finance committee ([cyc-seattle/platform#249](https://github.com/cyc-seattle/platform/issues/249)).
- ✅ Count boats and coach boats by class from the asset list, by date, with charters by the day ([cyc-seattle/platform#126](https://github.com/cyc-seattle/platform/issues/126), which takes in [cyc-seattle/platform#206](https://github.com/cyc-seattle/platform/issues/206)).
- ✅ Allocate for a full program and check capacity at max, with breakeven figures ([cyc-seattle/platform#250](https://github.com/cyc-seattle/platform/issues/250)). A block costs every coach and boat it's given ([cyc-seattle/platform#287](https://github.com/cyc-seattle/platform/issues/287)).
- ✅ One plan model: a Financial Plan holds its plans, freezing is one-way, and notes are short ([cyc-seattle/platform#276](https://github.com/cyc-seattle/platform/issues/276)).
- ✅ The plan list edits in place: Active dates, Freeze, and drafts and archived plans on toggles ([cyc-seattle/sail-team#102](https://github.com/cyc-seattle/sail-team/issues/102)).
- 📋 Plans record the catalog revisions they were calculated from, and each figure explains how it's calculated ([cyc-seattle/platform#475](https://github.com/cyc-seattle/platform/issues/475), P2). Step 1 before the 2027 plans are frozen.
- 📋 A draft's numbers are worked out again when a new engine deploys ([cyc-seattle/platform#284](https://github.com/cyc-seattle/platform/issues/284)).
- ✅ Winter programs that cross the year sit whole in one plan ([cyc-seattle/platform#252](https://github.com/cyc-seattle/platform/issues/252)).
- ✅ A P&L per term, and bonuses paid per term ([cyc-seattle/platform#255](https://github.com/cyc-seattle/platform/issues/255)).
- ✅ Indirect costs split by MTDC share, and each bonus with its own bonus rate and Shared Cost Rate ([cyc-seattle/platform#498](https://github.com/cyc-seattle/platform/issues/498)).
- 📋 Show revenue as enrollment × fee, with the card fees families pay shown apart ([cyc-seattle/platform#328](https://github.com/cyc-seattle/platform/issues/328)).
- 📋 Check the 2026 model against the treasurer's workbook ([cyc-seattle/platform#145](https://github.com/cyc-seattle/platform/issues/145)).
- 📋 Planning fixes: [cyc-seattle/platform#208](https://github.com/cyc-seattle/platform/issues/208), [cyc-seattle/platform#139](https://github.com/cyc-seattle/platform/issues/139), [cyc-seattle/platform#138](https://github.com/cyc-seattle/platform/issues/138).

### Households and registrations

- ✅ clubspot-sync copies people, households, registrations, and billing from Clubspot every hour.
- ✅ Household page: a guardian can change names, phones, schools, and whether to share contact details ([cyc-seattle/sail-team#34](https://github.com/cyc-seattle/sail-team/issues/34)).
- ✅ Team rosters, searchable and usable on a phone ([cyc-seattle/sail-team#49](https://github.com/cyc-seattle/sail-team/issues/49)).
- 📋 A household sees its own registrations and medical information ([cyc-seattle/sail-team#40](https://github.com/cyc-seattle/sail-team/issues/40)).
- 📋 Manage waivers from the Household page ([cyc-seattle/sail-team#59](https://github.com/cyc-seattle/sail-team/issues/59)).
- 📋 Preferred names beside legal names ([cyc-seattle/platform#168](https://github.com/cyc-seattle/platform/issues/168)).
- 📋 A staff view of each household, and a list of records to fix ([cyc-seattle/sail-team#29](https://github.com/cyc-seattle/sail-team/issues/29)).
- 📋 See what's missing in each term's data, and fix what the sync can't ([cyc-seattle/platform#127](https://github.com/cyc-seattle/platform/issues/127)).
- 📋 Say once what each program is: level, boat class, kind, and pathway ([cyc-seattle/platform#228](https://github.com/cyc-seattle/platform/issues/228)).
- 📋 Sync fixes: [cyc-seattle/platform#157](https://github.com/cyc-seattle/platform/issues/157) (P1), [cyc-seattle/platform#158](https://github.com/cyc-seattle/platform/issues/158), [cyc-seattle/platform#169](https://github.com/cyc-seattle/platform/issues/169), [cyc-seattle/platform#196](https://github.com/cyc-seattle/platform/issues/196).

### Programs, coaches, and staff

- 📋 Program rosters for coaches: attendance, medical information, and contacts ([cyc-seattle/sail-team#39](https://github.com/cyc-seattle/sail-team/issues/39)).
- 📋 A list of named coaches to assign to offerings, with hours and pay ([cyc-seattle/platform#125](https://github.com/cyc-seattle/platform/issues/125)).
- 📋 Sync Clubspot administrators into Directus ([cyc-seattle/platform#162](https://github.com/cyc-seattle/platform/issues/162)).

### Boats and facilities

- 📋 A register of CSC's boats, charters, damage, and storage, with each program charged for what it uses ([cyc-seattle/platform#126](https://github.com/cyc-seattle/platform/issues/126)).
- 🚧 Edit lists in place in Sail Team, like a spreadsheet, with one Save ([cyc-seattle/sail-team#158](https://github.com/cyc-seattle/sail-team/issues/158), P2). ✅ Inventory's assets ([cyc-seattle/sail-team#159](https://github.com/cyc-seattle/sail-team/pull/159)).
- ✅ Inventory: an editable model on every asset, and an assets table grouped by class or location ([cyc-seattle/sail-team#202](https://github.com/cyc-seattle/sail-team/issues/202)).

### Calendar and directory

- 📋 Regattas, clinics, and school holidays on one calendar ([cyc-seattle/platform#124](https://github.com/cyc-seattle/platform/issues/124)).
- 📋 The organizations and venues other pages refer to ([cyc-seattle/platform#128](https://github.com/cyc-seattle/platform/issues/128)).

### Marketing, website, and email

- ✅ Short links at cycsailing.center, managed in sail-team ([cyc-seattle/sail-team#55](https://github.com/cyc-seattle/sail-team/issues/55)).
- ✅ gsuite-sync keeps class and program Google Groups up to date from the CRM.
- 🚧 Public website off Wix, built from Directus ([cyc-seattle/platform#150](https://github.com/cyc-seattle/platform/issues/150), [cyc-seattle/platform#210](https://github.com/cyc-seattle/platform/issues/210), [cyc-seattle/platform#211](https://github.com/cyc-seattle/platform/issues/211), [cyc-seattle/csc-website#8](https://github.com/cyc-seattle/csc-website/issues/8), [cyc-seattle/csc-website#9](https://github.com/cyc-seattle/csc-website/issues/9)). See [Website launch, Dec 23](#website-launch-dec-23).
- 📋 Program pages link to the catalog programs they cover ([cyc-seattle/platform#332](https://github.com/cyc-seattle/platform/issues/332), P1), with dates, prices and Register from Clubspot ([cyc-seattle/platform#333](https://github.com/cyc-seattle/platform/issues/333), P1).
- 📋 A privacy page: analytics cookies and what the forms collect ([cyc-seattle/csc-website#50](https://github.com/cyc-seattle/csc-website/issues/50), P3).
- 📋 A calendar of every practice, class and camp, from the catalog's activities ([cyc-seattle/csc-website#19](https://github.com/cyc-seattle/csc-website/issues/19), P3). ✅ A public calendar page filtered by program, with Google Calendar and iCal feeds, and regional calendars imported nightly. 📋 Sail Team calendar pages for families and staff ([cyc-seattle/platform#124](https://github.com/cyc-seattle/platform/issues/124)).
- 🚧 Catalog sessions, one to one with Clubspot's, and activity blocks in the catalog ([cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430)).
- ✅ Terms on every offering, in the plan and the catalog ("2026 Spring", or "2026" for the year) ([cyc-seattle/platform#457](https://github.com/cyc-seattle/platform/issues/457)).
- 📋 Sync to Clubspot: the catalog's sessions and offerings written to Clubspot, after Sync from plan ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)).
- ✅ Directus stays up under ordinary load: bulk edits, syncs and publishes ([cyc-seattle/platform#426](https://github.com/cyc-seattle/platform/issues/426)).
- 🚧 The catalog's history from 2024: past programs, offerings and schedules, backfilled from Clubspot ([cyc-seattle/platform#413](https://github.com/cyc-seattle/platform/issues/413), P3).
- 📋 How the programs are doing, and lists of households to contact ([cyc-seattle/sail-team#28](https://github.com/cyc-seattle/sail-team/issues/28)).
- 📋 Newsletter on Listmonk and Amazon SES, in place of Mailchimp, by Dec 23 ([cyc-seattle/platform#180](https://github.com/cyc-seattle/platform/issues/180), P1).
- 📋 Newsletter subscribers become People in the CRM, after the launch ([cyc-seattle/platform#339](https://github.com/cyc-seattle/platform/issues/339)).
- 📋 Shared inbox on FreeScout, in place of Google's Collaborative Inbox, by Dec 23 ([cyc-seattle/platform#182](https://github.com/cyc-seattle/platform/issues/182), P1).
- 📋 Photo albums in Directus, for a rotating sign-in background, website galleries, and event slideshows ([cyc-seattle/platform#383](https://github.com/cyc-seattle/platform/issues/383), P3).
- 📋 Replace Todoist with a self-hosted task manager ([cyc-seattle/platform#181](https://github.com/cyc-seattle/platform/issues/181)).
- 📋 Read Clubspot's events, messages, e-signatures, and accounting ([cyc-seattle/clubspot-sdk#11](https://github.com/cyc-seattle/clubspot-sdk/issues/11)).

### Volunteers

- 📋 Volunteer sign-ups without signing in, with hours kept for employer matching ([cyc-seattle/sail-team#66](https://github.com/cyc-seattle/sail-team/issues/66)).

### Signing in and access

- ✅ Four roles (Community, Team, Crew, Admin) and groups for extra access ([platform docs/access.md](https://github.com/cyc-seattle/platform/blob/main/docs/access.md)).
- 📋 A clearer sign-in page, with tests so it stops breaking ([cyc-seattle/platform#152](https://github.com/cyc-seattle/platform/issues/152), P1), and Google sign-in fixes ([cyc-seattle/platform#201](https://github.com/cyc-seattle/platform/issues/201), [cyc-seattle/platform#204](https://github.com/cyc-seattle/platform/issues/204)).
- 📋 Crew: volunteers and staff, with committees, positions, terms, qualifications such as first aid and SafeSport, and public profiles for the website, by Dec 23 ([cyc-seattle/platform#263](https://github.com/cyc-seattle/platform/issues/263), P1).
- 📋 Permissions from Crew's committees and positions, kept in sync, after the launch ([cyc-seattle/platform#334](https://github.com/cyc-seattle/platform/issues/334), P2).
- 📋 Links shown only to the people they're for, so role-only tools leave the account menu ([cyc-seattle/platform#272](https://github.com/cyc-seattle/platform/issues/272)).
- 📋 More than one login for a person, such as a personal and a work email, each with the person's access ([cyc-seattle/platform#329](https://github.com/cyc-seattle/platform/issues/329), P2).

### Protecting people's data

- 🚧 Remove production data from the repos, retire old migrations, and guard against it ([cyc-seattle/platform#509](https://github.com/cyc-seattle/platform/issues/509), P0).
- 📋 Remove leaked personal data from git history ([cyc-seattle/platform#525](https://github.com/cyc-seattle/platform/issues/525), P1).
- 📋 An agent twin per person, through an agent-only MCP login ([cyc-seattle/platform#518](https://github.com/cyc-seattle/platform/issues/518), P1).
- 📋 Label every schema field red, yellow or green, and derive policies from the labels ([cyc-seattle/platform#519](https://github.com/cyc-seattle/platform/issues/519), P2).
- 📋 A private channel for changes to specific prod rows ([cyc-seattle/platform#520](https://github.com/cyc-seattle/platform/issues/520), P2).
- 📋 A hash-based check that fails a PR adding a real red or yellow value ([cyc-seattle/platform#521](https://github.com/cyc-seattle/platform/issues/521), P2).
- 📋 A fixture capture tool for tests with made-up data ([cyc-seattle/platform#522](https://github.com/cyc-seattle/platform/issues/522), P3).
- 📋 Limit how long red and yellow data lives in logs, transcripts and dumps ([cyc-seattle/platform#523](https://github.com/cyc-seattle/platform/issues/523), P3).
- 📋 A media-release flag, so the website uses only released photos ([cyc-seattle/platform#524](https://github.com/cyc-seattle/platform/issues/524), P3).

### Keeping it running

- 📋 Backups outside Cloud SQL, a restore drill, and uptime checks ([cyc-seattle/platform#170](https://github.com/cyc-seattle/platform/issues/170), P1).
- 🚧 Lower the cloud bill: paid metrics off, pods right-sized, old images deleted, a $150 budget alert, and dev dropped, with every test run before merge and merges going straight to prod (done Nov 25); a measured bill and an agreed target remain ([cyc-seattle/platform#171](https://github.com/cyc-seattle/platform/issues/171)).
- ✅ Job alerts that fit how often each job runs: hourly syncs alert after 3 missed runs, and calendar-import runs twice a day, retries twice, and alerts when 3 tries fail or 23.5 hours pass with no success (done Nov 29) ([cyc-seattle/platform#418](https://github.com/cyc-seattle/platform/issues/418), P1).
- 📋 Run the platform on one Talos VM instead of GKE, after the launch work merges ([cyc-seattle/platform#360](https://github.com/cyc-seattle/platform/issues/360), P2).
- ✅ Drop the merge queue: `main` deploys to dev after each merge, integration tests run after each deploy, and only maintainers merge while contributors push branches ([cyc-seattle/platform#280](https://github.com/cyc-seattle/platform/issues/280), P1).
- ✅ A style guide in sail-team's Storybook and a ux-review skill ([cyc-seattle/sail-team#101](https://github.com/cyc-seattle/sail-team/issues/101)), a schema-review skill ([cyc-seattle/platform#275](https://github.com/cyc-seattle/platform/issues/275)), and a docs site for platform ([cyc-seattle/platform#278](https://github.com/cyc-seattle/platform/issues/278)).
- 📋 Engineering upkeep lives in each repo's P2 and P3 issues and isn't listed here.

## Ideas without an issue yet

These came from comparing the issues above with how CSC actually runs: the 2027 strategic plan's milestones, the monthly finance checklist, the season's household emails, and boat and trailer upkeep. Each one builds on data the platform already has.

- ✅ A fast merge queue: the queue only deploys to dev, a nightly run tests it and files an issue on failure, and both repos take turns on dev ([cyc-seattle/platform#161](https://github.com/cyc-seattle/platform/issues/161), P1; [cyc-seattle/.github#34](https://github.com/cyc-seattle/.github/issues/34), [cyc-seattle/.github#35](https://github.com/cyc-seattle/.github/issues/35)).

### Before registration opens (Feb 2027)

- 💡 **Season launch checklist.** One page per program per season: prices approved, website updated, Clubspot registration set up and tested, households told, staff hired, boats ready. The February go/no-go becomes a page the board can read, instead of a meeting full of status updates. It's also a template that makes each season repeatable without the chair.
- 💡 **Scholarships.** An application form, decisions made against a written method, and awards tracked against the scholarship share in the plan. Today requests are reviewed by hand each week, and the website's scholarship page is hard to find.
- 💡 **Scheduled emails to households.** Emails sent on a schedule from registrations: two weeks before a session, the week before, and what to bring. Today each camp week's emails are a separate to-do. This needs the Listmonk and SES work in [cyc-seattle/platform#180](https://github.com/cyc-seattle/platform/issues/180), which is only about the newsletter today.
- 💡 **Where registrations came from.** Tag short links and QR codes by campaign, and count the registrations each one led to. The monthly Google Ads review then has real numbers behind it.

### Before summer camp

- 💡 **Safety records.** Incident and near-miss reports, a daily log of who went out on which boats and the weather call, and a flag on the coach roster for sailors with rescue medication (EpiPen, inhaler). It fits beside [cyc-seattle/sail-team#39](https://github.com/cyc-seattle/sail-team/issues/39).
- 💡 **Hiring instructors.** Applications, offers, visa deadlines, and certifications in one place, which become the coach list in [cyc-seattle/platform#125](https://github.com/cyc-seattle/platform/issues/125) once someone is hired. Visa delays caused the most slippage in 2026.
- 💡 **Boat repairs and readiness.** A repair list for each boat, pre-season checks, a parts shopping list, and trailer titles and registrations with renewal dates. [cyc-seattle/platform#126](https://github.com/cyc-seattle/platform/issues/126) records the boats and their cost, but not the work to keep them sailing.
- 💡 **Enrollment against plan.** Each offering's sign-ups and waitlist compared with the plan's expected sailors, with a note when one fills early or is short a few weeks out. Program directors can then add a section or push marketing in time. [cyc-seattle/sail-team#30](https://github.com/cyc-seattle/sail-team/issues/30) tracks money against plan, not sign-ups.

### For the board and the year

- 💡 **Monthly close and board report.** The monthly finance checklist (Clubspot payouts, bank, PayPal and Venmo, scholarships, donations, B&O tax) as a guided page that records actuals, then produces budget vs. actuals and the board report. Actuals are designed in the planning model but not built.
- 💡 **Operating goals.** The goals spreadsheet each program updates monthly, kept in the platform with owners and dates, and shown on the board report.
- 💡 **Program reviews.** A short survey to households after each session, and each season's "high tide, low tide, asks" review stored with that season's numbers. Next year's plan can start from them.
- 💡 **Donations and grants.** Donors, gifts, grant deadlines, and employer matches in one place. The planning model already shows fundraising and capital separately, but nothing records where the money comes from. Volunteer hours in [cyc-seattle/sail-team#66](https://github.com/cyc-seattle/sail-team/issues/66) feed employer matches too.
- 💡 **Who does what.** A list of every recurring job (check info@, update the mailing list, reconcile the bank, send the community meeting invite) with its owner and how often it happens. The 2027 plan's goal is to make the chair role lighter, and this shows what has to be handed off. It could be the first use of the Todoist replacement.

## Clean-up found while researching

- [cyc-seattle/sail-team#1](https://github.com/cyc-seattle/sail-team/issues/1) has steps 4–17 unchecked, though Planning and Rosters have shipped. Check them off or close it.
- [cyc-seattle/sail-team#65](https://github.com/cyc-seattle/sail-team/issues/65) is from the isthmia era: it describes the portal and Authentik groups. Team rosters shipped in [cyc-seattle/sail-team#38](https://github.com/cyc-seattle/sail-team/pull/38) and [cyc-seattle/sail-team#49](https://github.com/cyc-seattle/sail-team/issues/49). Close it or rewrite it for school rosters.
- [cyc-seattle/platform#181](https://github.com/cyc-seattle/platform/issues/181) still depends on isthmia issues and mentions oauth2-proxy. platform's `docs/architecture.md` still links the isthmia copies under "Later".
- Most feature issues have no P0–P3 label, so priority only shows for engineering upkeep. Labeling the features above would make this page's order match the labels.
