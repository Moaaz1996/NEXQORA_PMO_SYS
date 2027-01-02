# Product Requirements Document (PRD) — NEXQORA

| Version | Date | Author | Approved by | Status |
|---|---|---|---|---|
| 0.1 | 2027-01-02 | business-analyst | | First draft |
| 1.0 | 2027-01-02 | business-analyst | | In review. Includes the owner's answers of 2027-01-02 |

## 1. Overview
NEXQORA helps an organisation to track its products, partners, work and team in one Arabic and English workspace. It helps a PMO to follow all its linked workspaces in one page, without long meetings. Background: [Idea Brief](../01-idea/idea-brief.md). Rules and edge cases: [BRD](BRD.md).

## 2. Goals & non-goals
**Goals:** the five objectives in BRD section 2.

**Non-goals for v1:** accounting or ERP, public sign-up, partner login, custom MCP servers, paying for customers' AI, logging in with saved credentials, native mobile apps, Paddle, timesheets, goals, capacity planning for future months.

## 3. Users & roles

| Role | Description | Key permissions |
|---|---|---|
| Platform Admin | Owner of NEXQORA. Own login address | Everything on the platform. Can view a customer workspace, never change it (RULE-111) |
| Platform sub admin | Helper | Only the given platform sections and customers |
| PMO Admin | First user of a PMO customer | Creates, invites and links workspaces, sets limits, chooses tracking, PMO team, PMO billing. View only inside the tracked data |
| PMO team member | Invited by the PMO Admin | View the PMO page, or Manage workspaces and limits, by permission |
| Workspace Admin | Runs one workspace | Manage on everything in the workspace |
| Workspace sub admin | User with Users: Manage | Helps with users, within RULE-017 |
| Member | Employee | Own permissions per section and partner |
| Visitor | Not logged in | Landing page and interest form |

**Workspace sections for permissions (None / View / Manage):** Users, Products, Services, Our Brand, Our Credentials, Partners, Project Delivery, Operations & Reporting. Extra: Show passwords, Approve phases, Billing. The Dashboard, My tasks, Notifications, Connections and Support are for every user and show only what the user can see.

**Platform sections (None / View / Manage):** Customers and workspaces, Users, Templates, Apps & integrations, Payment & plans, Audit log, Support, Settings.

## 4. Features
Priority: Must = needed for the release. Should = planned for v1, and the first to cut if time runs out (Research §2).

| Feature | Description | Priority | Related BR |
|---|---|---|---|
| F-01 | Accounts, sign-in and invitations | Must | BR-002, BR-003 |
| F-02 | Users and permissions in a workspace | Must | BR-001, BR-004 |
| F-03 | Workspace settings and states | Must | BR-001, BR-025 |
| F-04 | PMO: workspaces, links and limits | Must | BR-005 |
| F-05 | PMO page and reports | Must | BR-006 |
| F-06 | Products | Must | BR-007 |
| F-07 | Partners and partner products | Must | BR-007, BR-008 |
| F-08 | Services | Must | BR-007 |
| F-09 | Documents and Our Brand | Must | BR-009 |
| F-10 | Credentials | Must | BR-010 |
| F-11 | Phases and templates | Must | BR-011 |
| F-12 | Roadmap, milestones, Gantt, dependencies, baseline | Must | BR-012, BR-013 |
| F-13 | Backlog, tasks and Kanban | Must | BR-012 |
| F-14 | Progress and health | Must | BR-013 |
| F-15 | Risks, issues, workload, budget | Must | BR-014 |
| F-16 | Meetings and actions | Must | BR-015 |
| F-17 | Dashboards, search, reports, import, export | Must | BR-016 |
| F-18 | AI | Must | BR-017 |
| F-19 | Notifications, automations, custom fields | Must | BR-018 |
| F-20 | Integrations, API and webhooks | Must / Should | BR-019 |
| F-21 | Plans, trial, payment, invoices | Must | BR-020, BR-021 |
| F-22 | Platform administration | Must | BR-022 |
| F-23 | Landing page and interest form | Must | BR-023 |
| F-24 | Help and support | Must | BR-024 |
| F-25 | Arabic and English | Must | BR-025 |
| F-26 | Audit log and privacy | Must | BR-026, BR-027 |

