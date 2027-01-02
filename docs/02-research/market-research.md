# Brainstorming & Market Research — NEXQORA

| Version | Date | Author | Status |
|---|---|---|---|
| 1.0 | 2027-01-01 | market-analyst | First version |
| 2.0 | 2027-01-02 | market-analyst | In review. Follows CR-001 (PMO and workspace structure) and the prices agreed by the owner |

**How to read this document.** `[S1]` points to the source list in section 12. **Estimate** means we calculated or assumed it. USD is converted at 3.75 SAR per USD [S60]. **No customer interviews were done.** Nothing here proves that a customer will pay.

## 1. Executive summary

- **Recommendation: Go, with conditions.** The need is real, but the market is crowded. Talk to buyers before and during the build.
- **Arabic alone is not unique.** Celoxis, Zoho Projects, ClickUp (beta) and several Saudi or Arabic-first tools offer Arabic (section 4).
- **Our angle:** a PMO follows many separate workspaces in one page, each with its own partner and product records, full Arabic and English, a price per organisation, and AI with the customer's own key. The combination is our claim. We did not find it in one product, but we did not test every product.
- **Agreed prices (SAR per month, excluding VAT):** workspace plans 449 / 1,299 / from 3,499; PMO plans 1,499 / 3,299 / from 6,999. Yearly = 10 months (16.7% off). Not yet tested with customers.
- **Payment:** Moyasar in SAR, plus bank transfer against an invoice. Fallback for foreign customers: Paddle (merchant of record).
- **Closest rival on price:** Celoxis Core, USD 10 per user with portfolio management included. It costs the same as our workspace plans up to 25 users (section 7.4).
- **Biggest risks:** building everything before any customer test (A1), and data location. monday.com, Atlassian and Supabase show **no Saudi region** in their region lists [S55][S56][S57].
- **Saudi market estimate:** about 3,000 reachable organisations, about SAR 33 million a year (USD 9 million). Low confidence.

## 2. Brainstorm — feature ideas

The owner decided that the full system is released once. So MoSCoW shows **build priority and what can be cut if time runs out**, not release order.

| # | Feature idea | Theme | MoSCoW (v1) | Rationale |
|---|---|---|---|---|
| 1 | PMO page: all linked workspaces, status, progress, late items | PMO | Must | Main problem in the brief |
| 2 | Dashboards, reports, export to Excel/PDF | Portfolio | Must | 44% of respondents in one survey are dissatisfied with PMO reporting [S40] |
| 3 | Automatic weekly status report, editable before sending | Portfolio | Must | 72% spend half a day or more a month collating reports [S40] |
| 4 | Templates, phases, Gantt, Kanban, roadmap, dependencies | Planning | Must | Standard in competing tools |
| 5 | PMO creates, links and invites workspaces; user limit per workspace | PMO | Must | New structure (CR-001) |
| 6 | Workload, risks, simple budget, audit log | Control | Must | PMO and enterprise need |
| 7 | Partner and product records, contacts, documents, meetings | Records | Must | Main difference from general tools |
| 8 | Arabic RTL and English, mixed-text handling, Arabic reports | Localisation | Must | Users ask for it [S22][S24] |
| 9 | Hijri and Gregorian dates, Saudi working week and holidays | Localisation | Should | An Arabic-first tool already has Hijri dates [S17] |
| 10 | Excel import for products, partners and tasks | Adoption | Must | Buyers move from spreadsheets (assumption). In the brief since CR-001 |
| 11 | Sample demo data in a new or trial workspace | Adoption | Should | A 7-day trial is short. Not in the brief |
| 12 | AI chat, drafts, minutes, summaries (own key) | AI | Must | In the brief |
| 13 | AI key setup wizard with step guide, test button and spend tips | AI | Must | Lowers own-key friction [S36][S37] |
| 14 | Roles, permissions, Microsoft and Google sign-in | Access | Must | In the brief |
| 15 | Microsoft 365, Teams, Google, Slack, Jira, GitHub, API, webhooks | Integrations | Must (Microsoft first) / Should (others) | Large scope. Cut order if late: GitHub, Slack |
| 16 | System credential records (hidden, logged) | Records | Should | In the brief. High security duty |
| 17 | Plans, add-ons, trial, ZATCA invoices, bank-transfer marking | Billing | Must | Needed to get paid. Bank transfer is a proposed addition |
| 18 | Billing screen that shows when a bigger plan is cheaper | Billing | Should | Avoids surprise add-on costs (section 7) |
| 19 | Native mobile apps | Platform | Won't | Out of scope in the brief |
| 20 | Full accounting or ERP, public self-registration, partner login, paid AI usage, custom MCP servers | Scope | Won't | Out of scope for v1 in the brief |

### 2.1 Features worth taking from competitors

The rows marked "Added" are in the Idea Brief since CR-001.

| Feature | Seen in | Suggestion | Why |
|---|---|---|---|
| Baseline: compare the original plan with today's dates | Celoxis, all plans [S9] | Added | Shows how late a product is, and why |
| Automatic health (red, amber, green) | Celoxis Essentials and above [S9] | Added | Less manual reporting; gives AI alerts clear data |
| Issue log next to the risk list | Celoxis Essentials and above [S9] | Added | Standard PMO record |
| Custom fields | Celoxis, limited by plan [S9] | Added | Each PMO tracks different data |
| Simple automations ("when a task is late, notify the owner") | monday Standard and above [S1]; Asana Starter and above [S2] | Added | Saves follow-up work |
| View-only portal for partners | Celoxis Business, client portal [S9] | No | Owner decided that partners cannot log in |
| Goals linked to products | Asana Advanced [S2] | Later | Useful for large PMOs, not needed first |
| Capacity planning for future months | Celoxis, all plans [S9] | Later | Workload view comes first |
| Timesheets, billing | Celoxis [S9] | No | Close to accounting, which is out of scope |

## 3. Market definition & size

**Target market:** PMOs that follow several organisations or teams, and organisations that track their own products, partners and work. Saudi Arabia first, then companies worldwide. B2B.

### 3.1 Facts

