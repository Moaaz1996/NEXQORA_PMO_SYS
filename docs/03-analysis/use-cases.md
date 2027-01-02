# Use Cases — NEXQORA

| Version | Date | Author | Status |
|---|---|---|---|
| 1.0 | 2027-01-02 | business-analyst | In review |

## 1. Actors

| Actor | Type | Description |
|---|---|---|
| Platform Admin, platform sub admin | Primary | Runs NEXQORA, with a separate login address |
| PMO Admin, PMO team member | Primary | Creates, invites and follows workspaces, view only |
| Workspace Admin, sub admin | Primary | Runs one workspace and its users |
| Member (user) | Primary | Works by permission. Every user takes a place in the plan |
| Visitor | Primary | Sends the interest form |
| Customer's developer | Primary | Uses the API and webhooks |
| Microsoft, Google | System | Sign-in, calendar, email |
| Moyasar, ZATCA | System | Payment, e-invoices |
| AI provider | System | Answers with the customer's own key |
| Email service | System | Sends emails |

Partners are not actors, because they cannot log in.

## 2. Use case overview

```mermaid
flowchart LR
  visitor(["Visitor"])
  padmin(["Platform Admin"])
  pmo(["PMO Admin"])
  wadmin(["Workspace Admin"])
  member(["Member"])
  subgraph NEXQORA
    UC001(("UC-001 Accept an invitation and sign in"))
    UC002(("UC-002 Sign in to the platform area"))
    UC003(("UC-003 Manage users and permissions"))
    UC004(("UC-004 Switch workspace"))
    UC005(("UC-005 Set up a workspace"))
    UC006(("UC-006 Create a workspace as a PMO"))
    UC007(("UC-007 Invite an existing workspace"))
    UC008(("UC-008 Set limits, tracking and PMO team"))
    UC009(("UC-009 Remove a workspace from a PMO"))
    UC010(("UC-010 Follow linked workspaces"))
    UC011(("UC-011 Manage products"))
    UC012(("UC-012 Manage partners and their products"))
    UC013(("UC-013 Manage services"))
    UC014(("UC-014 Manage documents and versions"))
    UC015(("UC-015 Keep and show credentials"))
    UC016(("UC-016 Run and close phases"))
    UC017(("UC-017 Plan roadmap, timeline and baseline"))
    UC018(("UC-018 Manage work on the board"))
    UC019(("UC-019 Control risks, issues, workload and budget"))
    UC020(("UC-020 Hold a meeting and follow actions"))
    UC021(("UC-021 Search, report, import and export"))
    UC022(("UC-022 Use AI"))
    UC023(("UC-023 Set notifications, automations and custom fields"))
    UC024(("UC-024 Connect other tools"))
    UC025(("UC-025 Buy, change and pay a plan"))
    UC026(("UC-026 Trial, lock and open again"))
    UC027(("UC-027 Run the platform"))
    UC028(("UC-028 Send interest"))
    UC029(("UC-029 Get help"))
    UC030(("UC-030 Check the log and personal data"))
    UC031(("UC-031 Use Arabic or English"))
  end
  visitor --- UC028
  padmin --- UC002
  padmin --- UC027
  padmin --- UC028
  padmin --- UC029
  padmin --- UC030
  pmo --- UC006
  pmo --- UC007
  pmo --- UC008
  pmo --- UC009
  pmo --- UC010
  pmo --- UC022
  pmo --- UC025
  pmo --- UC026
  wadmin --- UC003
  wadmin --- UC005
  wadmin --- UC007
  wadmin --- UC009
  wadmin --- UC016
  wadmin --- UC022
  wadmin --- UC023
  wadmin --- UC024
  wadmin --- UC025
  wadmin --- UC026
  wadmin --- UC030
  member --- UC001
  member --- UC004
  member --- UC011
  member --- UC012
  member --- UC013
  member --- UC014
  member --- UC015
  member --- UC016
  member --- UC017
  member --- UC018
  member --- UC019
  member --- UC020
  member --- UC021
  member --- UC024
  member --- UC029
  member --- UC031
```

The Workspace Admin can also do everything a member can.