**Which plan has what:** see [Market research §7.3](../02-research/market-research.md). In short: workload, budget, custom fields, automations, AI alerts and weekly AI reports, integrations and the audit log view start at Business. API and webhooks are Enterprise only. Everything else is in all plans.

## 5. Functional requirements
"The system shall" is meant before each requirement.

### F-01 Accounts, sign-in and invitations

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-001 | Send an invitation by email with the inviter, the workspace or PMO name and a one-time link, and show its state (waiting, accepted, expired, cancelled) | Must | BR-002, RULE-002, 005 | Link works once, 7 days, for that email only |
| FR-002 | Let an invited person join with Microsoft, Google, or email, password and authenticator app | Must | BR-003, RULE-006, 009 | All three ways work. 10 recovery codes are given with the authenticator |
| FR-003 | Refuse anyone without an invitation or active account | Must | BR-002, RULE-001 | Message with a link to the interest form |
| FR-004 | Show the choice **PMO** or **Product based** at the first login of a new customer, then ask for the basic details (organisation name, category, language) | Must | BR-002, RULE-003, 004 | PMO opens the PMO page. Product based creates the workspace with an ID |
| FR-005 | Offer a separate login address for platform accounts, always with an authenticator code | Must | BR-003, RULE-007 | Customer account refused there, and the other way round |
| FR-006 | Block repeated wrong attempts and inform the account owner | Must | BR-003, RULE-008 | 6th attempt blocked for 30 minutes |
| FR-007 | Let users reset a password, replace their authenticator, see their open sessions and log out from all | Must | BR-003, RULE-010 | Reset link works once, 60 minutes |
| FR-008 | Let a user switch between their workspaces and PMOs from the header | Must | BR-001, RULE-011 | No new login. Each tab keeps its workspace |

### F-02 Users and permissions

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-009 | Let the admin invite, edit, deactivate and remove users with name, email, mobile number, job role and permissions | Must | BR-004, RULE-002, 018 | Used and free places are shown |
| FR-010 | Let the admin set None, View or Manage per section, the three extra permissions, and all partners or a list of partners | Must | BR-004, RULE-012, 013, 014 | Change works within 60 seconds |
| FR-011 | Check permission on the server for every read, change, search, export, notification and AI question | Must | BR-001, RULE-014, 020 | Changing the address or ID by hand gives "not found" |
| FR-012 | Support sub admins with their limits | Must | BR-004, RULE-017 | Cannot give more than they have |
| FR-013 | Let the Workspace Admin pass the role to another user, and let the PMO or Platform Admin replace a missing admin | Must | BR-004, RULE-015, 016 | Always exactly one admin. Logged |
| FR-014 | Show what a user owns before removal, and allow it to be given to others | Must | BR-004, RULE-038 | Nothing disappears. See EC-012 |
| FR-015 | Let assigned users update their own tasks and actions | Must | BR-012, RULE-019 | Other tasks stay closed to them |

### F-03 Workspace settings and states

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-016 | Show the workspace ID with a copy button, to the Workspace Admin | Must | BR-005, RULE-022 | ID never changes |
| FR-017 | Let the admin set name, logo, category, language, time zone, working days, holidays, currency and health limits | Must | BR-025, RULE-063, 071 | Saudi starting values |
| FR-018 | Apply the workspace states Active, Locked and Archived everywhere | Must | BR-001, RULE-034, 087 | Each state shows a clear banner with the next step |
| FR-019 | Show the trash, with restore for 30 days | Must | BR-007, RULE-041 | Restores the record with its content |