| Fact | Value | Source | Confidence |
|---|---|---|---|
| Active enterprises in Saudi Arabia, 2025 (all sizes) | 1,366,301 | GASTAT [S43] | Official |
| Medium enterprises, end of Q2 2023 | 17,888 (small 152,825; micro about 1.06 million) | Monsha'at, reported by Arab News [S44] | Official figure, old |
| Large enterprises (250+ workers) | **Not found** | GASTAT defines the class [S45] | N/A |
| Global PPM (project portfolio management) software, 2026 | USD 9.79 billion; USD 17.75 billion by 2031 | MarketsandMarkets [S46] | **Low** (commercial report) |
| Global PPM market, 2026 (second view) | USD 7.69 billion; USD 13.21 billion by 2031 | Mordor Intelligence [S47] | **Low** (commercial report) |
| Saudi PPM market | Page says it will "add to more than USD 150.00 Million by 2026-31". Meaning is unclear | Bonafide Research [S48] | **Very low** |

### 3.2 Size (all estimates)

| Metric | Value | Method |
|---|---|---|
| TAM, global | USD 7.7–9.8 billion (2026) | Two commercial reports [S46][S47]. Low confidence |
| TAM, Saudi (our price level) | **Estimate:** SAR 218 million a year (USD 58 million) | (17,888 medium + 2,000 large) x SAR 10,940 |
| SAM, Saudi | **Estimate:** about 2,980 organisations, SAR 33 million a year (USD 9 million). Range SAR 11–54 million | 19,888 x 15% (range 5–25%) x SAR 10,940 |
| SOM, end of year 1 / 2 / 3 | **Estimate:** 10 / 30 / 60 workspaces = SAR 0.11 / 0.33 / 0.66 million yearly recurring revenue | Workspaces x SAR 10,940. Year 3 is about 2% of SAM |

Assumptions behind the numbers (none are measured):

- 2,000 large organisations. No official count was found.
- 15% of medium and large organisations have enough work to track and would buy a cloud PMO tool.
- Average yearly contract SAR 10,940 = 50% Starter (4,490) + 40% Business (12,990) + 10% Enterprise (34,990), without add-ons. PMO plans cost more but are not included, because the number of PMOs is not known.
- The 10 workspaces in year 1 follows the brief target of 5 paying customers in 6 months.
- Public sector bodies are not counted separately. They may be large buyers but have hosting rules (section 9).

### 3.3 Trends and drivers

- Microsoft Project Online retired on 30 September 2026 [S12]. Some organisations may still be looking for a replacement (assumption).
- Competitors now sell AI with credits or per-request fees [S1][S2][S4][S6]. A recent review complains: "Credit system isn't good." (4 December 2026) [S35].
- Arabic support is spreading: ClickUp announced an Arabic beta on 14 December 2026 [S22].
- Saudi data protection rules are being enforced, including cross-border transfer rules [S52].
- E-invoicing now reaches smaller companies: wave 25 covers VAT revenue above SAR 187,500, integration by 1 February 2027 [S51].

## 4. Competitor analysis

All prices were checked on **2027-01-01**. Taxes are normally extra. "$" pages often do not name the currency; we read it as USD.

### 4.1 Prices

| Competitor | Type | Price (cheapest relevant plans) | Billing basis | Minimum / limits | Source |
|---|---|---|---|---|---|
| monday.com (work management) | Direct (general) | Basic $9, Standard $12, Pro $19, Enterprise custom. Monthly billing: $12 / $14 / $24 | Per seat per month, yearly | 3 seats, then blocks of 5; over 40 asks for a quote | [S1]; monthly prices from a competitor's blog [S34] |
| Asana | Direct (general) | Starter $10.99, Advanced $24.99; monthly $13.49 / $30.49 | Per user per month | No minimum stated | [S2] |
| Smartsheet | Direct (general) | Pro $9, Business $19; monthly $12 / $24 (page text was run together; verify) | Per member per month | Pro 1–10, Business 3+, Enterprise 10+ | [S3] |
| ClickUp | Direct (general) | Core $9, Business $17, Max $100; list $12 / $25 / $120 | Per user per month, yearly | Not stated | [S4] |
| Wrike | Direct (general) | Team $10, Business $25 | Per user per month, yearly | Team 2–15, Business 5–200 | [S5] |
| Jira | Indirect | Standard $8.48, Premium $15.56 (page does not say monthly or yearly) | Per user per month | Free up to 10 users | [S6] |
| Microsoft Planner | Indirect | Plan 1 $10; Planner and Project Plan 3 $30 | Per user per month, yearly | Not stated | [S7] |
| Zoho Projects | Direct (general) | Premium $4, Enterprise $9, Ultimate $14 (from Capterra, not the vendor page) | Per user per month | Not stated | [S11] |
| Celoxis | Direct (PPM) | Core $10, Essentials $25, Professional $35, Business $45 | Per standard user per month, yearly | 5 full users | [S9] |
| OpenProject | Direct (PPM, open source) | Basic EUR 5.95, Professional 10.95, Premium 15.95 | Per user per month | 25 / 25 / 100 users | [S10] |
| ProjectManager | Direct (PPM) | **Amounts not readable on the page** | Per user, monthly or yearly | Team up to 10 users | [S13] |
| Basecamp | Indirect (flat) | $29 (5 users), $79 (10), $99 (15), Pro Unlimited $199 billed yearly. The same page also mentions $329 | Flat per organisation | 3 / 8 / 12 / unlimited projects | [S8] |
| ProofHub | Indirect (flat) | $45 (40 projects); $89 offer for 3 months, then $135 (unlimited), yearly | Flat, unlimited users | 40 or unlimited projects | [S14] |
| Fareeqy (فريقي) | Regional, Arabic-first | $29 (5 members), $59 (10), $79 (15), $149 unlimited (yearly). From a directory, not the vendor page | Flat | By members | [S17] |
| Artala | Arabic supported; vendor country not stated | Free (3 users); Pro $7 | Per user per month | – | [S18] |
| Nawat | Saudi, Arabic-first | "Starts at $0.00"; paid price not published | Per user | – | [S19] |
| P+ (Masterteam) | Saudi, PMO platform | Not published | – | – | [S15] |
| PMWeb (via a Saudi reseller) | Regional PPM (capital projects) | Not published | – | – | [S16] |

### 4.2 Arabic, portfolio, AI pricing, data location

