# Idea Brief — NEXQORA

| Field | Value |
|---|---|
| Version | 1.0 |
| Date | 2027-01-01 |
| Owner | Moaaz |
| Status | In review |

NEXQORA is an enterprise, multi-tenant web platform for PMOs (project management offices), built to be sold to companies worldwide. The name idea combines Nexus, Quality/intelligence and Orchestration.

## 1. Problem
*These statements are assumptions to validate in phase 02.*

- Organisations that run many projects find it hard to see status, progress, owners and late items in one place.
- Information about partners, products, contacts, documents, meetings and system access is spread across different tools and files.
- PMOs spend manual effort collecting updates and writing reports, so risks and delays can be noticed late.

## 2. Target users & market
- **Primary users:** PMO managers, project managers and project members in organisations that run multiple projects.
- **Secondary users / admins:** Platform Admin (the product owner), Workspace Admins, and project viewers.
- **Country / region / language(s):** Saudi Arabia first (also the selling company's country), then companies worldwide. Arabic (right-to-left) and English from day one.
- **Customer type:** B2B.

## 3. Current alternatives
*Assumption to validate in phase 02:* organisations use a mix of spreadsheets, email, chat, shared folders and general project tools. This can mean no single view across projects, repeated manual reporting, weak links between projects, partners and products, and limited Arabic support.

## 4. Proposed solution
**One sentence:** NEXQORA helps PMOs and project teams to run all their projects, including partner and product work, by bringing them into one Arabic and English workspace with AI assistance, unlike separate spreadsheets, files and tools.

**How it is organised**
- The Platform Admin creates each workspace by hand. The Workspace Admin invites users. There is no self-registration, so a person without an account cannot log in.
- One workspace is one organisation with many projects, optionally grouped into programs. A user can belong to several workspaces and switch between them.
- A project is either internal, or linked to a partner and a product. A partner can have several products, and each partner-product pair has its own owners, contacts, services, phases, roadmap, credentials, documents and meetings.
- Partners, products, services, users and brand files are shared across the workspace.
- A public landing page has an interest form, so the Platform Admin can invite interested companies.

Key capabilities:
1. **Portfolio:** one page of all projects (status, progress, owner, late items), programs, dashboards, reports and exports.
2. **Planning and delivery:** project templates, phases, Gantt, Kanban, roadmap, one timeline with dependencies, and project requests that the PMO approves or rejects.
3. **Control:** team workload, risks, simple budget (planned vs actual, no accounting) and audit log.
4. **Partner and product records:** contacts, services, documents with versions, meetings with minutes and actions, and system credentials kept for documentation only.
5. **AI:** chatbot, meeting minutes, partner and project summaries, drafts, risk and delay alerts, answers and weekly reports across projects. AI drafts, a person approves.
6. **Access and notifications:** workspace permissions (View/Manage per module) plus a role per project (Project Manager, Member, Viewer). Users see only their projects; the PMO manager sees all. Notifications in-app and by email.
7. **Integrations:** Microsoft 365 (including Microsoft sign-in, Outlook and Teams), Google Workspace, Slack, GitHub, Jira (with import), API, webhooks and custom MCP (Model Context Protocol) servers.

**Templates and phases:** the Platform Admin prepares project templates. The Workspace Admin edits the workspace's own copy, which affects new projects only. Approval to close a phase is optional per template, phases can overlap, and progress is calculated by the system.

## 5. Value proposition & differentiation
*Intended differentiators, to be compared with the market in phase 02:*
- One view of all projects, connected to partner and product records.
- Arabic (right-to-left) and English from day one.
- AI uses the customer's own AI provider key. Without a key, AI is off and everything else works.
- Ready-made templates that each workspace can adapt.

## 6. Business model
- **Who pays:** the organisation, by subscription per workspace.
- **Plans:** Starter, Business and Enterprise. Each includes a number of users, a number of projects and a set of features.
- **Add-ons (paid):** extra users and extra projects.
- **Prices and limits:** decided in phase 02.
- **Payment:** Moyasar (mada, Apple Pay, cards), in SAR, with VAT.
- **AI costs:** NEXQORA does not pay for AI usage. Each workspace adds its own AI provider API key and pays the provider directly.
- **Billing period:** monthly or yearly.
- **Free trial:** 7 days, with selected features only.
- **Set by the Platform Admin:** the trial and its features, the plans and the yearly discount are settings in the platform, not fixed in the code.

## 7. Goals & success metrics
The owner agreed these targets on 2027-01-01. They can be changed later.

| Goal | KPI | Target | By when |
|---|---|---|---|
| Release the full system | Share of v1 scope that has passed acceptance testing | 100% | At launch |
| Win first paying customers | Paying workspaces | 5 | 6 months after launch |
| Customers start using it | Share of new workspaces with at least 3 active projects within 30 days of creation | 70% | 6 months after launch |
| Regular use | Share of invited users active each week | 60% | 6 months after launch |
| Keep customers | Share of paying workspaces still subscribed | 90% | 6 months after launch |

## 8. Scope for v1
The full system is built first and released once. There is no smaller first release.

**In scope:**
- Everything in section 4: workspaces, users and permissions, landing page with interest form, and all seven capabilities.
- Subscription plans, add-ons and payment (section 6).
- Customer support for workspaces, with help articles and a support form.
- Arabic and English, responsive web.

**Out of scope:**
- Full accounting or ERP.
- Public self-registration.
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
| Hosting | Production hosting location is decided in phase 04. |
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
| A6 | Per-workspace plans with paid add-ons are acceptable to buyers. | Pricing research in phase 02. |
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
| Q10 | How will customers outside Saudi Arabia pay (currency, payment methods)? | Moaaz | Decide in phase 02 |