## 3. Use case specifications

### UC-001 — Accept an invitation and sign in

| Field | Value |
|---|---|
| Primary actor | Invited person |
| Preconditions | An invitation was sent |
| Trigger | The person opens the link |
| Postconditions (success) | The account is active and the right page opens |
| Postconditions (failure) | No access is given |
| Related | FR-001, FR-002, FR-003, FR-004, FR-006, FR-007; US-001, US-002, US-003, US-005, US-006; EC-001, EC-002, EC-004, EC-005, EC-007, EC-008 |
| Priority | Must |

**Main success flow**
1. Opens the link and chooses Microsoft, Google or email.
2. System checks the link, its age and the email address.
3. Person finishes the sign-in, with an authenticator code when email is used.
4. System activates the account and adds the workspace or PMO.
5. First user of a customer chooses PMO or Product based.
6. System opens the PMO page or the new workspace.

**Alternative flows**
- 2a. The person already has an account → the workspace is added to it.
- 5a. The person was invited into an existing workspace → no question is asked.

**Exception flows**
- E1. Link too old, used or replaced → refused, the admin can send a new one.
- E2. Other email address → refused, with the invited address in short form.
- E3. 5 wrong attempts → blocked for 30 minutes.

**Business rules applied:** RULE-001, RULE-002, RULE-003, RULE-004, RULE-005, RULE-006, RULE-008, RULE-009, RULE-010, RULE-011, RULE-022

### UC-002 — Sign in to the platform area

| Field | Value |
|---|---|
| Primary actor | Platform Admin, platform sub admin |
| Preconditions | A platform account exists |
| Trigger | The user opens the platform login address |
| Postconditions (success) | The platform area opens |
| Postconditions (failure) | No access, the attempt is logged |
| Related | FR-005; US-004; EC-006 |
| Priority | Must |

**Main success flow**
1. Opens the platform address and signs in.
2. System always asks for the authenticator code.
3. System opens the sections the user may see.

**Alternative flows**
- 2a. Phone lost → recovery code.

**Exception flows**
- E1. Customer account → refused with a neutral message.
- E2. 5 wrong attempts → blocked for 30 minutes and an email is sent.

**Business rules applied:** RULE-007, RULE-008

### UC-003 — Manage users and permissions

| Field | Value |
|---|---|
| Primary actor | Workspace Admin, sub admin |
| Preconditions | The workspace is active |
| Trigger | The admin opens Users |
| Postconditions (success) | The user has exactly the chosen access |
| Postconditions (failure) | Nothing changes |
| Related | FR-009, FR-010, FR-011, FR-012, FR-013, FR-014; US-008, US-009, US-010, US-011; EC-003, EC-010, EC-011, EC-012, EC-013, EC-014, EC-032 |
| Priority | Must |

**Main success flow**
1. Admin enters name, email, mobile number, job role and permissions.
2. System checks free places and the admin's own rights.
3. System sends the invitation.
4. Admin later changes permissions or partners.
5. System applies the change within 60 seconds.

**Alternative flows**
- 4a. Remove a user who owns work → choose a new owner first.
- 4b. Pass the admin role to another user.

**Exception flows**
- E1. No free place → choices are shown.
- E2. A sub admin gives more than they have → refused.

**Business rules applied:** RULE-002, RULE-012, RULE-013, RULE-014, RULE-015, RULE-016, RULE-017, RULE-018, RULE-020, RULE-038, RULE-089, RULE-090

### UC-004 — Switch workspace

| Field | Value |
|---|---|
| Primary actor | User in several workspaces |
| Preconditions | The user belongs to two or more |
| Trigger | The user opens the switch in the header |
| Postconditions (success) | The other workspace is open |
| Postconditions (failure) | The current one stays open |
| Related | FR-008; US-007; EC-009, EC-023 |
| Priority | Must |

**Main success flow**
1. User chooses a workspace or PMO.
2. System checks membership.
3. System opens it with the permissions of that place.

**Alternative flows**
- 1a. Two tabs → each keeps its own workspace.

**Exception flows**
- E1. The user was removed in the meantime → it disappears from the list.