| Competitor | Arabic / RTL | Portfolio features | AI pricing | Data location |
|---|---|---|---|---|
| monday.com | Not in the 15 listed languages [S20] | Portfolio listed only in Enterprise [S1] | Credits in plan, more can be bought [S1] | US, EU, APAC; Middle East stored in EU [S55] |
| Asana | Not in the 14 listed languages [S21] | Advanced and above [S2] | Included requests, then $0.50–0.60 per request [S2] | Not checked |
| Smartsheet | Arabic text can be typed; an old archived post says no Arabic interface [S25] | Not checked | No separate AI fee seen [S3] | Not checked |
| ClickUp | **Beta in ClickUp Labs, web (December 2026)** [S22] | Not shown on price page | Credits in plan; $10 per 10,000 [S4] | US, EU, APAC on Enterprise and Max [S4] |
| Wrike | Not checked | Not checked | Not checked | Not checked |
| Jira | Arabic language request open, unresolved [S23] | Not checked | AI credits per user [S6] | 12 locations, none in Saudi Arabia [S56] |
| Microsoft | Project Online listed Arabic [S26] (now retired). New Planner not checked | Plan 1 view only; Plan 3 create [S7] | Copilot $30 per user per month [S7] | Not checked |
| Zoho Projects | Arabic announced 2021 [S27] | Not checked | Not checked | Zoho has Saudi data centres; the page does not name Projects [S28] |
| Celoxis | Arabic announced (undated). The page does not say whether the screens switch to right-to-left [S29] | All tiers; strategic portfolio on Business [S9] | Not mentioned [S9] | US and EU; on-premise possible [S9] |
| P+ | Arabic and English [S15] | Yes [S15] | Not mentioned | Not stated |
| Fareeqy | Arabic RTL, Hijri [S17] | Not listed | AI assistant; pricing not stated [S17] | Not checked |
| Nawat | Arabic first, RTL [S19] | Multiple projects [S19] | Not stated | Hosted in Dammam [S19] |
| PMWeb | Not mentioned [S16] | Yes (PPM) | Not stated | Saudi cloud region [S16] |

### 4.3 Strengths and weaknesses (our reading)

| Competitor | Target segment | Strengths | Weaknesses for our buyer |
|---|---|---|---|
| monday, Asana, ClickUp, Smartsheet, Wrike | All teams and sizes | Known brands, many integrations, easy to start | Cost grows per user; portfolio often in higher tiers; Arabic missing or new |
| Microsoft Planner | Microsoft 365 customers | Already installed and trusted | Portfolio creation needs $30 per user |
| Jira | Software teams | Strong for development | Not built for a PMO across departments |
| Zoho Projects | Small and medium | Very cheap, Arabic, Saudi presence | General tool, not PMO-first (our reading) |
| Celoxis, OpenProject, ProjectManager | PMOs and PPM | Deep portfolio features | Per user; OpenProject has high user minimums |
| P+, PMWeb | Saudi PMOs, government, construction | Local presence and projects | No public price; likely sales-led (assumption) |
| Nawat | Saudi government, regulated mid-size and large companies [S19] | Arabic-first, hosted in Dammam, self-serve | New to us; paid price not published; PMO depth not checked |
| Fareeqy, Artala | Small teams (our reading) | Arabic support, cheap | Light PMO features (our reading of listings) |
| Basecamp, ProofHub | Small and medium | Simple flat price | No real portfolio management seen |

### 4.4 Feature comparison

"–" means not checked or not seen in the pages we opened. It does not mean missing.

| Feature | Us (planned) | monday | Celoxis | Zoho Projects |
|---|---|---|---|---|
| One page for many teams | Yes, PMO plans | Enterprise [S1] | All tiers [S9] | – |
| Arabic | Yes, with RTL, day one | Not listed [S20] | Yes; RTL layout not confirmed [S29] | Yes [S27] |
| Partner and product records | Yes | – | – | – |
| Price per organisation | Yes | No | No | No |
| AI with own key | Yes | Vendor credits | – | – |
| Data stored in Saudi Arabia | Planned | No | – | Zoho data centres; product not confirmed [S28] |
| SAR price with ZATCA invoice | Planned | – | – | – |

### 4.5 What users say (recent)

Comments show interest, not market size.

| Quote | Where and date |
|---|---|
| "We would like to request the addition of Arabic language support to ClickUp." | ClickUp feedback board, 9 November 2026 [S22] |
| "Please add Arabic as a supported interface language in ClickUp" | Same board, 22 September 2026 [S22] |
| "The additional costs for AI functionality. Credit system isn't good." | monday.com review, Capterra, 4 December 2026 [S35] |
| "I thought I could publish more than 3 dashboards." | monday.com review, Capterra, 2 December 2026 [S35] |
| "the text direction becomes jumbled or reversed, making it difficult to read." | Asana forum, 1 August 2025 (older) [S24] |

We found few recent PMO complaints on Reddit or Hacker News. One search was rejected by the search tool.

## 5. Personas

**These are assumptions, not real people.** Check them in interviews.

### Persona 1 — "Noura", PMO manager (primary)
- Context: follows 5–15 organisations or teams, each with its own workspace. Works in Arabic and English.
- Goals: one page for all workspaces; fewer long meetings; fewer late surprises; quick management report.
- Pains: chases updates by chat and email; builds slides by hand.
- Current tools: Excel, email, Teams or WhatsApp, some project tool in one department.
- Buying trigger: a leadership request for a portfolio report; a new PMO; an old tool retired.
- Objections: "Will teams really update it?" "Where is our data?" "Is it cheaper than what we have?"

### Persona 2 — "Faisal", Workspace Admin (CEO or head of product)
- Context: runs one organisation with its own products, partners and team. May or may not have a PMO above.
- Goals: see what is late, keep partner contacts, documents and credentials together, control who sees what.
- Pains: double entry; information in many places; repeated status meetings.
- Current tools: spreadsheets, shared folders, email.
- Trigger / objections: accepts the tool if updating takes minutes. Asks what exactly the PMO can see.

### Persona 3 — "Khalid", IT and security approver
- Context: must approve any cloud tool that holds company data.
- Goals: Microsoft sign-in, roles, audit log, data location, clear contract.
- Pains: unknown vendors; passwords stored in files.
- Trigger / objections: data outside the Kingdom; stored credentials; where AI sends data.

### Persona 4 — "Sara", budget owner (director)
- Context: signs the purchase.
- Goals: know what is late and why; predictable cost.
- Trigger / objections: wants a yearly price and a proper VAT invoice. Asks "Why not use Microsoft or monday?"

## 6. Customer journey (primary persona)

```mermaid
journey
  title Noura, PMO manager (assumed)
  section Discover
    Hits a reporting problem: 2: Noura
    Finds the landing page and sends the interest form: 4: Noura
  section Evaluate
    Platform Admin invites her, she chooses PMO: 4: Noura, Platform Admin
    Creates workspaces and adds their admins: 4: Noura
    Workspace admins invite employees and add data: 2: Workspace admins
    Adds the AI key with IT help: 2: Noura, IT
    Sees all workspaces in one page: 5: Noura
  section Buy
    IT and security review: 2: Noura, IT
    Director approves plan and invoice: 3: Noura, Director
  section Use
    Teams update their work weekly: 3: Workspace admins, Employees
    Sends the weekly report: 5: Noura
    Adds workspaces and users: 4: Noura, Director
```

