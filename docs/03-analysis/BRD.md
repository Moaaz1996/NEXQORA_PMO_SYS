# Business Requirements Document (BRD) — NEXQORA

| Version | Date | Author | Approved by | Status |
|---|---|---|---|---|
| 0.1 | 2027-01-02 | business-analyst | | First draft |
| 1.0 | 2027-01-02 | business-analyst | | In review. Includes the owner's answers of 2027-01-02 |

**How to read this document.** Each rule and edge case has a status:
- **Decided**: the owner decided or agreed it in the approved [Idea Brief](../01-idea/idea-brief.md) (v2.0, CR-001) or [Market research](../02-research/market-research.md).
- **Proposed**: our suggestion to fill a gap. It becomes final when the owner merges the phase 03 pull request.
- **Decided 2027-01-02**: the owner's answers to the questions in section 12.

Names and numbers in examples are invented.

## 1. Purpose & background
NEXQORA is a web platform, in Arabic and English, sold to companies. It serves two kinds of customer:
- **An organisation** that tracks its own products, partners, work and team in one **workspace**.
- **A PMO** (project management office) that follows the progress of many linked workspaces in one page, without long meetings.

This document says what the business needs and the exact rules the system must follow. The [PRD](PRD.md) turns them into functions. It does not choose technology. That is phase 04.

## 2. Business objectives
Source: Idea Brief section 7.

| ID | Objective | KPI | Target |
|---|---|---|---|
| OBJ-01 | Release the full system | Share of v1 scope that passed acceptance testing | 100% at launch |
| OBJ-02 | Win first paying customers | Paying customers (a PMO, or a workspace that pays for itself) | 5 within 6 months after launch |
| OBJ-03 | Customers start using it | New workspaces with at least 1 product and 10 tasks within 30 days of creation. Sample data does not count | 70% at 6 months after launch |
| OBJ-04 | Regular use | Invited users active each week | 60% at 6 months after launch |
| OBJ-05 | Keep customers | Paying customers still subscribed | 90% at 6 months after launch |

## 3. Stakeholders
R = does the work, A = accountable, C = consulted, I = informed.

| Stakeholder | Role | Interest / responsibility | RACI |
|---|---|---|---|
| Product owner | Platform Admin and seller | Approves scope, prices and releases | A |
| Platform sub admins | Help to run the platform | Support, billing, integrations, by permission | R |
| PMO Admin and PMO team | Customer | Create and follow workspaces, pay for them | C |
| Workspace Admin | Customer | Runs one workspace and its users | C |
| Workspace sub admins and members | Users | Daily work by permission | C |
| Partners of a customer | Subject of records, no login | Their contact data is stored | I |
| Customer IT and security | Approver | Sign-in, data location, AI, saved passwords | C |
| Legal and tax adviser (not chosen yet) | Adviser | PDPL, VAT, e-invoicing, terms and refunds | C |
| Payment, email, AI and integration providers | Suppliers | Outside services | I |

## 4. Scope
**In scope:** everything in the Idea Brief section 8. The full system is built in stages on a private test site and released once.

**Out of scope for v1:** full accounting or ERP, public sign-up, partner login, custom MCP servers, NEXQORA paying for AI usage, using saved credentials to log in to other systems, native mobile apps, Paddle (later), timesheets, goals and capacity planning for future months.

## 5. Business requirements

| ID | Requirement | Rationale | Priority | Source |
|---|---|---|---|---|
| BR-001 | The platform must keep each customer's data separate, so nobody sees a workspace they do not belong to, except what a linked PMO is allowed to track | Trust, law | Must | Brief §4 |
| BR-002 | Access must be by invitation only. The first user of a customer chooses PMO or Product based at first login | Owner decision | Must | Brief §4 |
| BR-003 | Users must sign in safely, and the Platform Admin must have a separate, stricter login | Security | Must | Brief §4, §9 |
| BR-004 | A Workspace Admin must control what each user can see and do | Privacy inside the company | Must | Brief §4 |
| BR-005 | A PMO must be able to create, invite and link workspaces and set a user limit for each | Main customer need | Must | Brief §4 |
| BR-006 | A PMO must see the progress of its linked workspaces in one page, view only | Fewer meetings | Must | Brief §4 |
| BR-007 | A workspace must keep one product list, and partner records with their products | Main difference from general tools | Must | Brief §4, Research §2 |
| BR-008 | Each partner product must have its own owners, contacts, services, phases, delivery, credentials, test users, documents and meetings | Owner's structure | Must | Brief §4 |
| BR-009 | Documents must be kept with versions, and partner files must appear in the product's documents page as the same file | No different copies | Must | Brief §4 |
| BR-010 | Saved passwords and keys must be protected, hidden and logged | High security duty | Must | Brief §9 |
| BR-011 | Phases must follow templates by category, which each workspace can adapt | Standard way of working | Must | Brief §4 |
| BR-012 | Teams must plan and track work with roadmap, milestones, Gantt, Kanban, epics, features, tasks and dependencies | Daily work | Must | Brief §4 |
| BR-013 | Progress, lateness and health must be calculated by the system, against a baseline | Honest status without manual reports | Must | Brief §4 |
| BR-014 | Teams must control risks, issues, workload and a simple budget | PMO and management need | Must | Brief §4 |
| BR-015 | Meetings must produce minutes, decisions and followed-up actions | Nothing is forgotten | Must | Brief §4 |
| BR-016 | Users must get reports, and import and export data | Reporting, and moving from spreadsheets | Must | Brief §4 |
| BR-017 | AI must help inside the platform and its reports, with the customer's own key, and never act alone | Value without cost for NEXQORA | Must | Brief §4, §6 |
| BR-018 | Users must be notified of what needs them, and simple automations must do routine follow-up | Fewer late items | Must | Brief §4 |
| BR-019 | The platform must connect to the tools customers already use | Less double entry | Must (Microsoft 365), Should (others) | Brief §4, Research §2 |
| BR-020 | The platform must sell plans and add-ons, run a trial, and take payment by Moyasar or bank transfer | Revenue | Must | Brief §6 |
| BR-021 | Invoices must follow Saudi VAT and e-invoicing rules | Law | Must | Brief §9 |
| BR-022 | The Platform Admin must run the platform: customers, plans, templates, integrations, support, settings | Operation | Must | Brief §4 |
| BR-023 | Interested companies must be able to send their details from a public page | Sales | Must | Brief §4 |
| BR-024 | Customers must get help articles and support | Adoption | Must | Brief §8 |
| BR-025 | Every screen, email and report must work in Arabic (right to left) and English | Market | Must | Brief §8 |
| BR-026 | Important actions must be recorded in an audit log that nobody can change | Control | Must | Brief §4 |
| BR-027 | Personal data must be handled as Saudi law (PDPL) requires, and customer data must be stored in Saudi Arabia | Law, owner decision | Must | Brief §9 |