### F-04 PMO: workspaces, links and limits

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-020 | Let a PMO create a workspace and invite its Workspace Admin | Must | BR-005, RULE-023, 031 | Linked at once. No employees can be added by the PMO |
| FR-021 | Let a PMO invite an existing workspace by its ID | Must | BR-005, RULE-024, 025, 026 | Same answer for right and wrong IDs |
| FR-022 | Show the Workspace Admin the invitation with all details, to accept or refuse | Must | BR-005, RULE-024 | Nothing is shared before accepting |
| FR-023 | Let a PMO set, raise and lower the user limit of each workspace, and show used and free places | Must | BR-005, RULE-031 | Below used places → refused with the number |
| FR-024 | Let a PMO choose what to track per workspace, and ask for approval where needed | Must | BR-006, RULE-028, 030 | The workspace always sees the current list |
| FR-025 | Let the PMO remove a workspace, lock it, and let its admin export or buy a plan for 30 days | Must | BR-005, RULE-032, 033 | PMO access ends at once. The workspace has no way to leave by itself |
| FR-026 | Let the PMO Admin manage the PMO team | Must | BR-005, RULE-002, 089 | Team members take places in the plan |
| FR-027 | Let a PMO archive and reactivate a workspace it created | Must | BR-005, RULE-034 | Place is freed and taken again |

### F-05 PMO page and reports

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-028 | Show all linked workspaces in one page with health, progress, late items, open high risks and last update | Must | BR-006, RULE-027, 028 | Untracked data shows "Not tracked" |
| FR-029 | Let the PMO sort, filter and save views, and open a workspace's tracked details | Must | BR-006, RULE-029 | View only. No hidden data in page or file |
| FR-030 | Show one timeline of phases and milestones for all linked workspaces | Must | BR-006, RULE-028 | Filter by year, quarter, month, week |
| FR-031 | Make PMO reports to Excel and PDF, and send them by email on a weekly or monthly plan to PMO team members | Must | BR-006, BR-016, RULE-109 | In the chosen language |

### F-06 Products

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-032 | Keep the product list: name, code, description, platform owner, launch target date and documents. Add, edit, archive, delete | Must | BR-007, RULE-035, 040 | Used products can only be archived |
| FR-033 | Show on a product which partners have it, with their progress and health | Must | BR-007, RULE-014, 037 | Hidden partners are not shown or counted |

### F-07 Partners and partner products

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-034 | Keep partners with name, logo, category and documents. Add, edit, archive, delete | Must | BR-007, RULE-039 | Own categories can be added |
| FR-035 | Show a partners dashboard: all partners with number of products, progress, health, late items and open actions | Must | BR-007, RULE-014 | Only visible partners |
| FR-036 | Add a product to a partner from a dropdown of the product list | Must | BR-008, RULE-036, 053 | Phases are copied from the template |
| FR-037 | Keep for each partner product: internal owners (name, reports to) and several partner contacts (name, role, email, mobile number) | Must | BR-008, RULE-038 | At least one owner |
| FR-038 | Link services from the service list to a partner product, or add a new one there | Must | BR-008, RULE-040 | New service also appears in the list |
| FR-039 | Keep test users for each partner product and service: user ID and other details | Must | BR-008, RULE-029 | Never visible to a PMO |
| FR-040 | Show an overview of each partner product: phase, progress, health, next milestone, open actions, last documents | Must | BR-008, RULE-059, 063 | – |

### F-08 Services

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-041 | Keep services with name, provider, description, several contacts, documents, credentials and test users | Must | BR-007, RULE-040, 048 | Shows which partner products use it |

### F-09 Documents and Our Brand

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-042 | On every documents page: add folders, upload by button or drag and drop, several files at once, move, rename, download, preview PDF and images | Must | BR-009, RULE-045 | Progress and errors per file |
| FR-043 | Keep versions with number, user, date and note. View, download and restore any version | Must | BR-009, RULE-044 | Restore creates a new version |
| FR-044 | Show the product's documents page with a General section and one section per partner, as the same file | Must | BR-009, RULE-042, 043 | Change in one place is seen in the other at once |
| FR-045 | Sort partner product files as Evidence & approvals, Compliance, or Business & technical | Must | BR-009 | Each file has one type |
| FR-046 | Offer Our Brand with the sections Portal, Brand and Compliance documents | Must | BR-009, RULE-044 | Same functions as other documents pages |
| FR-047 | Support expiry dates and reminders | Must | BR-009, RULE-047 | 30, 7 and 1 days before |
| FR-048 | Show used storage, warn at 80% and stop uploads at 100% | Must | BR-020, RULE-046 | Other functions continue |