Weak points: the value appears only after the workspace admins add data; 7 days may end before IT approves; the AI key needs another team.

## 7. Pricing & business model options

### 7.1 Options

| Option | Description | Pros | Cons |
|---|---|---|---|
| A. Per user | Like monday or Asana | Simple to compare; grows with use | Not the owner decision; punishes wide use |
| B. Flat, unlimited | Like Basecamp | Very simple | Large customers pay too little; not the owner decision |
| **C. Plans with limits and add-ons (decided)** | PMO plans and workspace plans | Predictable for buyer; grows with customer | Needs clear upgrade rules |
| D. Setup or training service | One-time fee, quoted | Helps adoption, early cash | Needs people; optional, outside v1 software |

### 7.2 Prices agreed by the owner on 2027-01-02 (all **excluding 15% VAT**)

**Workspace plans**, for an organisation without a PMO:

| | Starter | Business | Enterprise (from) |
|---|---|---|---|
| Monthly | SAR 449 (about USD 120) | SAR 1,299 (about USD 346) | SAR 3,499 (about USD 933) |
| Yearly | SAR 4,490 | SAR 12,990 | SAR 34,990 |
| Users included | 10 | 30 | 100 |
| Extra user, per month | SAR 45 | SAR 39 | SAR 32 |

**PMO plans**, where the PMO pays for all its workspaces, created or invited:

| | Starter | Business | Enterprise (from) |
|---|---|---|---|
| Monthly | SAR 1,499 (about USD 400) | SAR 3,299 (about USD 880) | SAR 6,999 (about USD 1,866) |
| Yearly | SAR 14,990 | SAR 32,990 | SAR 69,990 |
| Workspaces included | 3 | 8 | 20 |
| Users included, all workspaces together | 30 | 75 | 200 |
| Extra workspace, per month | SAR 199 | SAR 179 | SAR 149 |
| Extra user, per month | SAR 45 | SAR 39 | SAR 32 |

- Yearly price of an add-on = 10 x the monthly price.
- The PMO divides its users between its workspaces with a limit for each one.
- Example: PMO Business with 10 workspaces and 90 users = 3,299 + 2 x 179 + 15 x 39 = SAR 4,242 per month.
- All prices are Platform Admin settings.

**Yearly discount: 2 months free (16.7%).** Competitors: monday 18% [S1], Asana up to 18% [S2], Jira up to 17% [S6], ProjectManager 16–17% [S13], Smartsheet about 21–25% [S3], ClickUp about 25–32% from list price [S4], ProofHub 10% [S14]. It stays a Platform Admin setting.

### 7.3 Feature split

Proposed split. The same levels apply to both families. Every PMO plan also has the PMO page, workspace linking, and user limits.

| Feature | Starter | Business | Enterprise |
|---|---|---|---|
| Products, partners, services, documents, meetings | Yes | Yes | Yes |
| Phases, templates, Gantt, Kanban, roadmap, baseline | Yes | Yes | Yes |
| Dashboard, automatic health, Excel import, Excel and PDF export | Yes | Yes | Yes |
| Arabic and English, permissions, Microsoft/Google sign-in, authenticator app | Yes | Yes | Yes |
| Credentials, with password protection | Yes | Yes | Yes |
| Risks and issue log | Yes | Yes | Yes |
| AI chat, drafts, minutes, summaries (own key) | Yes | Yes | Yes |
| Email and in-app notifications, support form | Yes | Yes | Yes |
| Workload, budget, custom fields, automations | – | Yes | Yes |
| AI risk and delay alerts, weekly reports | – | Yes | Yes |
| Microsoft 365, Google, Slack, GitHub, Jira (with import) | – | Yes | Yes |
| API and webhooks | – | – | Yes |
| Audit log view and export | – (recorded, not shown) | 12 months | Full |
| Priority support and onboarding | – | – | Yes |

Security features (sign-in, encryption, logging of password views) are never an extra-cost item.

### 7.4 Total cost compared (USD per month, yearly billing)

Ours = yearly price / 12, cheapest workspace plan that fits the user count. Competitors = list price x users. Excludes VAT and AI usage.

| Users | **Ours** | monday Standard / Pro | Asana Advanced | Smartsheet Business | Wrike Business | Celoxis Core / Essentials | Microsoft Plan 3 | Zoho Enterprise | Basecamp Pro Unlimited |
|---|---|---|---|---|---|---|---|---|---|
| 10 | **100** (Starter) | 120 / 190 | 250 | 190 | 250 | 100 / 250 | 300 | 90 | 199 |
| 25 | **250** (Starter + 15) or **289** (Business) | 300 / 475 | 625 | 475 | 625 | 250 / 625 | 750 | 225 | 199 |
| 50 | **462** (Business + 20) | 600 / 950 | 1,250 | 950 | 1,250 | 500 / 1,250 | 1,500 | 450 | 199 |
| 100 | **778** (Enterprise) | 1,200 / 1,900 | 2,499 | 1,900 | 2,500 | 1,000 / 2,500 | 3,000 | 900 | 199 |

Arithmetic:

| Users | Ours in SAR per month, monthly rate | Yearly equivalent (x 10 / 12), then / 3.75 | Competitors |
|---|---|---|---|
| 10 | 449 | 374.17 SAR = USD 99.8 | 10 x 12, 19, 24.99, 19, 25, 10, 25, 30, 9 |
| 25 | 449 + 15 x 45 = 1,124; Business 1,299 | 936.67 = USD 249.8; 1,082.50 = USD 288.7 | 25 x the same prices |
| 50 | 1,299 + 20 x 39 = 2,079 | 1,732.50 = USD 462 | 50 x the same prices |
| 100 | 3,499 | 2,915.83 = USD 777.6 | 100 x the same prices |

Notes: monday sends teams over 40 users to a quote [S1], so its 50 and 100 user figures are list-price arithmetic only. Celoxis assumes all are standard users; cheaper contributor seats exist [S9].

**Reading:** from 25 users up we cost less than Asana Advanced, Smartsheet Business, Wrike Business, Celoxis Essentials and Microsoft Plan 3. We are **not** the cheapest:

- **Celoxis Core is the closest price rival.** At USD 10 per user it already includes portfolio management [S9], and Celoxis has announced Arabic [S29]. It costs the same as us at 10 and 25 users. We are cheaper at 50 (462 vs 500) and 100 (778 vs 1,000).
- Zoho is cheaper at 10, 25 and 50 users. Basecamp is cheaper from 25 users. Arabic-first small tools are also cheaper [S17][S18].

So we must win on partner and product records, full Arabic, PMO depth and local service, not on price.

**PMO plans compared** (USD per month, yearly billing, same method, included users only):

| Plan | **Ours** | Zoho Enterprise | Celoxis Core | monday Standard | Asana Advanced |
|---|---|---|---|---|---|
| PMO Starter, 30 users | **333** | 270 | 300 | 360 | 750 |
| PMO Business, 75 users | **733** | 675 | 750 | 900 | 1,874 |
| PMO Enterprise, 200 users | **1,555** | 1,800 | 2,000 | 2,400 | 4,998 |

Ours: 1,499, 3,299 and 6,999 x 10 / 12 / 3.75. Competitors: users x USD 9, 10, 12 and 24.99. PMO Starter costs more than Zoho and Celoxis Core, so its value must come from separate workspaces and partner records.

### 7.5 Break-even checks

| Check | Result |
|---|---|
| Workspace Starter + extra users vs Business | At 28 users: SAR 1,259 < 1,299. At 29: SAR 1,304 > 1,299. Business is cheaper from 29 |
| Workspace Business + extra users vs Enterprise | Enterprise is cheaper from 87 users (SAR 3,522 vs 3,499) |
| PMO Starter + extra users vs PMO Business | PMO Business is cheaper from 71 users (SAR 3,344 vs 3,299) |
| PMO Business + extra users vs PMO Enterprise | PMO Enterprise is cheaper from 170 users (SAR 7,004 vs 6,999) |
| PMO plan vs one workspace plan with the same users | The PMO plan is always a little dearer, so a single organisation has no reason to buy it: 30 users 1,499 vs 1,299; 75 users 3,299 vs 3,054; 200 users 6,999 vs 6,699 |
| PMO Business vs 8 separate Business workspaces | SAR 3,299 (75 users in total) vs 10,392 (240 users). The PMO pays for the users it needs |

Each break-even on users comes before the bigger plan is full, so upgrading is rational. **Rule to add in phase 03:** the billing screen must show when the next plan is cheaper.

### 7.6 Trial (7 days, settings can change)

| In the trial | Not in the trial |
|---|---|
| Products, partners, documents, meetings, phases, Gantt, Kanban, dashboards | API and webhooks |
| Templates, Arabic and English | External integrations, except Microsoft/Google sign-in |
| PMO page, when the first user chose PMO | Credentials |
| AI with the customer's own key | Export of all data |
| Limits: 5 users; for a PMO, 2 workspaces | – |

Start the 7 days when the first Workspace Admin signs in, not when the workspace is created. Other tools give longer trials: monday 14 days [S1], Basecamp 30 days [S8].

### 7.7 Payment, including customers outside Saudi Arabia

| Option | Works for a Saudi seller? | Foreign buyers | Recurring | Fees | Notes |
|---|---|---|---|---|---|
| **Moyasar** | Yes. Needs Saudi commercial registration or freelance licence and Saudi bank account [S62] | Lists Visa, Mastercard, Amex [S61]. It does not say whether foreign-issued cards are accepted, and its FAQ says it "currently focuses on providing services within Saudi Arabia only" [S62]. Multi-currency (AED, BHD, KWD, QAR, USD) is for aggregation merchants only; settlement in SAR with a margin [S63] | Yes, saved card; mada needs confirmation on the account; Google Pay not supported [S64] | **Not published**; sales quote [S61][S62] | SAR billing fits the brief |
| Paddle (merchant of record) | Saudi Arabia is **not** on its unsupported list [S65] | Over 200 countries [S66]; Paddle collects and pays sales taxes [S67] | Yes | 5% + USD 0.50 per transaction [S67] | Confirm account approval and payout to Saudi bank |
| Lemon Squeezy (merchant of record) | Saudi bank payouts listed [S68] | Global | Yes (not checked) | Not checked | Alternative to Paddle |
| Stripe | **No**: Saudi Arabia is not on the availability list [S69]. Possible only with a company, address and bank account in a supported country, such as the UAE [S69][S76] | Yes | Yes | UAE account: 2.9% + AED 1 on domestic cards, plus 0.7% for subscriptions; the international card rate is not on the page [S77] | Foreign sales tax stays our duty |
| Tap | Saudi pages exist | Says it accepts international cards [S70] | Apple Pay and mada renewals described [S70] | Not published | Backup gateway |
| HyperPay, PayTabs, Checkout.com | Not verified. PayTabs has a Saudi package (test-phase prices) [S71] | Not checked | Not checked | PayTabs package: SAR 49/month, mada 1%, cards 2.25% + SAR 1 (third-party report) [S71] | Get quotes only if Moyasar fails |
| Bank transfer against invoice | Yes | Yes (bank fees) | Manual | Bank fees | Needed for yearly and Enterprise; Platform Admin marks it paid |

**Fee example, one Business month (SAR 1,299 = USD 346.40), our calculation**

| Provider | Arithmetic | Fee |
|---|---|---|
| Stripe (UAE account) | 346.40 x 3.6% + AED 1 (USD 0.27) | USD 12.74, before any extra for international cards, currency conversion or tax work |
| Paddle | 346.40 x 5% + 0.50 | USD 17.82, sales tax handling included |
| Moyasar | Fee not published | Ask for a quote |

**Recommendation**
1. **Launch:** Moyasar for all card payments, prices in SAR, plus bank transfer for yearly and Enterprise. One billing system.
2. **Fallback:** Paddle for customers outside the GCC, added when foreign cards fail or an adviser says we must collect foreign taxes. It is a second billing integration, so keep billing replaceable in phase 04.
3. **Before phase 04:** ask Moyasar in writing about (a) foreign-issued cards, (b) recurring mada and international cards, (c) fees, (d) multi-currency eligibility, (e) subscription activation.

**Tax and legal points that need an adviser**

- VAT on sales to foreign customers: by our reading of the ZATCA guideline, services to business customers outside the GCC are usually not charged 15% (zero-rated or outside Saudi VAT), but there are exceptions, and electronic services follow their own place-of-supply rule [S49]. GCC customers are treated separately. An adviser must confirm.
- Buyer-country tax: for example, a non-EU seller of digital services to EU consumers registers in the non-Union One Stop Shop [S72]. Business-to-business rules differ by country. Not checked for other countries.
- Withholding tax: foreign customers may withhold on payments to us. Also, our own payments to foreign software suppliers may carry Saudi withholding tax [S73].
- ZATCA e-invoicing duty and wave for the selling company [S51].
- Merchant-of-record use by a Saudi company: how to invoice Paddle and treat VAT.

