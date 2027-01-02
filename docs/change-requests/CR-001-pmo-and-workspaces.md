# Change Request CR-001 — PMO and workspace structure

| Field | Value |
|---|---|
| Raised by | Moaaz (owner) |
| Raised in phase | 02 |
| Date | 2027-01-02 |
| Affects approved phase(s) | 01 |
| Priority | Critical |
| Status | Proposed |

## 1. What is wrong or missing
The approved Idea Brief says one workspace is one organisation with many projects. The owner described a different structure: a workspace has no projects inside, and a PMO follows many linked workspaces.

## 2. Why it matters (evidence)
It changes who uses the product, permissions, plans, payment and the data model. Phase 02 prices and all later phases depend on it. Source: owner's messages on 2027-01-02.

## 3. Proposed change
All changes are in `docs/01-idea/idea-brief.md`.

| # | Section | Current | Proposed | Owner's position |
|---|---|---|---|---|
| 1 | 4 | Workspace with many projects | Workspace = one organisation, no projects inside, with a unique ID | Decided |
| 2 | 4 | PMO manager is a user inside a workspace | PMO creates and links workspaces; view and reports only; invited workspaces must accept | Decided |
| 3 | 4 | Workspace permissions plus a role per project | Permissions per user; sub admins | Decided |
| 4 | 4 | First user invited by the Platform Admin | Same, and the user chooses PMO or Product based at first login | Decided |
| 5 | 8 | Not stated | Partners cannot log in | Decided |
| 6 | 6 | Plans per workspace with users and projects | PMO plans (workspaces and users) and workspace plans (users). The PMO also pays for invited workspaces | Decided |
| 7 | 9 | Hosting location decided in phase 04 | Data stored in Saudi Arabia | Decided |
| 8 | 4 | Export only | Excel import and export | Decided |
| 9 | 4 | AI across projects | AI inside the platform and for its reports only | Decided |
| 10 | 4, 8 | Custom MCP servers in v1 | Later version | Suggested, owner agreed 2027-01-02 |
| 11 | 4 | Not stated | Baseline, automatic health, issue log, custom fields, simple automations | Suggested, owner agreed 2027-01-02 |
| 12 | 6 | Moyasar only | Also bank transfer; Paddle later for customers abroad | Suggested, owner agreed 2027-01-02 |
| 13 | 4 | Project requests with approval, programs | Removed, because there are no projects | Follows from 1 |
| 14 | 7 | KPI: at least 3 active projects | KPI: at least 1 product and 10 tasks | Suggested, owner agreed 2027-01-02 |
| 15 | 4 | Not stated | The PMO adds only Workspace Admins, and sets and changes a user limit per workspace | Decided |
| 16 | 4 | Products and partners shared across the workspace | Partner products are chosen from the product list; phases and delivery only under a partner | Decided |
| 17 | 4 | Not stated | Partner documents appear automatically in the product's documents page, in a section per partner | Decided |
| 18 | 4 | Not stated | List of workspace sections, from the owner's diagram | Decided |
| 19 | 4 | Not stated | Our Credentials holds URLs and IP addresses; usernames and passwords stay with services and partner products | Decided |
| 20 | 4 | Not stated | Separate login address for the Platform Admin, with an authenticator code and a block on repeated wrong attempts | Decided |
| 21 | 4 | Not stated | Partner sections in product documents follow partner permission; a user limit cannot go below current users | Decided |

## 4. Impact
| Area | Impact |
|---|---|
| Requirements / stories / tests | None yet; phase 03 starts from the new structure |
| Design / API / data model | None yet; phase 04 must design PMO-to-workspace links and data separation |
| Code already written | None |
| Schedule / cost | Phase 02 prices must be redone: no project limits, new PMO plans |

## 5. Affected IDs
BR/FR/RULE/EC/US/TC/API/ADR: none exist yet.

## 6. Decision (owner)
Merging this CR PR = approval of all rows. Gate file(s) `revision:` bumped: `gates/01-idea.approved` to 2.