### F-10 Credentials

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-049 | Keep Our Credentials per environment: system URL, base URL, IP address | Must | BR-010, RULE-048 | No password field here |
| FR-050 | Keep credentials of services and partner products per environment: system URL, base URL, IP address, username, password, client or app ID, client secret or app key | Must | BR-010, RULE-048, 052 | – |
| FR-051 | Hide secrets, and show or copy one only with permission | Must | BR-010, RULE-049, 051 | Hides again after 30 seconds |
| FR-052 | Log every show and copy, and warn about unusual numbers | Must | BR-010, RULE-050 | The Workspace Admin sees the list. See EC-033 |

### F-11 Phases and templates

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-053 | Let the Workspace Admin edit the workspace's own template copy: phases, sub-phases, order, required documents, approval | Must | BR-011, RULE-053, 054 | Existing partner products do not change |
| FR-054 | Keep for each phase and sub-phase: name, objectives, owner, start, end, state, comments and history. Add, edit, reorder | Must | BR-011, RULE-055, 056 | – |
| FR-055 | Check the closing rules and name what is missing | Must | BR-011, RULE-057 | – |
| FR-056 | Ask for approval, approve or refuse with a reason | Must | BR-011, RULE-058 | Both sides are notified |

### F-12 Roadmap, milestones, Gantt, dependencies, baseline

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-057 | Keep roadmap items (workstreams) with title, description, start, target end and state, and milestones with a date and owner | Must | BR-012 | For Project Delivery and for each partner product |
| FR-058 | Show a Gantt with filters for week, month, quarter, year and all time. Change dates by dragging or by typing | Must | BR-012, RULE-056 | Runs from right to left in Arabic |
| FR-059 | Show one timeline of the whole workspace, with dependencies | Must | BR-012, RULE-014, 069 | Circles refused |
| FR-060 | Save baselines and compare them with today's dates | Must | BR-013, RULE-061, 062 | Days late per item |
| FR-061 | Export the roadmap and Gantt to PDF and Excel | Must | BR-016, RULE-109 | – |

### F-13 Backlog, tasks and Kanban

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-062 | Keep epics, features, tasks and sub-tasks with state | Must | BR-012, RULE-064 | – |
| FR-063 | Keep for each task: ID, title, description, tags, start, due date, assignee, priority, estimate, epic or feature, partner product, phase, sub-tasks, files and comments with @mention | Must | BR-012, RULE-018, 070 | Only the title is required |
| FR-064 | Show a task of a partner product in both places as one task | Must | BR-012, RULE-065 | – |
| FR-065 | Show a Kanban board: move by drag or keyboard, filter, choose card fields, add, rename, reorder and delete columns | Must | BR-012, RULE-066, 067, 068 | – |
| FR-066 | Show "My tasks": own tasks and meeting actions, late first | Must | BR-012, BR-015, RULE-070, 077 | – |
| FR-067 | Tell the second person when two people change the same record | Must | BR-012 | See EC-039 |

### F-14 Progress and health

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-068 | Calculate progress of sub-phases, phases, partner products and Project Delivery | Must | BR-013, RULE-059, 060 | New value within 5 seconds after a change |
| FR-069 | Calculate days late and health, and show a hint on every colour with its meaning and the reason | Must | BR-013, RULE-062, 063 | Hint works with mouse, keyboard and touch. Text and icon, not only colour |

### F-15 Risks, issues, workload, budget

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-070 | Keep risks with title, description, probability, impact, score, owner, plan, due date, state and link to a partner product or Project Delivery | Must | BR-014, RULE-072, 073 | 5 × 5 map |
| FR-071 | Keep issues with severity, owner, due date, state and solution. Turn a risk into an issue | Must | BR-014, RULE-073 | Link stays |
| FR-072 | Show workload per person and week, and mark overloaded people | Must | BR-014, RULE-074 | Opens the tasks behind it |
| FR-073 | Keep a simple budget with planned and actual lines | Must | BR-014, RULE-075 | Totals per partner product and workspace |