## 8. SWOT

| Strengths | Weaknesses |
|---|---|
| Arabic and English from day one | New brand, no customers, no references |
| PMO view joined with partner and product records | Very large scope built before customer test |
| Price per organisation, SAR, VAT invoice | Team, budget and date not decided |
| No AI cost for us | Own AI key adds setup steps |
| **Opportunities** | **Threats** |
| Project Online retirement [S12] | Global tools adding Arabic [S22] |
| Several large tools still lack Arabic [S20][S21][S23] | Cheap tools with Arabic (Zoho, Arabic-first) [S11][S17][S27] |
| In-Kingdom hosting could attract regulated buyers | Local vendors already hosted in Saudi Arabia or serving the public sector [S15][S16][S19] |
| Dissatisfaction with PMO reporting [S40] | Microsoft bundle already owned by buyers |

## 9. Risks

| # | Risk | Type | Likelihood | Impact | Mitigation |
|---|---|---|---|---|---|
| R1 | Full build does not match what buyers want (A1) | Market | Medium–High | High | 8–10 interviews now; design tests; 3 pilot customers on the test site |
| R2 | Buyers need in-Kingdom hosting. Government data must stay in Saudi Arabia, and hosting financial institutions' data abroad needs central bank approval [S54]. Supabase, the preferred technology, lists no Middle East region [S57] | Legal / technical | High for government and banks | High | Owner decided on storage in Saudi Arabia (section 9.4). Phase 04 chooses the cloud and database |
| R3 | PDPL transfer rules: transfers need a permitted purpose and safeguards; no adequacy list is published [S53] | Legal | Medium | High | Legal advice; data processing agreement; Saudi standard clauses |
| R4 | AI calls send company data to a foreign AI provider | Legal / security | Medium | High | AI off by default; clear consent; allow more than one provider; adviser on PDPL |
| R5 | Own AI key is too hard, so AI is unused (A3) | Market | Medium | Medium | Setup wizard; provider guide; revisit if pilots fail |
| R6 | Stored system passwords are breached | Technical / legal | Low–Medium | Very high | Phase 04 design and phase 07 review; consider leaving out of v1 if no pilot asks |
| R7 | Scope is too large for the budget and team | Technical / financial | High | High | Build in stages; cut order in section 2 |
| R8 | Global vendors and cheap tools squeeze price | Market | High | Medium | Sell PMO depth and local service; keep prices as settings |
| R9 | Foreign payment or tax blocks sales | Financial / legal | Medium | Medium | Section 7.7 steps |
| R10 | Slow enterprise buying; 7-day trial ends early | Market | High | Medium | Pilot agreement; Platform Admin can extend (new setting) |
| R11 | Fewer than 5 paying workspaces in 6 months | Financial | Medium | High | Start a sales list before launch |

### 9.1 Check of the brief's assumptions

| # | Assumption | Verdict | Evidence |
|---|---|---|---|
| A1 | Building the full system first still gives a product people buy | **Not validated** | No interviews. The crowded market (section 4) raises the risk |
| A2 | PMOs have these problems and are not well served | **Partly supported** | 72% spend half a day or more a month collating reports; 44% dissatisfied with PMO reporting. Global survey published by a consultancy, sample size not stated [S40]. "Not well served" is not proven for Saudi Arabia |
| A3 | Customers will add their own AI key and pay the provider | **Not validated; warning signs** | Builders report friction: "API keys, billing and model setup can become friction for the rest of the company" [S37]; "for a non-programmer, that was a wall" (consumer tool) [S36]. On the other side, a blog says some enterprise buyers ask for their own key, with no survey data [S38]; another vendor blog claims objections and requests in about 25–30% of deals, figures we could not verify [S39]. In our design only the admin adds the key, which reduces the problem |
| A4 | Foreign companies accept the hosting location | **Not validated** | No evidence for or against our location, which is not chosen. Large tools offer US/EU choices [S55][S56], so foreign buyers may expect that (inference). A Saudi-only location may not suit EU buyers |
| A5 | Arabic and English matter to buyers | **Supported** (demand), weight in purchase unknown | 346 votes for Arabic on ClickUp's board, and an Arabic beta [S22]; forum requests [S24][S30] |
| A6 | Per-workspace plans with paid add-ons are acceptable | **Partly supported** | Flat plans with limits exist (Basecamp, ProofHub, Fareeqy) [S8][S14][S17]. Enterprise PMO buyers' view not tested. Per-user pricing is the norm in PPM |
| A7 | Moyasar and SAR are enough for first customers | **Partly supported** | Fine for Saudi card payers [S61][S64]. Foreign acceptance not confirmed; large buyers may want bank transfer (assumption) |

### 9.2 Changes to the brief that came from this research

CR-001 was merged on 2027-01-02. It covers the PMO and workspace structure, two plan families, data stored in Saudi Arabia, Excel import, bank transfer, Paddle later, custom MCP servers later and the features in section 2.1.

Still to know: Arabic and English from day one is a strength, but not a unique one. Managed Supabase has no Middle East region [S57], so phase 04 must choose another way to host.

### 9.3 Interview questions (owner can use; aim for 8–10 PMO leaders and heads of organisations)

1. How do you collect project status today? How long did the last management report take?
2. What was the last late project you found out about too late? Why?
3. Which tools do you pay for now, for how many people, and what do you pay?
4. Have you tried to replace them? What stopped you?
5. Do your users need Arabic screens, Arabic reports, or both?
6. Do you work with partners or vendors per product? Where is that information?
7. Where must your data be stored? Who approves a new cloud tool, and how long does it take?
8. Do you have an account with an AI provider? Who could create and pay for an API key?
9. Show the price table: which plan would you choose? What feels too expensive, and what is suspiciously cheap?
10. How would you pay: card, bank transfer, purchase order? Monthly or yearly?
11. Would you join a free pilot and use your real work for 4 weeks?
12. For a PMO: how many organisations or teams do you follow, and would you pay for all of them? For an organisation: what would you not want a PMO to see?

**Go signal (proposed):** at least 5 of 10 describe the problem without prompting, and at least 3 agree to pilot.

### 9.4 Data stored in Saudi Arabia (owner decision, 2027-01-01)