**Business rules applied:** RULE-011, RULE-027

### UC-005 — Set up a workspace

| Field | Value |
|---|---|
| Primary actor | Workspace Admin |
| Preconditions | The workspace exists |
| Trigger | The admin opens Settings |
| Postconditions (success) | Settings are saved |
| Postconditions (failure) | Old settings stay |
| Related | FR-016, FR-017, FR-018, FR-019; US-013, US-014; EC-025, EC-026, EC-042 |
| Priority | Must |

**Main success flow**
1. Admin sets name, logo, language, time zone, working days, holidays, currency and health limits.
2. System saves and uses them for dates, colours and reports.

**Alternative flows**
- 1a. Restore a record from the trash within 30 days.

**Exception flows**
- E1. Currency after a budget has amounts → refused.

**Business rules applied:** RULE-022, RULE-034, RULE-040, RULE-041, RULE-071

### UC-006 — Create a workspace as a PMO

| Field | Value |
|---|---|
| Primary actor | PMO Admin |
| Preconditions | The PMO plan is paid or in trial, and has a free workspace place |
| Trigger | The PMO presses Create workspace |
| Postconditions (success) | The workspace is linked and its admin is invited |
| Postconditions (failure) | Nothing is created |
| Related | FR-020; US-015; EC-022 |
| Priority | Must |

**Main success flow**
1. PMO enters name, category, admin details and user limit.
2. System checks places and the sum of limits.
3. System creates the workspace with an ID and the template of its category.
4. System links it and invites the Workspace Admin.

**Exception flows**
- E1. No free place → buy an extra workspace.
- E2. Limits are more than the plan → shows what is left.

**Business rules applied:** RULE-023, RULE-031

### UC-007 — Invite an existing workspace

| Field | Value |
|---|---|
| Primary actor | PMO Admin, Workspace Admin |
| Preconditions | The workspace has no PMO |
| Trigger | The PMO enters a workspace ID |
| Postconditions (success) | The workspace is linked and its own plan is cancelled |
| Postconditions (failure) | No link, nothing shared |
| Related | FR-021, FR-022, FR-112; US-016, US-017; EC-016, EC-017, EC-018, EC-019 |
| Priority | Must |

**Main success flow**
1. PMO enters the ID, the limit and what to track.
2. System answers the same for every ID, and sends the invitation if the workspace exists.
3. Workspace Admin reads all details and the warnings.
4. Workspace Admin accepts.
5. System cancels the own plan without money back, and starts the link.

**Alternative flows**
- 4a. The admin refuses → the PMO is told.

**Exception flows**
- E1. More users than offered → cannot accept.
- E2. The PMO has no place any more → both are told.
- E3. Already linked to a PMO → cannot accept.
- E4. 14 days passed → expired.

**Business rules applied:** RULE-024, RULE-025, RULE-026, RULE-031, RULE-084, RULE-085, RULE-086

### UC-008 — Set limits, tracking and PMO team

| Field | Value |
|---|---|
| Primary actor | PMO Admin |
| Preconditions | At least one linked workspace |
| Trigger | The PMO opens a workspace's settings |
| Postconditions (success) | The new values work |
| Postconditions (failure) | Old values stay |
| Related | FR-023, FR-024, FR-026; US-018, US-019, US-021; EC-015 |
| Priority | Must |

**Main success flow**
1. PMO changes the user limit, the tracked items or the team.
2. System checks the rules.
3. System saves and tells the Workspace Admin.

**Alternative flows**
- 2a. New item in an invited workspace → waits for the admin's approval.

**Exception flows**
- E1. Limit below used places → refused.

**Business rules applied:** RULE-002, RULE-028, RULE-030, RULE-031, RULE-089

### UC-009 — Remove a workspace from a PMO

| Field | Value |
|---|---|
| Primary actor | PMO Admin, Workspace Admin |
| Preconditions | The workspace is linked |
| Trigger | The PMO presses Remove |
| Postconditions (success) | The link has ended and the data can be exported for 30 days |
| Postconditions (failure) | The link stays |
| Related | FR-025, FR-027; US-020; EC-021, EC-024, EC-062 |
| Priority | Must |

