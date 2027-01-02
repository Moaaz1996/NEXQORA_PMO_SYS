# Idea Brief — NEXQORA

| Field | Value |
|---|---|
| Version | 2.0 (CR-001) |
| Date | 2027-01-02 |
| Owner | Moaaz |
| Status | In review |

NEXQORA is an enterprise, multi-tenant web platform for PMOs (project management offices) and organisations that track their own work, built to be sold to companies worldwide. The name idea combines Nexus, Quality/intelligence and Orchestration.

## 1. Problem
*These statements are assumptions to validate in phase 02.*

- Organisations find it hard to see the status, progress, owners and late items of their products and work in one place. A PMO that follows several organisations or teams has the same problem many times over.
- PMOs need long meetings to learn the progress of each team.
- Information about partners, products, contacts, documents, meetings and system access is spread across different tools and files.
- PMOs spend manual effort collecting updates and writing reports, so risks and delays can be noticed late.

## 2. Target users & market
- **Primary users:** PMOs that follow several workspaces, and organisations that track their own products, work and team (Workspace Admins and members).
- **Secondary users / admins:** Platform Admin (the product owner) and sub admins.
- **Country / region / language(s):** Saudi Arabia first (also the selling company's country), then companies worldwide. Arabic (right-to-left) and English from day one.
- **Customer type:** B2B.

## 3. Current alternatives
*Assumption to validate in phase 02:* organisations use a mix of spreadsheets, email, chat, shared folders and general project tools. This can mean no single view across teams and products, repeated manual reporting, weak links between work, partners and products, and limited Arabic support.

## 4. Proposed solution
**One sentence:** NEXQORA helps organisations to track their products, partners, work and team in one Arabic and English workspace with AI assistance, and helps PMOs to follow the progress of all their linked workspaces without long meetings, unlike separate spreadsheets, files and tools.

**How it is organised**

| Role | What they do |
|---|---|
| Platform Admin | Manages the platform, plans, templates and all workspaces. Can create workspaces and invite the first user of a customer |
| PMO | Creates workspaces and adds only the Workspace Admin of each. Sets a user limit for each workspace and can raise or lower it later, but not below the number of users already in the workspace. Sees reports and progress of all linked workspaces and chooses what to track. View and reports only: a PMO cannot change data inside a workspace |
| Workspace Admin (for example the CEO) | Runs one workspace, invites its employees, and can add sub admins with specific permissions |
| Member | Sees and does only what their own permissions allow |

- **Workspace:** one organisation that uses the platform internally to track its own products, work and team. There are no projects inside a workspace. Each workspace has a unique ID.
- **Permissions:** set per user (View/Manage per module). There are no roles per project.
- **Partners** are records inside a workspace. Partners cannot log in. A partner can have several products, and each partner-product pair has its own owners, contacts, services, phases, roadmap, credentials, documents and meetings.
- **Products:** the workspace keeps one product list (name, code, description, documents). A partner's products are chosen from this list. Phases and delivery exist only for a product under a partner. Work that has no partner is tracked in the workspace's Project Delivery section.
- **Product documents:** a product's documents page has a General section for files added there, and one section per partner. A file added under a partner's product appears automatically in that partner's section, with the same updates and versions. It is one file shown in two places, not a copy. A user who cannot see a partner cannot see that partner's section.
- **Workspace sections:** Dashboard, Users, Products, Services, Our Brand, Our Credentials, Partners, Project Delivery (roadmap, milestones, Gantt, Kanban, requirements and backlog), Operations and Reporting, Connections, and customer support with the AI chatbot.
- **Our Credentials** holds the system URL, base URL and IP address per environment (staging, UAT, production). Usernames and passwords are kept in the credentials of services and of partner products.
- **Linking to a PMO:** a workspace created by a PMO is linked to it automatically. A PMO can also invite an existing workspace by its unique ID. The Workspace Admin sees what the PMO will track and must accept. Saved passwords are never shared with the PMO.
- **Sign-in only, no sign-up:** the Platform Admin invites the first user of each customer. At first login, that user chooses **PMO** or **Product based**. A PMO invites only Workspace Admins, and a Workspace Admin invites the other users. A person without an account cannot log in.
- **Separate admin login:** the Platform Admin and its sub admins sign in at their own login address, different from the one for PMOs and workspace users. This login always asks for an authenticator code and blocks repeated wrong attempts.
- A user can belong to several workspaces and switch between them.
- A public landing page has an interest form, so the Platform Admin can invite interested companies.

Key capabilities:
1. **PMO page:** all linked workspaces in one page (status, progress, late items), choice of what to track, reports and exports.
2. **Planning and delivery in a workspace:** dashboard, workspace templates by category, phases, Gantt, Kanban, roadmap, and one timeline with dependencies.
3. **Control:** team workload, risks, issue log, simple budget (planned vs actual, no accounting), and audit log.
4. **Progress signals:** baseline (original plan compared with today's dates), automatic health (green, amber, red), and simple automations such as "when a task is late, notify the owner".
5. **Partner and product records:** contacts, services, documents with versions, meetings with minutes and actions, custom fields, and system credentials kept for documentation only.
6. **AI, inside the platform and for its reports only:** chatbot, meeting minutes, partner and workspace summaries, drafts, risk and delay alerts, answers and weekly reports. AI drafts, a person approves.
7. **Access and notifications:** permissions per user, in-app and email notifications.
8. **Data:** import from Excel, and export to Excel and PDF.
9. **Integrations:** Microsoft 365 (including Microsoft sign-in, Outlook and Teams), Google Workspace, Slack, GitHub, Jira (with import), API and webhooks.

**Templates and phases:** the Platform Admin prepares templates linked to the workspace category (for example software, construction, fintech). The Workspace Admin edits the workspace's own copy, which affects new work only. Approval to close a phase is optional per template, phases can overlap, and progress is calculated by the system.

## 5. Value proposition & differentiation
*Intended differentiators, to be compared with the market in phase 02:*
- A PMO follows many separate workspaces in one page, each with its own partner and product records.
- Arabic (right-to-left) and English from day one.
- AI uses the customer's own AI provider key. Without a key, AI is off and everything else works.
- Ready-made templates that each workspace can adapt.

## 6. Business model
- **Two plan families:** PMO plans and workspace plans, each with Starter, Business and Enterprise.
- **Workspace without a PMO:** pays its own workspace plan, which includes a number of users and a set of features.
- **PMO:** buys a PMO plan, which includes a number of workspaces, a number of users across them and a set of features. The PMO pays for the workspaces it creates **and** for the workspaces that join by invitation.
- **Add-ons (paid):** extra users (all plans) and extra workspaces (PMO plans).
- **Prices and limits:** decided in phase 02.
- **Payment:** Moyasar (mada, Apple Pay, cards), in SAR, with VAT. Bank transfer against an invoice is a second way to pay. Paddle can be added later for customers outside Saudi Arabia.
- **AI costs:** NEXQORA does not pay for AI usage. Each workspace adds its own AI provider API key and pays the provider directly.
- **Billing period:** monthly or yearly.
- **Free trial:** 7 days, with selected features only.
- **Set by the Platform Admin:** the trial and its features, the plans and the yearly discount are settings in the platform, not fixed in the code.

## 7. Goals & success metrics
The owner agreed these targets on 2027-01-01. They can be changed later.

| Goal | KPI | Target | By when |
|---|---|---|---|
| Release the full system | Share of v1 scope that has passed acceptance testing | 100% | At launch |
| Win first paying customers | Paying customers (PMOs or workspaces that pay for themselves) | 5 | 6 months after launch |
| Customers start using it | Share of new workspaces with at least 1 product and 10 tasks within 30 days of creation | 70% | 6 months after launch |
| Regular use | Share of invited users active each week | 60% | 6 months after launch |
| Keep customers | Share of paying customers still subscribed | 90% | 6 months after launch |

## 8. Scope for v1
The full system is built first and released once. There is no smaller first release.

**In scope:**
- Everything in section 4: workspaces, users and permissions, landing page with interest form, and all nine capabilities.
- Subscription plans, add-ons and payment (section 6).
- Customer support for workspaces, with help articles and a support form.
- Arabic and English, responsive web.

**Out of scope:**
- Full accounting or ERP.
- Public self-registration.
- Partner login or partner portal.
- Custom MCP (Model Context Protocol) servers. They can come in a later version.
- NEXQORA paying for AI usage.
- Using saved credentials to log in to other systems.
- Native iOS and Android apps. They come later; the website must work well on phones.

## 9. Constraints
| Type | Constraint |
|---|---|
| Budget | Not decided. The system must be scalable and cost-effective: start with low running costs and grow with the number of customers. NEXQORA does not pay for customers' AI usage. |
| Deadline | Not decided. |
| Team | Not decided. |
| Compliance / legal | Saudi Personal Data Protection Law (PDPL), VAT, ZATCA (Saudi Zakat, Tax and Customs Authority) e-invoicing. |
| Platforms | Responsive web, including Platform Admin and Workspace Admin areas. Native iOS/Android apps come later. |
| Languages | Arabic (RTL) and English. |
| Hosting | Customer data is stored in Saudi Arabia. The cloud provider and database are chosen in phase 04. Managed Supabase has no region there. |
| Technology (preferred, to be confirmed in phase 04) | React frontend, Node.js backend, Supabase, Docker, CI/CD on GitHub. |
| Saved passwords | Hidden by default, with an eye icon to show them. Only users with permission see the eye icon, passwords are encrypted, each view is logged, and AI never sees them. |
| Sign-in | Microsoft or Google sign-in for everyone who has it. For others, email and password plus an authenticator app. |
| Building | Build in stages. Code is kept in GitHub, and each finished part goes to a private hosted test site for the owner to try. The live site is released once, when everything is finished. |

## 10. Assumptions & riskiest assumption
| # | Assumption | How we'll validate |
|---|---|---|
| A1 | **Riskiest:** building the full system before any customer uses it will still produce a product that customers want to buy. | Customer interviews and market research in phase 02; show designs or a private test site to potential customers before release. |
| A2 | PMOs have the problems in section 1 and are not well served by what they use today (section 3). | Phase 02 research and interviews. |
| A3 | Customers are willing and able to add their own AI provider key and pay the provider. | Ask potential customers in phase 02. |
| A4 | Companies outside Saudi Arabia will accept the hosting and data location. | Phase 02 research; hosting decision in phase 04. |
| A5 | Arabic and English support matters to buyers. | Phase 02 research and interviews. |
| A6 | PMO plans and workspace plans with paid add-ons are acceptable to buyers. | Pricing research in phase 02. |
| A7 | Moyasar and SAR payment are enough for the first customers. | Confirm in phases 02 and 04, including how customers outside Saudi Arabia would pay. |

## 11. Open questions
| # | Question | Owner | Status |
|---|---|---|---|
| Q1 | What is the budget? | Moaaz | Not decided; must be scalable and cost-effective |
| Q2 | What is the target launch date? | Moaaz | Not decided |
| Q3 | Who is on the team? | Moaaz | Not decided |
| Q4 | Do you confirm or want to change the proposed KPIs and targets in section 7? | Moaaz | Answered: agreed |
| Q5 | Is there a free trial and a yearly discount? | Moaaz | Answered: 7 days with selected features; trial and discount are Platform Admin settings |
| Q6 | How are saved passwords shown? | Moaaz | Answered: hidden, with an eye icon; rules in section 9 agreed |
| Q7 | Do you agree to the proposed sign-in methods (section 9)? | Moaaz | Answered: agreed |
| Q8 | Do you agree to build in stages on a private test site before the single release? | Moaaz | Answered: agreed |
| Q9 | Are native iOS and Android apps out of scope for v1? | Moaaz | Answered: yes, mobile apps later |
| Q10 | How will customers outside Saudi Arabia pay (currency, payment methods)? | Moaaz | Proposed: Moyasar and bank transfer first, Paddle later (CR-001) |
| Q11 | When a paying workspace joins a PMO, what happens to the time it already paid for? | Moaaz | Suggested: its plan runs to its end date, then the PMO pays. Settle in phase 03 |
| Q12 | When a workspace leaves its PMO, who pays and who keeps the data? | Moaaz | Suggested: the workspace keeps its data and has 30 days to buy its own plan. Settle in phase 03 |
| Q13 | Can a workspace be linked to more than one PMO? | Moaaz | Suggested: no, one PMO at a time. Settle in phase 03 |