The owner decided that customer data is stored in Saudi Arabia. Phase 04 must choose how.

| Point | Finding |
|---|---|
| Managed Supabase | Not possible in the Kingdom: no Middle East region [S57]. Self-hosting it on a Saudi cloud, or another database, must be compared in phase 04 |
| Saudi cloud regions reported live | Google Cloud (Dammam), Oracle (Riyadh, Jeddah), Alibaba and Tencent (Riyadh) [S74][S75] |
| Reported as announced, opening not confirmed | Microsoft Azure and AWS [S74][S75] |
| AI | Storing data in the Kingdom does not keep AI requests there. When a customer uses a foreign AI provider, the text sent to it leaves the Kingdom |
| AI models inside the Kingdom | One article reports Oracle Riyadh offers Cohere and Llama models, and that Gemini models are not listed for Dammam [S74]. Check with the providers in phase 04 |

S74 and S75 are third-party articles, so confirm them with each provider. Location alone does not qualify us to sell to government; other rules apply and need an adviser.

AI scope (owner, 2027-01-01): AI is used only inside the platform and for its reports. Custom MCP servers come in a later version.

Proposed AI rule: AI is off until the Workspace Admin turns it on, and the screen says where the data goes.

## 10. Unique value proposition

**For PMOs and organisations in Saudi Arabia and the region that work with partners and products, NEXQORA is one Arabic and English platform. Each organisation has its own workspace, and a PMO sees the progress of all its workspaces in one page. It is priced in riyals, with AI that runs on the customer's own key.**

Each part must be proven in pilots. "Data stored in Saudi Arabia" can be added once phase 04 confirms how.

## 11. Recommendation

**Go / Pivot / No-go: GO, with conditions.**

Why: a clear PMO problem (global survey evidence), a Saudi market that is small but reachable (estimate), and a gap in large tools for Arabic and partner records. Why not a strong Go: no interviews, crowded market, and the hosting solution is not chosen yet.

Conditions:
1. Do 8–10 interviews during phase 03, before design starts in phase 04.
2. Choose the Saudi hosting solution in phase 04 (section 9.4).
3. Get Moyasar's written answers (section 7.7).
4. Find 3 pilot customers for the private test site.

Proposed v1 scope (Must-haves):
- Workspaces, users, roles, Microsoft/Google sign-in, authenticator app, landing page with interest form.
- PMO page, linking and invitations, user limits, dashboards, reports, Excel import and export, automatic weekly report.
- Templates, phases, Gantt, Kanban, roadmap, dependencies, baseline, automatic health.
- Workload, risks, issue log, simple budget, custom fields, automations, audit log.
- Partner and product records, documents, meetings.
- AI with own key, with setup wizard.
- Plans, add-ons, trial, Moyasar, ZATCA invoices, Platform Admin settings, support and help.
- Arabic and English, responsive web. Microsoft 365 integration.
- Should-haves (still planned, cut first if needed): other integrations, API, webhooks, Hijri dates, sample data.

## 12. Sources

All accessed **2027-01-01**. The web tool sometimes served stored copies from earlier dates. "Snippet only" would mean we saw a search result but did not open the page; all items below were opened.

Vendor and product pages
- S1 monday.com pricing: https://monday.com/pricing
- S2 Asana pricing: https://asana.com/pricing
- S3 Smartsheet pricing (first part of page read): https://www.smartsheet.com/pricing
- S4 ClickUp pricing: https://clickup.com/pricing
- S5 Wrike pricing: https://www.wrike.com/price/
- S6 Jira pricing: https://www.atlassian.com/software/jira/pricing
- S7 Microsoft Planner pricing: https://www.microsoft.com/en-us/microsoft-365/planner/microsoft-planner-plans-and-pricing
- S8 Basecamp pricing: https://basecamp.com/pricing
- S9 Celoxis pricing: https://www.celoxis.com/pricing
- S10 OpenProject pricing: https://www.openproject.org/pricing/?currency=USD
- S11 Zoho Projects pricing on Capterra: https://www.capterra.com/p/169455/Zoho-Projects/pricing/
- S12 Microsoft, Project Online retirement (date only read): https://techcommunity.microsoft.com/blog/plannerblog/microsoft-project-online-is-retiring-what-you-need-to-know/4450558
- S13 ProjectManager pricing: https://projectmanager.com/pricing
- S14 ProofHub pricing: https://www.proofhub.com/pricing
- S15 P+ product page: https://masterteam.sa/en/products/pplus/
- S16 PMWeb SaaS in Saudi Arabia (reseller page, 2024): https://cmcs.co/pmweb-now-available-as-saas-on-google-cloud-in-saudi-arabia/
- S17 Fareeqy listing: https://toolradar.com/tools/fareeqy
- S18 Artala listing: https://www.capterra.com/p/10049615/Artala/
- S19 Nawat listing: https://www.capterra.ae/software/1110181/Nawat

Arabic support and user voices
- S20 monday languages: https://support.monday.com/hc/en-us/articles/360003503760-Available-languages-for-monday-com
- S21 Asana languages: https://help.asana.com/s/article/display-settings?language=en_US
- S22 ClickUp Arabic request board: https://feedback.clickup.com/languages/p/arabic
- S23 Atlassian ticket I18N-4554 (created 15 December 2025): https://jira.atlassian.com/browse/I18N-4554
- S24 Asana forum RTL post: https://forum.asana.com/t/support-right-to-left-rtl-text-and-improve-how-mixed-arabic-english-text-is-displayed/1085938
- S25 Smartsheet community, archived: https://community.smartsheet.com/discussion/16176/arabic-language
- S26 Project Online languages: https://learn.microsoft.com/en-us/ProjectOnline/supported-languages-for-project-online
- S27 Zoho blog tag (title and date, 13 May 2021): https://zoho.com/blog/tag/rtl-support
- S28 Zoho hosted in Saudi Arabia: https://www.zoho.com/en-sa/hosted-in-saudi-arabia.html
- S29 Celoxis Arabic announcement: https://es.celoxis.com/article/celoxis-now-available-in-arabic
- S30 monday community RTL request (29 September 2025): https://community.monday.com/t/feature-request-better-support-for-rtl-languages/120487
- S34 Rock blog on monday pricing (a competitor): https://www.rock.so/blog/monday-pricing
- S35 monday reviews, Capterra: https://capterra.com/p/147657/monday-com/reviews/?page=2
- S36 Developer post on API key friction (May, year not shown): https://dev.to/dimagious/the-first-30-seconds-why-my-ai-extension-lost-users-before-the-ai-even-ran-2inb
- S37 Product Hunt discussion on managed AI (date shown only as "5mo ago"): https://www.producthunt.com/p/intrascope-app/we-re-adding-managed-ai-usage-to-intrascope-here-s-why
- S38 Essay on own-key demand (14 May 2026): https://tianpan.co/blog/2026/05/14/byok-ai-features-sales-driven-rearchitecture
- S39 Vendor blog on own-key objections (31 May 2026): https://saasdash.ai/blog/ai-native-saas-bring-your-own-key-objection