**Main success flow**
1. PMO types the workspace name and confirms.
2. System ends the PMO's access, frees the place and locks the workspace.
3. System tells the Workspace Admin the last date.
4. Workspace Admin exports the data.
5. System deletes the data after 30 days.

**Alternative flows**
- 4a. The admin buys an own plan → the workspace opens again.

**Exception flows**
- E1. The export is not finished on the last day → it is finished, then deleted.

**Business rules applied:** RULE-027, RULE-032, RULE-033, RULE-034

### UC-010 — Follow linked workspaces

| Field | Value |
|---|---|
| Primary actor | PMO Admin, PMO team member |
| Preconditions | At least one linked workspace |
| Trigger | The user opens the PMO page |
| Postconditions (success) | The PMO knows what needs attention |
| Postconditions (failure) | – |
| Related | FR-028, FR-029, FR-030, FR-031; US-022, US-023 |
| Priority | Must |

**Main success flow**
1. System shows all workspaces, red first.
2. User filters, opens the timeline or a workspace's tracked details.
3. User exports a report or plans it weekly.

**Alternative flows**
- 1a. No workspaces yet → first steps are shown.

**Exception flows**
- E1. A workspace was removed meanwhile → "No longer linked".

**Business rules applied:** RULE-027, RULE-028, RULE-029, RULE-109

### UC-011 — Manage products

| Field | Value |
|---|---|
| Primary actor | Member with Products: Manage |
| Preconditions | – |
| Trigger | The user opens Products |
| Postconditions (success) | The product list is right |
| Postconditions (failure) | Nothing changes |
| Related | FR-032, FR-033; US-024 |
| Priority | Must |

**Main success flow**
1. User adds name, code, description, owner, launch date.
2. System checks the code.
3. User opens the product and sees its partners and documents.

**Alternative flows**
- 1a. Archive a product.

**Exception flows**
- E1. Code exists → refused.
- E2. Delete a used product → archive is offered.

**Business rules applied:** RULE-014, RULE-035, RULE-037, RULE-040

### UC-012 — Manage partners and their products

| Field | Value |
|---|---|
| Primary actor | Member with Partners: Manage |
| Preconditions | At least one product in the list |
| Trigger | The user opens Partners |
| Postconditions (success) | The partner product has phases, owners and records |
| Postconditions (failure) | Nothing changes |
| Related | FR-034, FR-035, FR-036, FR-037, FR-038, FR-039, FR-040; US-025, US-026, US-027; EC-037 |
| Priority | Must |

**Main success flow**
1. User adds a partner with name, logo and category.
2. User chooses a product from the dropdown.
3. System copies the phases of the template.
4. User adds owners, contacts, services and test users.

**Alternative flows**
- 4a. Add a new service here → it is also in the service list.

**Exception flows**
- E1. Product already added → not offered.
- E2. No owner → refused.

**Business rules applied:** RULE-014, RULE-029, RULE-036, RULE-038, RULE-039, RULE-040, RULE-053, RULE-076

### UC-013 — Manage services

| Field | Value |
|---|---|
| Primary actor | Member with Services: Manage |
| Preconditions | – |
| Trigger | The user opens Services |
| Postconditions (success) | The service is saved |
| Postconditions (failure) | Nothing changes |
| Related | FR-041; US-028 |
| Priority | Must |

**Main success flow**
1. User adds name, provider, description, contacts, documents, credentials and test users.
2. System saves and shows who uses it.

**Exception flows**
- E1. Delete a used service → archive is offered.

**Business rules applied:** RULE-040, RULE-048

### UC-014 — Manage documents and versions

| Field | Value |
|---|---|
| Primary actor | Member with Manage on the section |
| Preconditions | – |
| Trigger | The user opens a documents page |
| Postconditions (success) | The file is stored with its version, and seen in the right places |
| Postconditions (failure) | No half file is stored |
| Related | FR-042, FR-043, FR-044, FR-045, FR-046, FR-047, FR-048; US-029, US-030, US-031, US-032; EC-027, EC-028, EC-029, EC-030, EC-031 |
| Priority | Must |