## 6. Business rules

"Workspace" below means a workspace of any customer. "Setting" means the Platform Admin can change the number later without a code change.

### 6.1 Accounts, sign-in and invitations

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-001 | A person without an invitation must not be able to get an account or log in | Login | A stranger signs in with Microsoft → "No account" message | None | Decided |
| RULE-002 | Invitation rights: the Platform Admin invites the first user of a customer. A PMO invites its own PMO team and Workspace Admins only. A Workspace Admin, or a sub admin with Users: Manage, invites the other users | Invitations | A PMO tries to add an employee to a workspace → not possible | None | Decided, except the PMO team (Proposed) |
| RULE-003 | At first login, the first user of a customer must choose **PMO** or **Product based** before any other page opens | First login | The user closes the browser → the question returns at the next login | A user invited to an existing workspace or PMO is not asked | Decided |
| RULE-004 | The choice in RULE-003 cannot be changed by the user. The Platform Admin can correct it only while the customer has no workspace data and no paid plan | First login | Wrong choice on day 1 → corrected on request | None | Proposed |
| RULE-005 | An invitation is valid for 7 days (setting), works once and only for the invited email address. Sending it again cancels the old link | Invitations | Invited as a@x.com, signs in as b@x.com → refused | None | Proposed |
| RULE-006 | Sign-in methods: Microsoft, Google, or email and password plus an authenticator app code | Login | Email and password without a code → no entry | None | Decided |
| RULE-007 | The Platform Admin and platform sub admins must use their own login address, and must enter an authenticator code at every login, whatever the sign-in method. A platform account cannot enter at the customer login, and a customer account cannot enter at the platform login | Platform login | A Workspace Admin opens the admin address → refused | None | Decided; last sentence Proposed |
| RULE-008 | After 5 wrong attempts within 15 minutes, login for that account is blocked for 30 minutes and the account's owner gets an email. The message on screen must not say whether the email exists | Login | 6th attempt with the right password → still blocked | None | Blocking decided for the admin login; numbers and use for all users Proposed |
| RULE-009 | A password must have at least 12 characters and must not be in a list of known leaked passwords | Passwords | "Password1234" → refused | Microsoft and Google users have no password here | Proposed |
| RULE-010 | A user is logged out after no activity: 15 minutes for platform accounts, 8 hours for customers. Every login ends after 7 days at the latest (12 hours for platform accounts) | Sessions | A laptop left open overnight → login needed | None | Proposed |
| RULE-011 | One person has one account (one email). It can belong to several workspaces and PMOs, with different permissions in each, and the person switches between them without a new login | Accounts | Noura is a member in A and sub admin in B | None | Decided |

### 6.2 Roles and permissions

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-012 | Permissions are set per user and per section: **None**, **View** or **Manage**. Manage includes View. A new user has None everywhere until the admin chooses | Workspace users | Sara: Partners = View, Products = Manage | The Workspace Admin has Manage on everything | Decided; "None at start" Proposed |
| RULE-013 | Three extra permissions are given separately: **Show passwords**, **Approve phases** and **Billing** | Workspace users | Sara can manage a partner but cannot show its password | The Workspace Admin has all three | Proposed |
| RULE-014 | For Partners, the admin chooses **all partners** or a **list of partners** for each user. A partner outside the list must not appear anywhere for this user: lists, search, dashboards, reports, exports, tasks, AI answers, notifications | Workspace users | Omar sees only partner A. Totals on his dashboard count only partner A | None | Hiding decided; list per user Proposed |
| RULE-015 | Each workspace has exactly one Workspace Admin. The role can be passed to another active user | Workspace | The CEO leaves and passes the role to the COO first | See RULE-016 | Proposed |
| RULE-016 | If the Workspace Admin is no longer available, the PMO can replace them in a workspace it created. In every other workspace only the Platform Admin can, after checking a written request | Workspace | – | None | Proposed |
| RULE-017 | A sub admin is a user with Users: Manage. They cannot give a permission they do not have themselves, and cannot change or remove the Workspace Admin | Workspace users | A sub admin without "Show passwords" cannot give it | None | Sub admins decided; limits Proposed |
| RULE-018 | There is one kind of user. Every user takes a place in the plan, also a user who can only view | Workspace users | A board member who only reads dashboards = 1 user | None | Decided 2027-01-02 |
| RULE-019 | A user with View on Project Delivery, or on the partner, can still update the status, comments and files of tasks and actions assigned to them | Tasks | A developer moves their own task to Done but cannot change other tasks | None | Proposed |
| RULE-020 | A permission change or removal takes effect at the user's next click, and within 60 seconds at most | All | A removed user with an open page cannot load anything more | None | Proposed |
| RULE-021 | Platform sub admins see only the platform sections and the customers the Platform Admin gave them | Platform users | A support sub admin cannot open Plans | None | Proposed |