Market, statistics, law and tax
- S40 Wellingtone State of Project Management 2026, press release (16 March 2026): https://pmworldlibrary.net/wp-content/uploads/2026/03/260316-Wellingtone-state-of-PM-2026-press-release.pdf
- S43 GASTAT Business Demography 2025: https://www.stats.gov.sa/documents/20117/2435267/Business+Demography+2025+EN.pdf/a9dd6eaf-6542-884d-f396-9ff8cbdf5619?t=1795943307060
- S44 Arab News, Monsha'at counts (22 August 2023): https://www.arabnews.pk/node/2359446
- S45 Summary of GASTAT Structural Business Statistics 2025: https://www.qoyod.com/wp-content/uploads/2026/11/qoyod-saudi-structural-business-statistics-en-v2.pdf
- S46 MarketsandMarkets PPM report page: https://www.marketsandmarkets.com/Market-Reports/project-portfolio-management-software-market-225932595.html
- S47 Mordor Intelligence PPM report page: https://www.mordorintelligence.com/industry-reports/project-portfolio-management-market
- S48 Bonafide Research Saudi PPM page: https://www.bonafideresearch.com/product/2609001009/saudi-arabia-project-portfolio-management-market
- S49 ZATCA guideline, services to non-GCC residents: https://zatca.gov.sa/en/HelpCenter/guidelines/Documents/Guideline-On-Supplies-of-Services-to-Non-GCC-Residents-under-VAT-Provisions.pdf
- S51 ZATCA wave 25 news (24 July 2026): https://zatca.gov.sa/en/MediaCenter/News/Pages/Wave25-E-invoicing.aspx
- S52 US trade.gov note on Saudi data transfer enforcement (August 2025): https://www.trade.gov/market-intelligence/saudi-arabia-ict-cross-border-data-transfer-rules-now-under-enforcement
- S53 King & Spalding on PDPL transfers (17 November 2025): https://www.kslaw.com/insights/articles/international-personal-data-transfers-under-saudi-arabias-data-protection-law
- S54 Morgan Lewis on Saudi cloud data residency (27 March 2026): https://www.morganlewis.com/ru/blogs/sourcingatmorganlewis/2026/03/saudi-arabia-cloud-compliance-part-1-data-residency-and-contractual-expectations
- S55 monday data residency: https://support.monday.com/hc/en-us/articles/4404392703250-Data-residency
- S56 Atlassian data residency: https://support.atlassian.com/security-and-access-policies/docs/understand-data-residency/
- S57 Supabase regions: https://supabase.com/docs/guides/platform/regions.md
- S60 SAMA, peg 3.75: https://sama.gov.sa/en-US/MediaCenter/News/Pages/news-557.aspx

Hosting
- S74 Aadhib, AI models by Saudi cloud region (third party, 9 December 2026): https://aadhib.ai/blog/saudi-cloud-regions-for-ai
- S75 Alskyline, Saudi cloud regions (third party, updated 31 December 2026): https://alskyline.com/kb/cloud-regions-saudi-arabia-2026-guide

Payments
- S61 Moyasar home: https://moyasar.com/en/
- S62 Moyasar FAQ: https://www.moyasar.com/en/resources/faqs
- S63 Moyasar multi-currency: https://docs.moyasar.com/docs/guides/multi-currency/introduction.md
- S64 Moyasar subscriptions: https://docs.moyasar.com/docs/guides/subscriptions/overview.md
- S65 Paddle, unsupported countries: https://paddle.com/help/start/intro-to-paddle/which-countries-are-supported-by-paddle
- S66 Paddle, sell-to countries: https://developer.paddle.com/concepts/sell/supported-countries-locales
- S67 Paddle pricing: https://www.paddle.com/pricing
- S68 Lemon Squeezy countries: https://docs.lemonsqueezy.com/help/getting-started/supported-countries
- S69 Stripe availability: https://stripe.com/global
- S76 Stripe, account in another country: https://support.stripe.com/questions/requirements-to-open-a-stripe-account-in-another-country
- S77 Stripe UAE pricing: https://stripe.com/ae/pricing
- S70 Tap Saudi page: https://www.tap.company/en-sa
- S71 Third-party gateway fee article: https://startupik.com/saudi-payment-gateway-fees-startups-2026/
- S72 EU One Stop Shop: https://europa.eu/youreurope/business/finance-and-tax/vat/one-stop-shop/index_en.htm
- S73 ZATCA software payments withholding guideline: https://www.zatca.gov.sa/en/HelpCenter/guidelines/Documents/guidelines%20for%20Taxation%20of%20Software%20Payments%20in%20the%20context%20of%20domestic%20Income%20Tax%20Law%20%20En.pdf

Could not be read: Monsha'at Q2 2025 report (site rules unreadable); one Paddle help address (error; S65 used instead); GASTAT files could not be downloaded directly; ProjectManager and Zoho official price amounts were not in the page text; Moyasar, Tap, P+, PMWeb and HyperPay publish no complete price list that we found (HyperPay seen only in search and S71).

## 13. Open questions

Answered by the owner (2027-01-01 and 2027-01-02): prices, yearly discount, bank transfer, Paddle later, private companies first, Saudi data storage, Excel import and export, features, AI scope, custom MCP servers later.

| # | Question | Suggested answer | When |
|---|---|---|---|
| 1 | Does a user who can only view count as a paid user? | No, view-only users are free. Celoxis lists read-only users as free [S9] and Wrike lists free viewers [S5] | Phase 03 |
| 2 | Add sample data in a trial, and let the Platform Admin extend a trial? | Yes to both | Phase 03 |
| 3 | Can you do 8–10 interviews and name 3 possible pilots? | Yes, during phase 03 | Phase 03 |
| 4 | Can Moyasar take foreign cards and repeat payments, and at what fee? | Ask Moyasar in writing | Before phase 04 |
| 5 | Who gives tax and legal advice (VAT abroad, PDPL, AI data)? | Choose an adviser | Before phase 04 ends |