### F-16 Meetings and actions

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-074 | Keep meetings and minutes for each partner product, with all parts of RULE-076 | Must | BR-015, RULE-076, 078 | Draft, then published |
| FR-075 | Keep action items, and show them in the meeting, the partner product and "My tasks" | Must | BR-015, RULE-077 | One item, same state everywhere |
| FR-076 | Export minutes to PDF, and email them to chosen attendees after a person confirms | Must | BR-015, RULE-109 | Nothing is sent automatically |

### F-17 Dashboards, search, reports, import, export

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-077 | Show a workspace dashboard: what needs attention first (late, red, no owner), then number of partners, products and services, progress, and my tasks | Must | BR-016, RULE-014 | Every number opens its list |
| FR-078 | Search the workspace by name, code and file name | Must | BR-016, RULE-014, 051 | Arabic and English. Never finds secrets |
| FR-079 | Offer reports in Operations & Reporting: status per partner and product, late items, risks and issues, actions, workload, budget | Must | BR-016, RULE-109 | Filters, and a date on each report |
| FR-080 | Export every list and report to Excel, and reports to PDF | Must | BR-016, RULE-109 | In the language of the screen |
| FR-081 | Import products, partners, contacts, services and tasks from an Excel template | Must | BR-016, RULE-108 | Preview, then confirm |

### F-18 AI

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-082 | Help the admin to add an AI key step by step: choose provider, paste, test, accept the data notice, set a limit | Must | BR-017, RULE-079, 082 | The key is never shown again after saving |
| FR-083 | Offer a workspace chatbot that answers from the data the user can see, with links to sources | Must | BR-017, RULE-080, 081 | Without a source it says so |
| FR-084 | Draft minutes, decisions and actions from rough notes | Must | BR-017, RULE-081 | The user edits and approves |
| FR-085 | Summarise a partner product, a partner, or the workspace | Must | BR-017, RULE-080 | Shows date and sources |
| FR-086 | Draft reports and emails | Must | BR-017, RULE-081 | Never sends by itself |
| FR-087 | Alert about risks and delays: late phases, actions without an owner, documents that expire | Must | BR-017, RULE-080 | Business plan and above |
| FR-088 | Draft the weekly report for a workspace, and for a PMO from tracked data | Must | BR-017, RULE-080, 081 | A person approves before sending |
| FR-089 | Show AI use in the month against the limit, and switch AI off for the workspace or for a user | Must | BR-017, RULE-082 | – |

### F-19 Notifications, automations, custom fields

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-090 | Notify in the app and by email about assignments, mentions, approvals, due dates, links, billing and security | Must | BR-018, RULE-104 | Opens the right page |
| FR-091 | Let users choose their notifications | Must | BR-018, RULE-103 | Mandatory ones are shown as locked |
| FR-092 | Let the admin make simple automations from a list. Triggers: late, state changed, due in N days, created. Actions: notify, assign, change state | Must | BR-018, RULE-105 | Can be switched off. Shows the last runs |
| FR-093 | Let the admin add custom fields to products, partners, partner products, tasks, risks and issues | Must | BR-018, RULE-106 | In filters and exports |

### F-20 Integrations, API and webhooks

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-094 | Let the Platform Admin add, test, publish, switch off and watch integrations, and choose which plans and workspaces can use them | Must | BR-019, BR-022, RULE-107 | Technical secrets are never shown again |
| FR-095 | Let users connect and disconnect their own account in Connections | Must | BR-019, RULE-107 | Shows the account and what is shared |
| FR-096 | Microsoft 365: make and update calendar events for meetings, add Teams links, send approved emails from Outlook, post notifications to Teams | Must | BR-019 | – |
| FR-097 | Google Workspace: calendar events with Meet links, send approved emails from Gmail | Should | BR-019 | – |
| FR-098 | Slack: send chosen notifications to a channel | Should | BR-019 | No secrets, and only what the channel's owner chose |
| FR-099 | GitHub: link pull requests and commits to a task by its ID | Should | BR-019 | Shows the state on the task |
| FR-100 | Jira: one-time import of epics, tasks and states, with a preview and matching of users and columns | Should | BR-019, RULE-108 | A second import does not make duplicates |
| FR-101 | Offer an API with keys that have limited rights and an end date | Should | BR-019, RULE-051 | Enterprise only. Request limits |
| FR-102 | Offer signed webhooks for changes, with repeat on failure and a delivery log | Should | BR-019 | Enterprise only |