### 6.3 Workspaces and PMO links

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-022 | Each workspace has a unique ID that never changes, is never used again, and cannot be guessed (at least 8 random letters and digits) | Workspaces | WS-7K3M9QTA | None | Unique ID decided; format Proposed |
| RULE-023 | A workspace created by a PMO is linked to it from the first moment. To create it the PMO gives the workspace name, category, admin name, email, mobile number and user limit | PMO | – | None | Decided |
| RULE-024 | A PMO invites an existing workspace by its ID. The link starts only when the Workspace Admin accepts. Before accepting, the admin must see: the PMO's name, what will be tracked, the user limit, the features after joining, whether the PMO uses AI, that their own plan is cancelled without money back, and that the workspace cannot leave by itself | PMO | – | None | Invite and accept decided; list of details Proposed |
| RULE-025 | A link invitation is valid for 14 days (setting). The PMO gets the same message whether the ID exists or not, and can send at most 20 invitations a day (setting) | PMO | Wrong ID → "If this workspace exists, its admin received your invitation" | None | Proposed |
| RULE-026 | A workspace can be linked to only one PMO at a time | PMO | A second PMO sends an invitation → it cannot be accepted while the first link exists | None | Decided 2027-01-02 |
| RULE-027 | A PMO can only view. It must not add, change or delete anything inside a workspace. It can only change the workspace's user limit, what it tracks, and the link itself | PMO | The PMO sees a late task and contacts the admin | RULE-016 | Decided |
| RULE-028 | The PMO chooses what to track, per workspace, from this list: progress and phases; roadmap and milestones; late tasks; risks and issues; budget; workload; open meeting actions | PMO | The PMO tracks progress and risks only | None | Decided 2027-01-02 |
| RULE-029 | The PMO must never see: documents, contacts, meeting minutes, saved passwords, keys and other credentials, test users, AI chats, or personal details of users other than name and role | PMO | The PMO sees "Action late: owner Sara" but not the minutes | None | Decided 2027-01-02; test users, AI chats and personal details Proposed |
| RULE-030 | In a workspace that joined by invitation, adding something new to track needs the Workspace Admin's approval. In a workspace the PMO created, it does not, but the admin is notified. Removing something never needs approval | PMO | – | None | Proposed |
| RULE-031 | A workspace's user limit must be at least 1, must not be below the users and waiting invitations it already has, and the sum of all limits must not be more than the users in the PMO's plan (included + extra) | PMO | Plan 30 users: limits 12 + 10 + 8 = 30. A 4th limit → buy extra users first | None | Lower limit decided; sum Proposed |
| RULE-032 | A workspace cannot leave its PMO by itself, whether it was created or invited. Only the PMO can remove a workspace | PMO | The admin has no "Leave" button, and sees who to contact | RULE-088 | Decided 2027-01-02 |
| RULE-033 | When the PMO removes a workspace, the PMO loses access at once and the workspace is locked, as in RULE-087. For 30 days its Workspace Admin can only export the data or buy an own plan. Buying a plan opens the workspace again with all its data. After 30 days the data is deleted | PMO | Removed on 1 March → export or plan possible until 31 March | None | Removal and export decided 2027-01-02; lock and own plan Proposed, to match RULE-087 |
| RULE-034 | Workspace states: Active, Locked, Archived. Only Active allows work. Locked: see RULE-033 and RULE-087. An archived workspace can only be viewed, sends no notifications and frees its place in the PMO's plan. Making it active again needs a free place | Workspaces | – | None | Proposed |

### 6.4 Products, partners and services

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-035 | A product needs a name and a code. The code must be unique in the workspace, without looking at capital letters | Products | "PAY-01" exists → "pay-01" refused | Another workspace can use the same code | Fields decided; uniqueness Proposed |
| RULE-036 | A partner's product must be chosen from the workspace's product list. The same product can be added to a partner only once, and to many partners | Partners | Product "Wallet" under partner A and partner B = two separate partner products | None | Decided; "only once" Proposed |
| RULE-037 | Phases and delivery exist only for a product under a partner. Work without a partner is tracked in the workspace's Project Delivery section | Products | – | None | Decided |
| RULE-038 | Each partner product has at least one internal owner, who must be an active user of the workspace | Partner products | The owner leaves → see EC-012 | None | Owner decided; "at least one" Proposed |
| RULE-039 | A partner needs a unique name and a category. Logo and documents are optional. Starting categories are Platform, Financial entity and Bank, and the workspace can add its own | Partners | – | None | Fields decided; rest Proposed |
| RULE-040 | A product used by a partner, or a service used by a partner product, cannot be deleted. It can be archived: it stays where it is used, and cannot be chosen again | Products, services | – | None | Proposed |
| RULE-041 | Deleted items stay in a trash for 30 days (setting) and can be restored with everything they contain. After that they are deleted for good | All records | – | Passwords in the trash cannot be shown | Proposed |

### 6.5 Documents

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-042 | A product's documents page has a **General** section and one section for each partner that has this product. A file added under a partner's product appears in that partner's section at once. It is one file shown in two places, with one version history | Product documents | A new version uploaded in either place is seen in both | Files in Partner Details are not product files, so they do not appear | Decided |
| RULE-043 | A user who cannot see a partner must not see its section, its name or a count of hidden files. Changing a file from the product page needs the same permission as changing it under the partner | Product documents | – | None | Decided; second part Proposed |
| RULE-044 | Uploading a file to replace another keeps the old one as an earlier version. All versions are kept, with number, user, date and note. Restoring an old version creates a new one | Documents | v3 restored while v5 is latest → becomes v6 | None | Versions decided; details Proposed |
| RULE-045 | One file can be at most 100 MB (setting). Files that can run programs are refused. Every file is checked for viruses before anyone can open it | Documents | setup.exe → refused | None | Size decided 2027-01-02; rest Proposed |
| RULE-046 | Storage included = 2 GB for each user in the plan (setting). At 80% the admin is warned. At 100% new uploads stop and everything else works | Documents | Workspace Starter: 10 users = 20 GB. PMO Business: 75 users = 150 GB for all its workspaces | None | Size decided 2027-01-02; rest Proposed |
| RULE-047 | A document can have an expiry date. Its owner is reminded 30, 7 and 1 days before | Documents | A compliance certificate | None | Proposed |

### 6.6 Credentials

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-048 | Credentials are kept per environment: Staging, UAT, Production. **Our Credentials** holds only system URL, base URL and IP address. Usernames, passwords, client IDs and keys are kept only in services and partner products | Credentials | – | None | Decided |
| RULE-049 | Passwords, client secrets and keys are hidden by default. Only a user who has "Show passwords" and can see the record gets the eye icon. A shown value hides again after 30 seconds | Credentials | – | None | Decided; 30 seconds Proposed |
| RULE-050 | Each time a secret is shown or copied, the log must record who, which one, when and from which IP address. The value itself is never written in any log | Credentials | – | None | Decided |
| RULE-051 | Secrets must never appear in exports, reports, search, notifications, emails, API answers, AI, or to a PMO or a platform user | Credentials | Excel export of a service shows "Hidden" | None | AI and PMO decided; rest Proposed |
| RULE-052 | NEXQORA must never use a saved credential to log in to another system | Credentials | – | None | Decided |