**Main success flow**
1. User drops files into a folder and chooses the type.
2. System checks size, type, storage and viruses.
3. System stores version 1.
4. System shows a partner file also in the product's documents page.
5. User uploads a new version or restores an old one.

**Alternative flows**
- 1a. Same file name → new version or keep both.

**Exception flows**
- E1. Too large, not allowed or virus → refused.
- E2. Storage is full → uploads stop.
- E3. Two versions at once → both are kept.

**Business rules applied:** RULE-042, RULE-043, RULE-044, RULE-045, RULE-046, RULE-047

### UC-015 — Keep and show credentials

| Field | Value |
|---|---|
| Primary actor | Member with the permission |
| Preconditions | The record exists |
| Trigger | The user opens Credentials |
| Postconditions (success) | The value was seen by the right person, and logged |
| Postconditions (failure) | The value stays hidden |
| Related | FR-049, FR-050, FR-051, FR-052; US-033, US-034; EC-033, EC-034 |
| Priority | Must |

**Main success flow**
1. User opens an environment.
2. System shows addresses, and dots for secrets.
3. User with "Show passwords" presses the eye icon.
4. System shows the value for 30 seconds and logs it.

**Alternative flows**
- 3a. Copy without showing → also logged.

**Exception flows**
- E1. No permission → no eye icon.
- E2. 20 secrets in 10 minutes → the admin is notified.

**Business rules applied:** RULE-048, RULE-049, RULE-050, RULE-051, RULE-052

### UC-016 — Run and close phases

| Field | Value |
|---|---|
| Primary actor | Owner of a partner product, approver |
| Preconditions | The partner product has phases |
| Trigger | The owner opens Phases |
| Postconditions (success) | The phase is Completed, and progress and health are right |
| Postconditions (failure) | The phase stays open |
| Related | FR-053, FR-054, FR-055, FR-056, FR-068, FR-069; US-035, US-036, US-037, US-045, US-046; EC-035, EC-036 |
| Priority | Must |

**Main success flow**
1. Owner sets dates, state, comments and sub-phases.
2. System calculates progress, days late and health, with a hint.
3. Owner asks to close.
4. System checks sub-phases, tasks and documents.
5. Approver approves, if the template asks for it.
6. System completes the phase.

**Alternative flows**
- 5a. Refuse with a reason → In progress.
- 6a. Open again with a reason.

**Exception flows**
- E1. Something is missing → it is named.
- E2. Approve one's own request → refused.

**Business rules applied:** RULE-053, RULE-054, RULE-055, RULE-056, RULE-057, RULE-058, RULE-059, RULE-060, RULE-062, RULE-063

### UC-017 — Plan roadmap, timeline and baseline

| Field | Value |
|---|---|
| Primary actor | Member with Manage |
| Preconditions | – |
| Trigger | The user opens the roadmap |
| Postconditions (success) | The plan is saved |
| Postconditions (failure) | Old dates stay |
| Related | FR-057, FR-058, FR-059, FR-060, FR-061; US-038, US-039, US-040; EC-038, EC-040 |
| Priority | Must |

**Main success flow**
1. User adds roadmap items and milestones.
2. User links dependencies.
3. User saves a baseline.
4. User moves a date.
5. System shows what breaks, and asks before moving other dates.

**Alternative flows**
- 3a. New baseline → reason needed.

**Exception flows**
- E1. Circle → refused.

**Business rules applied:** RULE-056, RULE-061, RULE-062, RULE-069, RULE-071, RULE-109

### UC-018 — Manage work on the board

| Field | Value |
|---|---|
| Primary actor | Member |
| Preconditions | The workspace is active |
| Trigger | The user opens Project Delivery or Delivery |
| Postconditions (success) | The task is right in both places |
| Postconditions (failure) | Nothing is lost |
| Related | FR-015, FR-062, FR-063, FR-064, FR-065, FR-066, FR-067; US-012, US-041, US-042, US-043, US-044; EC-039, EC-041, EC-060 |
| Priority | Must |