### F-21 Plans, trial, payment, invoices

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-103 | Show the plans of the customer's type with monthly and yearly prices, and let them buy | Must | BR-020, RULE-084, 093, 099 | PMO sees PMO plans only |
| FR-104 | Apply the limits and features of the plan everywhere | Must | BR-020, RULE-086, 089, 090 | A locked feature shows which plan has it |
| FR-105 | Run the trial with the length, features and limits set by the Platform Admin: start, countdown, end | Must | BR-020, RULE-096, 098 | 7 days from the first login, then locked |
| FR-106 | Take card payment, mada and Apple Pay by Moyasar before the plan starts, and renew automatically | Must | BR-020, RULE-093, 102 | Starts on the day of payment. Receipt and invoice by email |
| FR-107 | Offer bank transfer: make an invoice, and let the Platform Admin mark it paid | Must | BR-020, RULE-101 | Plan starts after marking |
| FR-108 | Buy and reduce add-ons, and change or cancel a plan | Must | BR-020, RULE-091, 092, 093 | Price for all the days left is shown before confirming. Add-ons end with the plan |
| FR-109 | Show a billing page: plan, used places, workspaces and storage, next payment, invoices, and when a bigger plan is cheaper | Must | BR-020, RULE-094 | Needs the Billing permission |
| FR-110 | Make tax invoices and credit notes and send them to ZATCA | Must | BR-021, RULE-099, 100 | Arabic and English PDF |
| FR-111 | Lock a workspace, or a PMO with its workspaces, when the plan or trial ends unpaid, and open it again after payment | Must | BR-020, RULE-087, 088 | Login works, all features are closed, and the admin can open only the plan page. Data kept for 30 days |
| FR-112 | Cancel the own plan of a workspace on the day it joins a PMO | Must | BR-020, RULE-085, 086 | No second bill, no money back |

### F-22 Platform administration

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-113 | Show a platform dashboard: customers, workspaces, users, active subscriptions, monthly income, trials that end soon, failed payments | Must | BR-022 | – |
| FR-114 | Create customers and workspaces with name, category, admin name, role, email, mobile number and documents. Edit, activate, deactivate, archive | Must | BR-022, RULE-002, 034 | – |
| FR-115 | Manage platform sub admins with permissions and a list of customers | Must | BR-022, RULE-021 | – |
| FR-116 | Manage workspace categories and phase templates per category | Must | BR-011, BR-022, RULE-053, 054 | – |
| FR-117 | Manage plans, prices, limits, features, add-ons, discount, trial, payment types and all numbers marked "setting" | Must | BR-022, RULE-095, 097 | No code change needed |
| FR-118 | Let the Platform Admin open a customer's workspace, view only | Must | BR-001, BR-022, RULE-111 | Nothing can be changed. Secrets hidden. Recorded in the platform log. The customer is not informed |
| FR-119 | Switch the customer type, change a trial for one customer, and replace a Workspace Admin, with a reason | Must | BR-022, RULE-004, 016, 097 | Logged |

### F-23 to F-26

