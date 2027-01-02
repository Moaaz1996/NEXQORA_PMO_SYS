# Impact Analysis — NEXQORA

| Version | Date | Author | Status |
|---|---|---|---|
| 0.1 | 2027-01-02 | business-analyst | First draft |
| 1.0 | 2027-01-02 | business-analyst | In review |

NEXQORA is a new product, so there is no old system to replace. "Impact" means what it changes for customers, and what the owner must be ready for.

## 1. Impact summary

| Area | Impact | Level | Notes / actions |
|---|---|---|---|
| End users | Teams must update their work in one new place instead of files and chat | H | Excel import, sample data, My tasks, short help. If teams do not update, the PMO page is empty of value |
| PMO | Status meetings can be replaced by one page | H | Agree with each workspace what is tracked (RULE-028) |
| Workspace Admins | They see exactly what the PMO can see, and can refuse | M | Clear acceptance screen (FR-022) |
| Operations / support | The owner must answer support, mark bank transfers, watch failed invoices and payments | H | Team and support hours are not decided (BRD question 13) |
| Business processes | Invitation instead of sign-up, so a person must invite each customer | M | Interest list with one-click invitation (FR-121) |
| Data | New personal data: users, partner contacts, meeting attendees. Very sensitive: saved passwords | H | RULE-048 to 052, RULE-112 to 114 |
| Data migration | No migration by us. Customers import from Excel and Jira | M | FR-081, FR-100 |
| Integrations / third parties | Depends on Moyasar, ZATCA, Microsoft, Google, email and AI providers | H | Replaceable parts (NFR-017). Ask Moyasar before phase 04 |
| Legal / compliance / privacy | PDPL, VAT, e-invoicing, contracts and refund policy | H | Choose an adviser before the end of phase 04 |
| Security | One mistake in separation would show one customer's data to another | H | NFR-006, NFR-007, phase 07, external test |
| Cost to build | Full scope in one release, 131 functions | H | Stages and cut order in PRD section 10 |
| Cost to run | Hosting in Saudi Arabia, storage, email, payment fees | M | N/A in SAR: prices are checked in phase 04. Storage limit (RULE-046) and customer's AI key keep it low |
| Training / change | Users of Excel need simple steps in Arabic | M | Help articles and guided first steps |

## 2. Risk register
Scale 1–5. Score = probability × impact. Values are our judgement, not measured. Market risks are in Research section 9.

| ID | Risk | Probability | Impact | Score | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | The full product is built before any customer test, and does not fit | 4 | 5 | 20 | Interviews during phase 03, 3 pilots on the test site | Moaaz |
| R-02 | Scope is too large for the budget and team | 4 | 4 | 16 | Stages, cut order, no new features without a change request | Moaaz |
| R-03 | One customer sees another customer's data | 2 | 5 | 10 | NFR-007, two checks, external test | Developer, security reviewer |
| R-04 | Saved passwords are stolen | 2 | 5 | 10 | RULE-049 to 051, own encryption key, alerts | Solution architect |
| R-05 | Workspace Admins refuse the link, because they fear control and cannot leave later | 4 | 4 | 16 | The acceptance screen says it clearly. Never documents or minutes. Test in interviews | Moaaz |
| R-06 | AI sends customer data abroad without clear agreement | 3 | 4 | 12 | Off at the start, notice, adviser | Moaaz, adviser |
| R-07 | Moyasar cannot take repeat or foreign payments | 3 | 3 | 9 | Ask now, bank transfer, Paddle later | Moaaz |
| R-08 | An error in VAT or e-invoicing | 2 | 4 | 8 | Adviser, ZATCA test environment | Moaaz, adviser |
| R-09 | A PMO does not pay, and many workspaces are locked together | 2 | 5 | 10 | RULE-088: warnings 7, 3 and 1 days before, export, own plan possible | Platform Admin |
| R-10 | Customer data is deleted too early | 2 | 5 | 10 | Two warnings before deletion, a last payment check (EC-063), deletion record | Developer |
| R-11 | The permission system is too hard for admins | 3 | 3 | 9 | Ready sets (for example "Partner manager"), "View as user" check in phase 04 design | Solution architect |
| R-12 | PDPL rules change before launch | 3 | 3 | 9 | Check in phase 04 and before launch | Moaaz, adviser |
| R-13 | A late bank transfer or failed card locks a paying customer, because there is no grace period | 3 | 4 | 12 | Invoice 14 days before, card tried 24 hours before, warnings (EC-061) | Platform Admin |
| R-14 | A customer learns that NEXQORA viewed its workspace and was not told | 2 | 5 | 10 | The owner decided not to inform customers. View only, secrets hidden, own log. Adviser checks RULE-111 against the PDPL before launch | Moaaz, adviser |
| R-15 | The glass style makes text hard to read or pages slow | 3 | 3 | 9 | Limits in PRD section 7, NFR-002, NFR-011, checked in phases 04 and 08 | Solution architect |

## 3. Dependencies & assumptions
See BRD sections 8 and 10.

## 4. Open questions
See BRD section 12.