**Main success flow**
1. User adds epics, features and tasks.
2. User assigns a task and links it to a partner product.
3. Assigned user moves the card.
4. System updates progress in both places.

**Alternative flows**
- 2a. User with View only → can update own tasks.

**Exception flows**
- E1. Open sub-tasks → Done is refused.
- E2. Two people change it → the second chooses.
- E3. No internet → the text is kept.

**Business rules applied:** RULE-014, RULE-019, RULE-064, RULE-065, RULE-066, RULE-067, RULE-068, RULE-070, RULE-077

### UC-019 — Control risks, issues, workload and budget

| Field | Value |
|---|---|
| Primary actor | Member with Manage, manager |
| Preconditions | – |
| Trigger | The user opens the section |
| Postconditions (success) | Values are saved and levels calculated |
| Postconditions (failure) | Nothing changes |
| Related | FR-070, FR-071, FR-072, FR-073; US-047, US-048, US-049; EC-043 |
| Priority | Must |

**Main success flow**
1. User adds a risk with probability, impact and owner.
2. System calculates the level.
3. User turns it into an issue if it happens.
4. Manager checks workload and budget.

**Exception flows**
- E1. No owner → refused.
- E2. No planned amount → "No plan".

**Business rules applied:** RULE-072, RULE-073, RULE-074, RULE-075

### UC-020 — Hold a meeting and follow actions

| Field | Value |
|---|---|
| Primary actor | Member with Partners: Manage |
| Preconditions | A partner product |
| Trigger | The user adds a meeting |
| Postconditions (success) | Minutes are published and actions are followed |
| Postconditions (failure) | Minutes stay a draft |
| Related | FR-074, FR-075, FR-076; US-050, US-051; EC-044 |
| Priority | Must |

**Main success flow**
1. User writes topic, date, attendees and agenda.
2. User adds discussion, decisions, open points and actions.
3. User publishes.
4. System shows each action in the owner's tasks.
5. User chooses who gets the PDF by email, and confirms.

**Alternative flows**
- 2a. AI makes a draft from notes → the user checks it.
- 3a. Change later → new version.

**Exception flows**
- E1. Action without owner or date → refused.

**Business rules applied:** RULE-076, RULE-077, RULE-078, RULE-109

### UC-021 — Search, report, import and export

| Field | Value |
|---|---|
| Primary actor | Member |
| Preconditions | – |
| Trigger | The user opens Reports, Search or Import |
| Postconditions (success) | The user has the file or the records |
| Postconditions (failure) | Nothing is imported |
| Related | FR-077, FR-078, FR-079, FR-080, FR-081; US-052, US-053, US-054; EC-056, EC-057, EC-058 |
| Priority | Must |

**Main success flow**
1. User chooses a report and filters.
2. System shows only what the user may see.
3. User exports to Excel or PDF.
4. System logs the export.

**Alternative flows**
- 1a. Import: upload the template, check the preview, confirm.

**Exception flows**
- E1. Wrong rows → listed and left out.
- E2. Wrong file → refused.
- E3. Very large → made in the background.

**Business rules applied:** RULE-014, RULE-051, RULE-108, RULE-109

### UC-022 — Use AI

| Field | Value |
|---|---|
| Primary actor | Workspace Admin, user, PMO Admin |
| Preconditions | The plan includes it |
| Trigger | The user asks or presses an AI button |
| Postconditions (success) | The user approved a useful draft or got an answer with sources |
| Postconditions (failure) | Nothing is saved |
| Related | FR-082, FR-083, FR-084, FR-085, FR-086, FR-087, FR-088, FR-089; US-055, US-056, US-057, US-058; EC-045, EC-046, EC-047 |
| Priority | Must |

**Main success flow**
1. Admin adds a key, tests it, accepts the notice and sets a limit.
2. User asks a question or for a draft.
3. System sends only what the user can see, without secrets.
4. System shows the answer with sources, marked as AI.
5. User edits and approves.

**Alternative flows**
- 3a. PMO → only tracked data, with the PMO's key.

**Exception flows**
- E1. No key → explained.
- E2. Limit reached → stops until next month.
- E3. Provider fails → "AI is not available now".