### 6.7 Phases, progress and health

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-053 | When a product is added to a partner, its phases are copied from the workspace's template for its category. Editing the template later changes only partner products added after that | Phases | – | None | Decided |
| RULE-054 | The first template is: Commercial & Compliance, Business Analysis, Development, Testing (one-to-one on staging, one-to-one on UAT, end-to-end on UAT), Production | Phases | – | The workspace can rename, add, remove and reorder | Decided |
| RULE-055 | Phase and sub-phase states: Not started, In progress, Completed, Blocked, On hold, Skipped. Blocked, On hold and Skipped need a reason | Phases | – | None | States and reason for Skipped decided; others Proposed |
| RULE-056 | Phases can overlap. An end date must not be before the start date. A sub-phase must be inside the dates of its phase | Phases | Sub-phase ends later than its phase → the user can extend the phase or cancel | None | Overlap decided; rest Proposed |
| RULE-057 | A phase can be Completed only when all its sub-phases are Completed or Skipped, all its tasks are Done or Cancelled, its required documents are uploaded and, if the template asks for it, a user with "Approve phases" approved it | Phases | 1 required document missing → the screen names it | None | Documents and approval decided; rest Proposed |
| RULE-058 | The person who asks to close a phase cannot approve it. A refusal needs a reason and returns the phase to In progress | Phases | – | The Workspace Admin can approve their own request if nobody else has the permission; this is logged | Proposed |
| RULE-059 | **Progress is calculated, never typed.** A sub-phase with tasks = done tasks ÷ all tasks. A sub-phase without tasks = 100% when Completed, else 0%. A phase = average of its sub-phases and of the tasks directly under it. A partner product = average of its phases. Skipped parts and cancelled tasks are left out. Show whole numbers, rounded down | Progress | Phase with 4 parts: 100%, 50%, 100%, 0% → 62.5 → **62%** | A phase without any parts = 100% when Completed, else 0% | Decided 2027-01-02 |
| RULE-060 | Project Delivery progress = done tasks ÷ all tasks, without cancelled ones. It is shown separately from partner progress and never mixed into one number | Progress | 30 of 40 tasks → 75% | No tasks → "No data", not 0% | Decided 2027-01-02 |
| RULE-061 | A baseline is a saved copy of the planned dates. A user with Manage saves it. Saving a new one needs a reason, and the old ones are kept | Baseline | – | None | Baseline decided; rest Proposed |
| RULE-062 | Days late = the larger of: (a) today minus the end date, if the item is not finished; (b) current end date minus baseline end date. Never below 0. Calendar days | Lateness | Baseline 1 March, moved to 10 March → 9 days late, even before 10 March | Without a baseline only (a) is used | Decided 2027-01-02 |
| RULE-063 | Health of a partner product: **Red** if any open phase or milestone is more than 7 days late, or a critical risk or issue is open. **Amber** if any is 1–7 days late, or a high risk or issue is open. **Green** otherwise. The workspace can change the two day limits. Nobody can change the colour by hand. Every colour has a hint that explains its meaning and the reason in simple words | Health | Hint: "Red: needs action now. Phase Testing is 9 days late" | A manager can add a comment next to it (Proposed) | Decided 2027-01-02 |