| ID | Requirement | Priority | Related BR / RULE | Acceptance (summary) |
|---|---|---|---|---|
| FR-120 | Show a public landing page with features, prices and privacy notice | Must | BR-023, BR-025 | No invented customers or numbers |
| FR-121 | Offer the interest form, protected from robots, and a list for the Platform Admin to follow up and invite | Must | BR-023, RULE-115 | One click from request to invitation |
| FR-122 | Offer help articles and a support form with category, text and files, and show the state of own requests | Must | BR-024 | Reply by email and in the app |
| FR-123 | Let the Platform Admin answer support requests and edit articles and contact details | Must | BR-024, BR-022 | Priority customers are marked |
| FR-124 | Offer a help chatbot from the articles | Must | BR-024, RULE-083 | Passes hard questions to support |
| FR-125 | Show every screen, email, notification, PDF and Excel in Arabic or English, chosen by the user | Must | BR-025 | No text missing in either language |
| FR-126 | Show mixed Arabic and English text, numbers, and names correctly, and names typed in both languages where the user wants | Must | BR-025 | See EC-031 |
| FR-127 | Show Hijri dates next to Gregorian dates, if the user switches it on | Should | BR-025 | Dates are saved as Gregorian |
| FR-128 | Record the audit log, and let admins filter and export it by plan | Must | BR-026, RULE-110 | Starter records but does not show |
| FR-129 | Handle personal data requests: see, correct, delete | Must | BR-027, RULE-113 | Answer date is followed |
| FR-130 | Delete all data of a closed customer on time, and keep what the law requires | Must | BR-027, RULE-087, 112, 113 | A deletion record is kept. Backups with the data are overwritten within 35 days |
| FR-131 | Keep a record of breaches and their reporting time for the Platform Admin | Must | BR-027, RULE-114 | 72-hour countdown |

## 6. Non-functional requirements
All numbers are **proposed targets**. Phase 04 checks that they fit the cost, and phase 08 measures them.

| ID | Category | Requirement (measurable) |
|---|---|---|
| NFR-001 | Performance | 95% of page data requests answer in under 500 ms with 200 users working at the same time. Large reports and exports run in the background |
| NFR-002 | Page speed | On a middle-range phone with 4G: main content visible in 2.5 s or less, reaction to a click in 200 ms or less, for 75% of visits |
| NFR-003 | Data size | One workspace works within NFR-001 with 200 partner products, 20,000 tasks and 50,000 files. A PMO page works with 100 workspaces |
| NFR-004 | Scalability | Grows from 10 to 500 workspaces by adding resources, without redesign. Running cost per workspace is reported monthly |
| NFR-005 | Availability | 99.5% each month, without planned maintenance. Maintenance is announced 48 hours before |
| NFR-006 | Security | Meets OWASP ASVS level 2. No open critical or high finding at release. External penetration test before launch |
| NFR-007 | Separation | Automatic tests prove for every data type that a user of workspace A gets nothing from workspace B. A second check exists in the database |
| NFR-008 | Encryption | All traffic (TLS 1.2 or newer), all stored data and backups are encrypted. Secrets and AI keys have a second encryption with their own key |
| NFR-009 | Privacy and location | Data, files, backups and logs are stored in Saudi Arabia. Logs never contain passwords, secrets, file contents or AI questions |
| NFR-010 | Backup and recovery | At most 1 hour of data lost, and working again within 4 hours. A restore is tested every 3 months |
| NFR-011 | Accessibility | WCAG 2.2 AA in Arabic and English. Everything works with the keyboard. Colour is never the only sign |
| NFR-012 | Languages | 100% of texts in both languages, full right-to-left layout. New languages can be added without code changes in the screens |
| NFR-013 | Devices | Last two versions of Chrome, Edge, Safari and Firefox. Works from 320 px wide, without sideways scrolling of the page |
| NFR-014 | Reliability of messages | 99% of notifications leave within 2 minutes. Emails, webhooks and invoices are tried again after failure, and never sent twice |
| NFR-015 | Monitoring | The team gets an alert within 5 minutes of an outage, failed payments connection, or error rate over 2% |
| NFR-016 | Audit | 100% of changes, logins, exports and secret views are in the log |
| NFR-017 | Replaceable parts | Payment, email, AI and storage providers can be replaced without changing the business rules |
| NFR-018 | Motion | Motion is smooth (60 frames a second on a middle-range laptop), lasts 0.5 s or less, never blocks work, and stops when the user's device asks for reduced motion |