**Business rules applied:** RULE-051, RULE-079, RULE-080, RULE-081, RULE-082

### UC-023 — Set notifications, automations and custom fields

| Field | Value |
|---|---|
| Primary actor | User, Workspace Admin |
| Preconditions | – |
| Trigger | The user opens the settings |
| Postconditions (success) | Settings work |
| Postconditions (failure) | Old settings stay |
| Related | FR-090, FR-091, FR-092, FR-093; US-059, US-060, US-061; EC-054, EC-055 |
| Priority | Must |

**Main success flow**
1. User chooses notifications.
2. Admin adds an automation with a trigger and actions.
3. Admin adds custom fields.
4. System runs them and lists the last runs.

**Exception flows**
- E1. Mandatory messages → cannot be switched off.
- E2. Limits of 50 automations or 20 fields → refused.

**Business rules applied:** RULE-103, RULE-104, RULE-105, RULE-106

### UC-024 — Connect other tools

| Field | Value |
|---|---|
| Primary actor | User, Workspace Admin, customer's developer |
| Preconditions | The integration is published and in the plan |
| Trigger | The user opens Connections |
| Postconditions (success) | The account is connected |
| Postconditions (failure) | Nothing is shared |
| Related | FR-095, FR-096, FR-097, FR-098, FR-099, FR-100, FR-101, FR-102; US-062, US-063, US-064; EC-041 |
| Priority | Must |

**Main success flow**
1. User chooses a tool and signs in there.
2. User accepts what is shared.
3. System shows the connected account.
4. User uses it, or disconnects.

**Alternative flows**
- 1a. Jira → preview, match users and columns, import once.
- 1b. API key with limited rights and an end date.

**Exception flows**
- E1. Webhook address fails → tried again, in the log.

**Business rules applied:** RULE-020, RULE-051, RULE-107, RULE-108

### UC-025 — Buy, change and pay a plan

| Field | Value |
|---|---|
| Primary actor | Workspace Admin, PMO Admin, user with Billing |
| Preconditions | No PMO pays for the workspace |
| Trigger | The user opens Billing |
| Postconditions (success) | The plan is paid and works |
| Postconditions (failure) | The old plan stays |
| Related | FR-103, FR-104, FR-106, FR-107, FR-108, FR-109, FR-110; US-066, US-067, US-068, US-069, US-070; EC-020, EC-048, EC-049, EC-050, EC-051 |
| Priority | Must |

**Main success flow**
1. User chooses a plan and the period.
2. System shows price, VAT and total.
3. User pays by Moyasar or asks for an invoice.
4. System confirms the payment and starts the plan.
5. System sends a tax invoice by ZATCA.

**Alternative flows**
- 1a. Extra users or workspaces → paid at once to the end of the plan.
- 3a. Bank transfer → starts when the Platform Admin marks it paid.
- 1b. Smaller plan → from the next period, if it fits.

**Exception flows**
- E1. Payment refused → nothing starts.
- E2. Answer is late → "Payment is being checked".
- E3. ZATCA is down → sent again later.

**Business rules applied:** RULE-013, RULE-084, RULE-086, RULE-091, RULE-092, RULE-093, RULE-094, RULE-099, RULE-100, RULE-101, RULE-102

### UC-026 — Trial, lock and open again

| Field | Value |
|---|---|
| Primary actor | First user, Workspace Admin, PMO Admin |
| Preconditions | A trial or plan exists |
| Trigger | The plan or trial comes to its end |
| Postconditions (success) | The customer pays and works on |
| Postconditions (failure) | The data is deleted after 30 days |
| Related | FR-105, FR-111; US-071, US-072; EC-052, EC-053, EC-061, EC-063 |
| Priority | Must |

**Main success flow**
1. System starts the trial at the first login.
2. System warns 7, 3 and 1 days before the end.
3. Plan or trial ends without payment.
4. System closes all features at once, login still works.
5. Admin opens the plan page and pays within 30 days.
6. System opens everything again.

**Alternative flows**
- 4a. PMO → all its workspaces are locked, and their admins can export or buy an own plan.