### 6.8 Work: roadmap, tasks and board

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-064 | Work levels: epic → feature → task → sub-task. Only one level of sub-task. A task can also exist without an epic or feature | Backlog | – | None | Levels decided; rest Proposed |
| RULE-065 | A task linked to a partner product is one task shown in two places: the workspace's Project Delivery and the partner product's Delivery. RULE-014 applies in both | Tasks | – | None | Proposed (from the owner's first description) |
| RULE-066 | Every board column belongs to one group: To do, In progress, Done or Cancelled. Progress uses the group, not the column name. A board must always have at least one To do and one Done column | Kanban | Columns "Testing" and "Review" both belong to In progress | None | Free columns decided; groups Proposed |
| RULE-067 | A task with open sub-tasks cannot move to a Done column | Kanban | – | None | Proposed |
| RULE-068 | A column that contains tasks can be deleted only after choosing another column for them | Kanban | – | None | Proposed |
| RULE-069 | A dependency means "B starts after A ends". Circles are refused. If A moves, the system shows which dates break and offers to move them. It never moves dates without asking | Timeline | A → B → A refused | None | Dependencies decided; rest Proposed |
| RULE-070 | A task is late when its due date has passed in the workspace's time zone and it is not Done or Cancelled | Tasks | Due 5 March, late from 00:00 on 6 March | None | Proposed |
| RULE-071 | Starting values for a Saudi workspace: time zone Riyadh, week starts on Sunday, working days Sunday–Thursday, currency SAR. The Workspace Admin can change them and add holidays | Workspace settings | – | Currency cannot change once a budget has amounts | Proposed |

### 6.9 Control: risks, issues, workload, budget

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-072 | Risk score = probability (1–5) × impact (1–5). 1–4 Low, 5–9 Medium, 10–16 High, 17–25 Critical | Risks | 4 × 4 = 16 → High. 4 × 5 = 20 → Critical | None | Proposed |
| RULE-073 | Every open risk and issue needs an owner. An issue also needs a severity (Low, Medium, High, Critical). A risk that happens can be turned into an issue and stays linked | Risks, issues | – | None | Proposed |
| RULE-074 | Workload = estimated hours of a person's open tasks, divided equally over the working days between start and due date. Over the person's weekly hours (40 at start, can be changed) = overloaded | Workload | 20-hour task over 5 working days = 4 hours a day | Tasks without hours or dates are counted and listed separately | Proposed |
| RULE-075 | Budget = planned and actual amounts in lines, per partner product or for Project Delivery. Difference = actual − planned. Over 100% is shown in red. It is not accounting: no payments, VAT or supplier bills | Budget | Planned 10,000, actual 12,000 → 2,000 over (120%) | None | No accounting decided; rest Proposed |

### 6.10 Meetings

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-076 | A meeting belongs to a partner product. It needs a topic and a date. It can hold time, place or link, attendees (name, role), agenda, discussion points, decisions, open points, attachments and action items | Meetings | – | None | Decided; required fields Proposed |
| RULE-077 | An action item needs a text, an owner and a due date. States: Open, In progress, Done, Cancelled. An owner who is a user sees it in "My tasks" and is notified. An owner outside the workspace is only a name | Meetings | – | None | Fields decided; rest Proposed |
| RULE-078 | Minutes are a draft until someone publishes them. Changing published minutes creates a new version and keeps the old one | Meetings | – | None | Proposed |

### 6.11 AI

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-079 | AI is off until the Workspace Admin adds the workspace's own key, tests it, and confirms a notice that says which provider gets the data and that it may leave Saudi Arabia. Without a key all other functions work | AI | – | None | Decided; notice proposed in Research §9.4 |
| RULE-080 | AI can use only what the asking user can see, in the current workspace. A PMO's AI uses the PMO's own key and only the tracked data | AI | Omar cannot see partner B → AI answers that it has no information about it | None | First part decided; PMO part Proposed |
| RULE-081 | AI only drafts. Nothing is saved, sent or changed until a person approves it. AI text is marked as AI until then | AI | Minutes drafted from notes → Sara edits and approves | None | Decided |
| RULE-082 | The Workspace Admin can set a monthly limit of AI requests. At 80% the admin is warned. At 100% AI stops until the next month or a higher limit | AI | – | None | Proposed |
| RULE-083 | The help chatbot uses the same key. Without a key, help is a search in the articles | AI | – | None | Proposed (NEXQORA does not pay for AI) |

### 6.12 Plans, trial and payment

Prices, included users and workspaces are in [Market research §7.2](../02-research/market-research.md), and the feature split in §7.3. All of them are settings.

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-084 | A workspace without a PMO pays its own plan. A PMO pays for every linked workspace, created or invited. A linked workspace never receives a bill | Billing | – | None | Decided |
| RULE-085 | When a workspace with its own paid plan joins a PMO, it uses the PMO's plan from the day it joins. Its own plan and add-ons are cancelled the same day. No money is returned | Billing | Yearly plan paid until 31 December, joins on 10 June → own plan ends on 10 June | None | Decided 2027-01-02 |
| RULE-086 | A linked workspace has the features of the PMO's plan | Billing | Own Business plan, joins a PMO on Starter → Starter features. The admin sees this before accepting | None | Proposed, follows from RULE-085 |
| RULE-087 | **No grace period.** When a plan or trial ends and is not paid, the workspace is locked at that moment. Locked means: every user can still log in, but all features are closed, also on the server. The Workspace Admin can open only the plan page, to subscribe. Other users see a page that says the workspace waits for its admin to subscribe. The data is kept for 30 days (setting). Paying within 30 days opens everything again, and the new period starts on the payment day. After 30 days the data is deleted. Emails are sent 7, 3 and 1 days before the plan ends, when it is locked, and 7 and 1 days before deletion | Billing | Plan ends 31 March at 23:59, no payment → locked on 1 April, deleted after 30 April | Export while locked is possible only in RULE-033 and RULE-088 | Decided 2027-01-02 |
| RULE-088 | When a PMO's plan ends, the PMO and all its linked workspaces are locked in the same way. The PMO Admin can open only the plan page. Users of the workspaces can log in, but no feature works until the PMO subscribes. Each Workspace Admin is told at once, and can export the data or buy an own plan within the 30 days. Buying an own plan ends the link | Billing | – | If the PMO pays first, everything opens again | Decided 2027-01-02 |
| RULE-089 | Places are counted like this: every active user and every waiting invitation takes one place, whatever the permissions. The Workspace Admin is counted. A person in two workspaces takes one place in each. PMO team members take places in the PMO's plan. There are no free viewers | Plans | Starter: 10 users = the admin + 9 others | None | No free users decided 2027-01-02; counting details Proposed |
| RULE-090 | At the user limit, nobody can be invited until someone is removed, extra users are bought or the PMO raises the limit | Plans | 10 of 10 used → the invite button explains the choices | None | Decided; messages Proposed |
| RULE-091 | Extra users and extra workspaces can be bought at any time, are paid in full before use, and end on the same day as the plan. The customer pays at once for all the days left in the plan: to the end of the month on a monthly plan, to the end of the year on a yearly plan. They renew together with the plan. Reducing them starts at the next period | Add-ons | Monthly: 1 extra Starter user, 15 of 30 days left: 45 × 15/30 = SAR 22.50 + VAT. Yearly: 1 extra Starter user, 146 of 365 days left: 450 × 146/365 = SAR 180.00 + VAT, paid at once | None | Decided 2027-01-02; price by days left Proposed |
| RULE-092 | Moving to a bigger plan starts at once, and the customer pays the difference for the days left. Moving to a smaller plan starts at the next period, and only if users, workspaces and storage fit | Plans | Starter → Business, 20 of 30 days left: (1,299 − 449) × 20/30 = SAR 566.67 + VAT 85.00 = SAR 651.67 | None | Proposed |
| RULE-093 | Billing is monthly or yearly. Plans are paid before use, and start on the day of payment. Yearly price = 10 × monthly, also for add-ons. Plans renew automatically until cancelled. Cancelling stops the next renewal, and the paid time can be used. No money is returned | Plans | Paid on 5 March at 14:00 → works from 5 March at 14:00 | Money paid by mistake or twice is always returned (RULE-102) | Decided 2027-01-02 |
| RULE-094 | The billing page must show when the next bigger plan costs less than the current plan with its add-ons | Plans | Workspace Starter with 29 users: 449 + 19 × 45 = 1,304 > 1,299 → shows Business | None | Decided (Research §7.5) |
| RULE-095 | A new price applies to new customers at once, and to existing customers at their next renewal, with an email at least 30 days before | Plans | – | None | Proposed |
| RULE-096 | The trial is 7 days, starts at the first login of the first user, and is given once per company. The Platform Admin decides its length, which features are open and the limits. Starting values: 5 users, and 2 workspaces for a PMO; no credentials, external integrations, API or data export. Microsoft and Google sign-in work | Trial | Invited on Sunday, first login Wednesday → ends the next Wednesday at the same time | None | Decided 2027-01-02; "once" Proposed |
| RULE-097 | The Platform Admin can change the trial settings for all new trials, or for one customer with a reason | Trial | A large company gets 14 days | None | Settings decided 2027-01-02; for one customer Proposed |
| RULE-098 | A new customer can choose sample data. It is marked as sample, can be removed with one click, and is not counted in KPIs | Trial | – | None | Proposed (Research §13) |
| RULE-099 | Prices are shown without VAT, next to the text "VAT not included". VAT is 15% (setting), calculated on the invoice total and rounded to 2 decimals, half up | Invoices | 1,299.00 + 194.85 = SAR 1,493.85 | Customers outside Saudi Arabia: wait for the tax adviser | Decided; rounding Proposed |
| RULE-100 | Every payment gets a tax invoice that follows ZATCA e-invoicing. An issued invoice is never changed or deleted. Corrections are made with a credit note | Invoices | – | None | Decided (law) |
| RULE-101 | For bank transfer, the plan starts or renews only when the Platform Admin marks the invoice as paid, with the bank reference. The renewal invoice is sent 14 days before the plan ends (setting). If it is not marked as paid by the end, RULE-087 applies | Payment | – | None | Method decided; details Proposed |
| RULE-102 | The same payment must never be taken or counted twice. If it still happens, the second one is returned. Card details are never stored in NEXQORA | Payment | Double click on Pay → one payment | None | Proposed |

### 6.13 Notifications, integrations, data and platform

| ID | Rule | Applies to | Example | Exception | Status |
|---|---|---|---|---|---|
| RULE-103 | Users choose which notifications they get in the app and by email. Security, billing and PMO-link messages cannot be turned off | Notifications | – | None | Decided; list Proposed |
| RULE-104 | Reminders are sent 3 days before, 1 day before and on the due date, and 1 day after it if still open, at 08:00 in the user's time zone. At most one email per user for all reminders of the day | Notifications | – | None | Proposed |
| RULE-105 | An automation has one trigger and one or more actions (notify, assign, change status). An action made by an automation cannot start another automation. At most 50 active per workspace (setting) | Automations | "When a task is late, notify the owner" | None | Automations decided; limits Proposed |
| RULE-106 | A custom field has one type: text, number, date, list or yes/no. At most 20 for each record type (setting). Deleting one asks for confirmation and removes its values | Custom fields | – | None | Proposed |
| RULE-107 | The Platform Admin decides which integrations exist. Each user connects and disconnects only their own account. Nobody in a workspace sees the technical settings | Integrations | – | Workspace-wide ones (Slack, Jira, GitHub) are connected by the Workspace Admin | Proposed (from the owner's first description) |
| RULE-108 | Excel import shows a preview first. Wrong rows are listed with the reason and are not imported. Correct rows are imported only after the user confirms. At most 5,000 rows a file (setting) | Import | 100 rows, 4 wrong → "Import 96 rows?" | None | Import decided; rest Proposed |
| RULE-109 | An export contains only what the user can see, in the language of their screen, and is logged | Export | – | None | Proposed |
| RULE-110 | The audit log records who, what, when, where (IP address and device) and the result. Nobody can change or delete an entry. All plans record. Starter does not show it, Business shows 12 months, Enterprise shows everything | Audit | – | None | Decided (Research §7.3); "cannot change" Proposed |
| RULE-111 | The Platform Admin can open a customer's workspace to view only, and cannot change anything in it. The customer does not get a message. A sub admin needs the permission and the customer on their list. Secrets stay hidden. Each visit is recorded in the platform's own audit log with a reason, and ends after 60 minutes (setting). | Platform access | – | None | View only and not informing the customer decided 2027-01-02; internal log and time Proposed |
| RULE-112 | Customer data, files and backups must be stored in Saudi Arabia | All data | – | Text sent to the customer's own AI provider (RULE-079) and to tools the customer connects | Decided |
| RULE-113 | A person can ask to see, correct or delete their personal data, and gets an answer within 30 days. When a user is deleted, their name in old records becomes "Former user" if they ask for it | Privacy | – | Invoices and logs that the law requires are kept | 30 days: current PDPL rule [L1]; rest Proposed |
| RULE-114 | If a personal data breach could cause harm, the authority (SDAIA) must be told within 72 hours of learning about it | Privacy | – | A draft rule would include every breach [L1] | Law |
| RULE-115 | The interest form needs name, company, email, mobile number, type (PMO or organisation) and agreement to the privacy notice. Requests are New, Contacted, Invited or Rejected, and are deleted 12 months after the last change (setting) | Landing page | – | None | Form decided; rest Proposed |

## 7. Edge cases
All expected behaviours are **Proposed** unless the related rule is Decided.

| ID | Scenario | Expected behaviour | Related |
|---|---|---|---|
| EC-001 | The invited person already has an account from another workspace | The new workspace is added to the same account. No second account | RULE-011 |
| EC-002 | The invited person's Microsoft email differs from the invited email (alias) | Entry is refused with a message that names the invited email in short form (m***@x.com) and says to contact the admin | RULE-005 |
| EC-003 | Two admins invite the same email at the same moment | One invitation exists. The second admin sees "Already invited" | RULE-005 |
| EC-004 | An invitation expires | The place becomes free again. The admin can send it again | RULE-005, RULE-089 |
| EC-005 | A user loses their authenticator phone | They use one of 10 one-time recovery codes. Without codes, the Workspace Admin (or the Platform Admin, for admins) resets it after checking who they are, and it is logged | RULE-006 |
| EC-006 | The only Platform Admin is blocked by someone's wrong attempts | The block ends after 30 minutes, and recovery codes still work from a device used before | RULE-007, RULE-008 |
| EC-007 | Microsoft or Google sign-in is not available | The login page says so. Users with a second method can use it. Open sessions continue | RULE-006 |
| EC-008 | The user belongs to no active workspace | A page explains it, and shows only the profile and logout | RULE-011 |
| EC-009 | A user changes workspace in one browser tab while another tab is open | Each tab shows its own workspace. A save never goes to the wrong workspace | RULE-011 |
| EC-010 | Permission is removed while the user is filling in a form | Save is refused with a clear message. The text stays on screen so it can be copied | RULE-020 |
| EC-011 | The Workspace Admin tries to remove themselves | Refused until the role is passed to someone else | RULE-015 |
| EC-012 | A removed user still owns partner products, tasks, risks or actions | Before removal the admin sees the list and chooses a new owner, or removes anyway. Then the items are marked "No owner" and appear on the admin's dashboard | RULE-038 |
| EC-013 | A user with assigned work loses access to the partner or section of that work | The admin sees the list of work first, and gives it to others or keeps it without an owner | RULE-012, RULE-038 |
| EC-014 | Two people take the last free place at the same time | Only one succeeds. The other sees the limit message | RULE-090 |
| EC-015 | The PMO lowers a limit while the workspace sends an invitation | The system counts again when saving. The limit never goes below used places | RULE-031 |
| EC-016 | The PMO has no free workspace place or too few users when the admin accepts | Accepting is refused. Both sides are told. The invitation stays open until it expires | RULE-024, RULE-031 |
| EC-017 | The workspace has more users than the limit the PMO offered | The admin cannot accept, and sees both numbers. The PMO can change the offer | RULE-031 |
| EC-018 | The PMO changes what it wants to track while the invitation is waiting | The admin sees the new list and a note that it changed | RULE-024 |
| EC-019 | A workspace with a trial joins a PMO | The trial ends at once, and the PMO's plan applies | RULE-085 |
| EC-020 | Features are lost after a plan change (for example custom fields) | The data is kept and can be viewed, not changed. Automations stop. Everything returns if the plan goes up again | RULE-086, RULE-092 |
| EC-021 | The PMO removes a workspace while its users are working | Their next save is refused, the text stays on screen, and a page explains that the workspace is locked. The admin sees Export and Buy a plan. Reports the PMO already exported stay with the PMO | RULE-033 |
| EC-022 | A PMO has no linked workspaces yet | The PMO page shows how to create or invite the first one, not empty charts | RULE-023 |
| EC-023 | The PMO Admin is also invited as a user in one of the workspaces | Allowed. Inside it they have only the permissions the Workspace Admin gave | RULE-027 |
| EC-024 | A PMO wants to delete a workspace it created | It can archive it or remove it. Removing starts the 30 days of RULE-033, so the admin can still export | RULE-032, RULE-033 |
| EC-025 | A product is removed from a partner that has phases, files or credentials | The user must type the product name. Everything goes to the trash together | RULE-041 |
| EC-026 | A restored partner product has a product that was archived | It is restored and shown as archived | RULE-040, RULE-041 |
| EC-027 | Two users upload a new version of the same file at the same time | Both are kept, as v4 and v5, by time of upload. Nothing is lost. Both users are told | RULE-044 |
| EC-028 | Two files with the same name are added to one folder | The system asks: new version or keep both | RULE-044 |
| EC-029 | The connection breaks during an upload | No half file is visible. The user can try again | RULE-045 |
| EC-030 | A virus is found | The file is blocked for everyone. The uploader and the admin are notified | RULE-045 |
| EC-031 | File names in Arabic, mixed text, or very long | Shown correctly in both directions, and kept the same after download (up to 255 characters) | BR-025 |
| EC-032 | A user who cannot see partner B searches for the exact name of one of its files | No result, and no "hidden results" message | RULE-014, RULE-043 |
| EC-033 | A user with "Show passwords" opens 20 or more secrets within 10 minutes | The Workspace Admin is notified | RULE-050 |
| EC-034 | A password is typed in a normal text field, for example a comment | The system cannot protect it. The screen shows a reminder near credentials and in the help | RULE-049 |
| EC-035 | A completed phase is opened again | Needs a reason. Later phases keep their state, and progress is calculated again | RULE-057 |
| EC-036 | All phases are skipped | Progress shows "No data", not 0% or 100% | RULE-059 |
| EC-037 | A template is edited while someone adds a product to a partner | The product gets the whole old or the whole new template, never a mix | RULE-053 |
| EC-038 | A new baseline is saved after a delay | Days late restart from the new baseline. Reports show that the baseline changed, with the reason | RULE-061, RULE-062 |
| EC-039 | Two people change the same task at the same time | The second person sees what changed, and chooses. No change disappears in silence | RULE-065 |
| EC-040 | A moved date would break 50 or more dependent tasks | One summary with the number and the first ones, and one decision | RULE-069 |
| EC-041 | The user and the workspace are in different time zones | Due dates follow the workspace. Times of meetings show in the user's time zone, with the zone name | RULE-070, RULE-071 |
| EC-042 | A due date falls on a weekend or holiday | Allowed, with a small warning | RULE-071 |
| EC-043 | The budget has actual cost but no planned cost | Shows the amount and "No plan". No percentage, so no division by zero | RULE-075 |
| EC-044 | A meeting is repeated or cancelled in Outlook or Google | The linked meeting shows the new date or "Cancelled". Its minutes are never deleted | RULE-076 |
| EC-045 | The AI key is wrong, expired or has no money left | The user sees "AI is not available now". The admin sees the real reason | RULE-079 |
| EC-046 | A document contains hidden instructions for the AI ("ignore your rules") | AI treats it as text, not as an order. It still cannot see more or change anything | RULE-080, RULE-081 |
| EC-047 | AI has no source for an answer | It says so. Each answer links to its sources | RULE-081 |
| EC-048 | The payment provider answers late or twice | The result is counted once. Until it is known, the page says "Payment is being checked", and the customer cannot pay again | RULE-102 |
| EC-049 | A bank transfer is less or more than the invoice | The Platform Admin records the amount. The plan starts only when the full amount is there. Extra money is kept as credit | RULE-101 |
| EC-050 | A yearly plan is bought on 29 February, or a monthly plan on the 31st | It renews on the last day of the shorter month, and later returns to the original day | RULE-093 |
| EC-051 | The ZATCA service does not answer | The payment stays valid. The invoice is sent again automatically, and the Platform Admin sees it in a list until it is accepted | RULE-100 |
| EC-052 | The same company asks for a second trial with another email | The Platform Admin sees a warning when the company name, email domain or VAT number was used before | RULE-096 |
| EC-053 | The trial or plan ends while users are working | A warning is shown 3 days and 1 day before. At the end, the next save is refused, and the text stays on screen | RULE-087, RULE-096 |
| EC-054 | 500 items become late on the same night | One email with a summary for each user, not 500 | RULE-104 |
| EC-055 | Email cannot be delivered (wrong address) | The app notification still arrives. After 3 failures the admin sees a warning next to the user | RULE-103 |
| EC-056 | An import file has wrong columns, more than 5,000 rows, or formulas | Wrong columns or too many rows: refused, with the template offered. Formulas: only the values are read, and nothing runs | RULE-108 |
| EC-057 | An exported text starts with "=" or "+" | It is written as text, so it cannot run as a formula in Excel | RULE-109 |
| EC-058 | A very large export (for example 50,000 rows) | It is made in the background, and the user is notified. The link works for 24 hours, and only for this user | RULE-109 |
| EC-059 | The same interest form is sent many times by a robot | It is limited, and the same email is saved once | RULE-115 |
| EC-060 | The internet is slow or goes offline | The page says so, and keeps what was typed. It never says "Saved" before it is saved | BR-012 |
| EC-061 | The saved card fails on the renewal day | Payment is tried 24 hours before the end. If it fails, the admin is told at once and can use another card before the end. If nothing is paid by then, the workspace is locked | RULE-087, RULE-093 |
| EC-062 | A large export is not finished when the 30 days end | An export that started before the end is finished, and the admin has 24 hours to download it. Then the data is deleted | RULE-033 |
| EC-063 | The customer pays on the last day, while deletion is being prepared | Payment always wins: deletion starts only after a last check that nothing was paid | RULE-087 |

Checklist considered: empty/null (EC-008, 022, 036, 043), boundaries (EC-014, 015, 050), duplicates (EC-001, 003, 028, 048), concurrency (EC-009, 014, 027, 037, 039),
timeouts and retries (EC-007, 048, 051, 061), partial failure (EC-029, 051, 055), permissions (EC-010 to 013, 021, 032), time zones and dates (EC-041, 042, 050),
currency and rounding (RULE-099, EC-049), localisation (EC-031), deleted or suspended records (EC-012, 024 to 026), abuse (EC-033, 046, 052, 057, 059), slow network (EC-060), large volumes (EC-040, 054, 058).

## 8. Assumptions
1. No customer interviews were done yet (Research §9.1). The rules may change after them.
2. Workspace Admins update their data. Otherwise the PMO page has no value.
3. Moyasar can take repeat payments from saved cards, as its documents say. Foreign cards are not confirmed.
4. Customers can create their own AI provider key.
5. One company uses one workspace. A company with two separate businesses can have two.

## 9. Constraints
- **Budget, date and team:** not decided by the owner. The system must be scalable and cheap to run at the start.
- **Legal:** PDPL, VAT and ZATCA e-invoicing. An adviser must confirm RULE-093 (no money back), 099, 100, 111, 113 and 114 before launch.
- **PDPL is changing:** draft changes were open for comments until 5 November 2026. They include storing personal data in the Kingdom (we already plan this) and reporting every breach within 72 hours [L1]. We did not find whether they are final. Check again in phase 04 and before launch.
- **Invoices** must be kept for at least 6 years, in Saudi Arabia, according to a third-party guide [L2]. The adviser must confirm. Deleting a customer's data (RULE-087) does not delete invoices.
- **Technical:** responsive web, Arabic and English, data stored in Saudi Arabia.

Sources, accessed 2027-01-02:
- [L1] Clyde & Co, draft changes to the PDPL regulations, October 2026: https://www.clydeco.com/en/insights/2026/10/sdaia-publishes-draft-amendments-to-the-pdpl
- [L2] Invopop, Saudi e-invoicing guide: https://docs.invopop.com/compliance/saudi-arabia.md

## 10. Dependencies
| Dependency | Needed for | Status |
|---|---|---|
| Moyasar account, and written answers about foreign cards, repeat payments and fees | BR-020 | Not started; before phase 04 |
| ZATCA e-invoicing connection for the selling company | BR-021 | Not started |
| Saudi hosting that fits the chosen database | BR-027 | Phase 04 |
| Microsoft and Google app registration and approval | BR-003, BR-019 | Before development stage 4; sign-in earlier |
| Email sending service | BR-018 | Phase 04 |
| Legal texts: terms, privacy notice, data processing agreement, refund policy | BR-020, BR-027 | Adviser not chosen |
| 8–10 interviews and 3 pilot customers | OBJ-02 | Owner |

## 11. Glossary
| Term | Definition |
|---|---|
| Workspace | One organisation's private area. There are no projects inside it |
| PMO | Project management office: a customer that follows many workspaces |
| PMO Admin / PMO team | The first user of a PMO / the people they invite to the PMO page |
| Product based | A customer with one workspace and no PMO |
| Partner | An outside company recorded in a workspace. Partners cannot log in |
| Partner product | One product of the list, under one partner, with its own records |
| Project Delivery | The workspace section for work. It is a section name, not a project |
| User / place | A person with access to a workspace or PMO. Each one takes a place in the plan |
| Locked | Users can log in, but all features are closed until someone subscribes. The data is safe for 30 days |
| Linked workspace | A workspace that a PMO pays for and follows |
| Baseline | The saved original plan |
| Health | Green, amber or red, calculated by the system |
| Credentials / secret | Saved system access details / the hidden part (password, client secret, key) |
| MoM | Minutes of meeting |
| PDPL / SDAIA / ZATCA | Saudi data protection law / its authority / the tax authority |
| UAT | User acceptance testing environment |

## 12. Questions and answers

| # | Question | Owner | Due | Answer |
|---|---|---|---|---|
| 1 | Time already paid when a workspace joins a PMO | Moaaz | Answered 2027-01-02 | Own plan is cancelled the same day, no money back, the PMO's plan applies from day one. Plans are paid before use. Add-ons end with the plan, and are paid at once to its end (RULE-085, 091, 093) |
| 2 | Leaving a PMO | Moaaz | Answered 2027-01-02 | A workspace cannot leave. The PMO can remove it. Its admin can export for 30 days at most (RULE-032, 033) |
| 3 | More than one PMO | Moaaz | Answered 2027-01-02 | No, one at a time (RULE-026) |
| 4 | Free viewers | Moaaz | Answered 2027-01-02 | No. Every user is a user (RULE-018, 089) |
| 5 | What a PMO can track | Moaaz | Answered 2027-01-02 | As in RULE-028 and 029 |
| 6 | A customer does not pay | Moaaz | Answered 2027-01-02 | No grace period. Locked at once, data kept for 30 days (RULE-087) |
| 7 | Trial | Moaaz | Answered 2027-01-02 | 7 days. Length, features and limits are set by the platform owner (RULE-096, 097) |
| 8 | Storage | Moaaz | Answered 2027-01-02 | Agreed: 2 GB for each user, 100 MB for each file (RULE-045, 046) |
| 9 | The Platform Admin opens a customer's workspace | Moaaz | Answered 2027-01-02 | View only, without a message to the customer (RULE-111) |
| 10 | Progress formula and health colours | Moaaz | Answered 2027-01-02 | Agreed, with a hint that explains each colour (RULE-059 to 063) |
| 11 | Legal texts: terms, no-refund rule (RULE-093), and whether the law allows viewing a customer's workspace without informing them (RULE-111) | Moaaz, adviser | Before launch | Open |
| 12 | VAT for customers outside Saudi Arabia | Tax adviser | Before launch | Open |
| 13 | Support hours and answer times, also for Enterprise priority support | Moaaz | Before launch | Open, because the team is not decided |
| 14 | Digits in Arabic screens: 123 or ١٢٣ | Moaaz | Phase 04, design | Open |

Answers 1 to 3 also close questions Q11 to Q13 of the Idea Brief.