## 7. User experience
- **Areas:** public page; platform area (own login address); PMO area; workspace area.
- **Workspace menu:** Dashboard, My tasks, Products, Partners, Services, Project Delivery, Our Brand, Our Credentials, Operations & Reporting, Users, Connections, Support.
- **Partner product tabs:** Overview, Phases, Delivery, Meetings, Documents, Contacts, Services, Credentials, Test users, Risks & issues, Budget.
- **On every page:** breadcrumbs, workspace switch, search, notifications, language switch, and clear states for loading, empty, error, no permission and locked.
- **Look (owner, 2027-01-02):** modern, attractive glass style (see-through, blurred surfaces with depth) with lively, smooth motion. Phase 04 shows 2 or 3 glass directions to choose from, in Arabic and English. The owner's earlier screens are examples only.
- **Limits that keep the glass style usable:** text on glass keeps the contrast of NFR-011. Long tables, forms and Gantt charts use a more solid surface. The style must not break NFR-002 on a middle-range phone. Devices that ask for less transparency or motion get a calmer version.
- **Health colours:** each has an icon, a word and a hint, for example "Amber: watch it. Milestone UAT is 3 days late".

## 8. Data & reporting
**Main records:** Customer, PMO, Workspace, PMO link, User, Membership, Permission, Invitation, Product, Partner, Partner product, Contact, Service, Credential, Test user, Document, Document version, Template, Phase, Sub-phase, Baseline, Roadmap item, Milestone, Dependency, Epic, Feature, Task, Meeting, Action item, Risk, Issue, Budget line, Custom field, Automation, Notification, AI setting, Integration, Connection, Plan, Subscription, Add-on, Invoice, Payment, Support request, Interest request, Audit entry.

```mermaid
flowchart TD
  PMO[PMO] -- "link, view only" --> WS[Workspace]
  WS --> USR[Users and permissions]
  WS --> PRD[Product list]
  WS --> PTN[Partners]
  WS --> SRV[Services]
  WS --> PD[Project Delivery]
  WS --> OB[Our Brand]
  WS --> OC[Our Credentials]
  PTN --> PP[Partner product]
  PRD -- "chosen from list" --> PP
  PP --> PH[Phases and sub-phases]
  PP --> DL[Delivery]
  PP --> MT[Meetings and actions]
  PP --> DOC[Documents]
  PP --> CR[Credentials and test users]
  PP --> CT[Owners and contacts]
  SRV -- "linked" --> PP
  DOC -- "same file, partner section" --> PRD
  DL -- "same task" --> PD
```

**Measures for the KPIs (BRD section 2):** first product created, tenth task created, weekly active users, subscription started, renewed and ended. They are counted without reading customer content.

## 9. Integrations

| System | Purpose | Direction | Notes |
|---|---|---|---|
| Microsoft, Google sign-in | Login | In | All plans |
| Microsoft 365 | Calendar, Teams, Outlook | Both | Business and above. First priority |
| Google Workspace | Calendar, Gmail | Both | Business and above. Should |
| Slack | Notifications | Out | Business and above. Should, early to cut |
| GitHub | Links on tasks | In | Business and above. Should, first to cut |
| Jira | One-time import | In | Business and above. Should |
| Moyasar | Payment | Both | Ask in writing before phase 04 |
| ZATCA | E-invoices | Out | Legal duty |
| Email service | Emails | Out | Chosen in phase 04 |
| AI providers | Claude and ChatGPT models first, with the customer's key | Out | Data may leave the Kingdom. Notice needed |

## 10. Release plan
One release, when everything is finished. Each stage goes to a private test site for the owner. Dates are not decided.

| Stage | Scope |
|---|---|
| 1. Core | F-01, F-02, F-03, F-04, F-06 to F-11, F-14, F-16, F-25, F-26; the basic parts of F-05, F-17, F-19 and F-22 |
| 2. Planning and AI | F-12, F-13, F-15, F-18; the rest of F-05, F-17 and F-19; Microsoft 365 |
| 3. Selling | F-21, F-23, F-24; the rest of F-22 |
| 4. Integrations | The rest of F-20 |
| Launch | Security review, full testing in both languages, release |

**If time runs out**, cut in this order: GitHub, Slack, Hijri dates, sample data, webhooks and API, Google Workspace, Jira.

## 11. Success metrics
BRD section 2.

## 12. Risks & mitigations
See [impact analysis](impact-analysis.md), section 2.

## 13. Open questions
BRD section 12.