**Exception flows**
- E1. Card fails → told 24 hours before the end.
- E2. Nobody pays → deleted after 30 days.

**Business rules applied:** RULE-087, RULE-088, RULE-096, RULE-098

### UC-027 — Run the platform

| Field | Value |
|---|---|
| Primary actor | Platform Admin, platform sub admin |
| Preconditions | Signed in to the platform area |
| Trigger | The admin opens a section |
| Postconditions (success) | The change works and is logged |
| Postconditions (failure) | Nothing changes |
| Related | FR-094, FR-113, FR-114, FR-115, FR-116, FR-117, FR-118, FR-119; US-065, US-073, US-074, US-075, US-076, US-077 |
| Priority | Must |

**Main success flow**
1. Admin sees customers, income and problems.
2. Admin creates or edits a customer, template, plan, setting or integration.
3. System checks the admin's rights.
4. System saves and logs it.

**Alternative flows**
- 2a. View a customer's workspace, with a reason, view only.
- 2b. Change a trial or a wrong customer type.

**Exception flows**
- E1. Sub admin without the right → refused.
- E2. Integration was not tested → cannot be published.

**Business rules applied:** RULE-002, RULE-004, RULE-016, RULE-021, RULE-022, RULE-051, RULE-053, RULE-054, RULE-084, RULE-093, RULE-095, RULE-097, RULE-107, RULE-111

### UC-028 — Send interest

| Field | Value |
|---|---|
| Primary actor | Visitor, Platform Admin |
| Preconditions | – |
| Trigger | The visitor opens the landing page |
| Postconditions (success) | The company is invited |
| Postconditions (failure) | No request is saved |
| Related | FR-120, FR-121; US-078; EC-059 |
| Priority | Must |

**Main success flow**
1. Visitor fills in the form and agrees to the privacy notice.
2. System checks for robots and saves the request.
3. Platform Admin follows it up.
4. Platform Admin presses Invite.

**Alternative flows**
- 4a. Reject.

**Exception flows**
- E1. No agreement → not sent.

**Business rules applied:** RULE-115

### UC-029 — Get help

| Field | Value |
|---|---|
| Primary actor | User, Platform Admin |
| Preconditions | Signed in |
| Trigger | The user opens Support |
| Postconditions (success) | The question is answered |
| Postconditions (failure) | The request stays open |
| Related | FR-122, FR-123, FR-124; US-079, US-080 |
| Priority | Must |

**Main success flow**
1. User searches the articles or asks the help chatbot.
2. User sends a request with text and files.
3. Platform Admin answers.
4. User gets the answer in the app and by email.

**Alternative flows**
- 1a. No AI key → search only.

**Business rules applied:** RULE-083, RULE-084, RULE-103

### UC-030 — Check the log and personal data

| Field | Value |
|---|---|
| Primary actor | Workspace Admin, Platform Admin, person whose data is stored |
| Preconditions | – |
| Trigger | A question or a personal data request |
| Postconditions (success) | The request is answered in time, with proof |
| Postconditions (failure) | – |
| Related | FR-128, FR-129, FR-130, FR-131; US-082, US-083 |
| Priority | Must |

**Main success flow**
1. Admin filters the audit log.
2. Admin exports it, if the plan includes it.
3. Person asks to see, correct or delete data.
4. Responsible admin answers within 30 days.
5. System records it.

**Alternative flows**
- 3a. Breach → the 72-hour countdown starts.

**Exception flows**
- E1. Change a log entry → refused.

**Business rules applied:** RULE-087, RULE-110, RULE-112, RULE-113, RULE-114

### UC-031 — Use Arabic or English

| Field | Value |
|---|---|
| Primary actor | User |
| Preconditions | – |
| Trigger | The user chooses a language |
| Postconditions (success) | Everything is in this language |
| Postconditions (failure) | – |
| Related | FR-125, FR-126, FR-127; US-081; EC-031 |
| Priority | Must |

**Main success flow**
1. User chooses the language.
2. System changes direction, screens, emails and exports.

**Alternative flows**
- 1a. Hijri dates next to Gregorian.

**Business rules applied:** RULE-071, RULE-109
