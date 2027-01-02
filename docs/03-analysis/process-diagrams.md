# Process Diagrams — NEXQORA

| Version | Date | Author | Status |
|---|---|---|---|
| 1.0 | 2027-01-02 | business-analyst | In review |

Each box group is one person or system. Rule numbers point to the [BRD](BRD.md). "As-is" shows how we think companies work today. It is an assumption, because no customer was interviewed yet. Processes that exist only because of NEXQORA (P-02 to P-04, P-07, P-08) have no as-is.

## P-01 Follow progress — As-is

```mermaid
flowchart TD
  subgraph PMO
    A([Report is needed]) --> B[Ask every team by email and chat]
    E[Copy answers into slides] --> F[Long meeting with all teams]
    F --> G{Clear?}
    G -- No --> B
    G -- Yes --> H([Report sent, data is already old])
  end
  subgraph Team
    B --> C[Search in files and chats]
    C --> D[Write an answer]
    D --> E
  end
```

## P-01 Follow progress — To-be

```mermaid
flowchart TD
  subgraph Workspace
    A([Member finishes a task]) --> B[Update the task]
  end
  subgraph System
    B --> C[Calculate progress, days late and health. RULE-059 to 063]
    C --> D{Is this item tracked? RULE-028}
    D -- No --> E([Seen only in the workspace])
    D -- Yes --> F[Update the PMO page]
  end
  subgraph PMO
    F --> G{Red or amber?}
    G -- No --> H([No meeting needed])
    G -- Yes --> I[Read the hint and contact the admin]
  end
```

| Step | Actor | Description | Rule / EC | Time |
|---|---|---|---|---|
| 1 | Member | Updates own task | RULE-019 | – |
| 2 | System | Calculates | RULE-059 to 063 | 5 seconds or less (FR-068) |
| 3 | PMO | Sees red items first. Cannot change data | RULE-027, 029 | – |

## P-02 Start a new customer — To-be

```mermaid
flowchart TD
  subgraph Visitor
    A([Sends the interest form]) --> A2{Agrees to the privacy notice? RULE-115}
    A2 -- No --> A
  end
  subgraph Platform_Admin["Platform Admin"]
    A2 -- Yes --> B{Good customer?}
    B -- No --> X([Rejected])
    B -- Yes --> C[Invite the first user]
  end
  subgraph First_user["First user"]
    C --> D[Open the link and sign in]
    D --> E{Link and email right? RULE-005}
    E -- No --> C
    E -- Yes --> F{PMO or Product based? RULE-003}
  end
  subgraph System
    F -- PMO --> G[Open the PMO page]
    F -- Product based --> H[Create a workspace with an ID]
    G --> T([Trial starts, 7 days. RULE-096])
    H --> T
  end
```

## P-03 Invite an existing workspace to a PMO — To-be

```mermaid
flowchart TD
  subgraph PMO
    A([Enter the ID, user limit and tracking]) --> B[Send]
    N([PMO is told])
  end
  subgraph System
    B --> C[Same answer for every ID. RULE-025]
    C --> D{Does the ID exist?}
    D -- No --> Z([Nothing happens])
    I{Free place, enough users, no other PMO? RULE-026, 031}
    K[Cancel the own plan, no money back. RULE-085]
    K --> L([Linked, the PMO plan applies])
  end
  subgraph Workspace_Admin["Workspace Admin"]
    D -- Yes --> E[Read all details and warnings. RULE-024]
    E --> F{Accept within 14 days?}
    F -- No --> N
    F -- Yes --> I
    I -- No --> J[See the reason. EC-016, EC-017]
    J --> N
    I -- Yes --> K
  end
```

## P-04 Remove a workspace from a PMO — To-be

```mermaid
flowchart TD
  subgraph PMO
    A([Remove the workspace]) --> B[Type its name to confirm]
  end
  subgraph System
    B --> C[End PMO access, free the place, lock the workspace. RULE-033]
    C --> D[Tell the Workspace Admin the last date]
    H{30 days over?}
    H -- Yes --> P{Paid at the last moment? EC-063}
    P -- No --> X([Delete all data])
    O([Workspace open again, with all data])
    P -- Yes --> O
  end
  subgraph Workspace_Admin["Workspace Admin"]
    D --> E{What next?}
    E -- Export --> F[Export all data, without secrets]
    F --> H
    E -- Buy an own plan --> O
    E -- Nothing --> H
    H -- No --> E
  end
```

## P-05 Close a phase — As-is

```mermaid
flowchart TD
  subgraph Team
    A([Work seems finished]) --> B[Send documents by email]
    B --> C[Ask the manager in chat]
  end
  subgraph Manager
    C --> D{Answer?}
    D -- No answer --> C
    D -- Yes --> E([Phase is closed, without a clear record])
  end
```

## P-05 Close a phase — To-be

```mermaid
flowchart TD
  subgraph Owner
    A([Ask to close]) 
    F[Finish what is missing] --> A
  end
  subgraph System
    A --> B{Sub-phases, tasks and documents ready? RULE-057}
    B -- No --> C[Name what is missing]
    C --> F
    B -- Yes --> D{Approval needed in the template?}
    D -- No --> G([Completed])
  end
  subgraph Approver
    D -- Yes --> H{Same person as the owner? RULE-058}
    H -- Yes --> I[Another approver is needed]
    I --> J
    H -- No --> J{Approve?}
    J -- No, with reason --> F
    J -- Yes --> G
  end
```

## P-06 Partner document — As-is

```mermaid
flowchart TD
  subgraph Team
    A([New document from a partner]) --> B[Save it in the partner folder]
    B --> C[Copy it to the product folder]
    C --> D{New version later?}
    D -- Yes --> E[Update only one copy]
    E --> F([Two different files])
    D -- No --> G([Two copies])
  end
```

## P-06 Partner document — To-be

```mermaid
flowchart TD
  subgraph Member
    A([Upload under partner and product]) 
  end
  subgraph System
    A --> B{Size, type and storage right? RULE-045, 046}
    B -- No --> X([Refused with the reason])
    B -- Yes --> C{Virus?}
    C -- Yes --> Y([Blocked, admin is told. EC-030])
    C -- No --> D[Save one file with a version. RULE-044]
    D --> E[Show it under the partner]
    D --> F[Show it in the partner's section of the product page. RULE-042]
    F --> G{Can the user see this partner? RULE-043}
    G -- No --> H([Section is not shown])
    G -- Yes --> I([Same file, same versions])
  end
```

## P-07 Buy a plan — To-be

```mermaid
flowchart TD
  subgraph Customer
    A([Choose plan, period and add-ons]) --> B[See price, VAT and total. RULE-099]
    B --> C{How to pay?}
    C -- Card, mada, Apple Pay --> D[Pay]
    C -- Bank transfer --> E[Get an invoice and transfer]
  end
  subgraph Moyasar
    D --> F{Result?}
  end
  subgraph Platform_Admin["Platform Admin"]
    E --> G{Full amount arrived? RULE-101}
    G -- Not yet --> W([Plan has not started])
  end
  subgraph System
    F -- Refused --> R[Show the reason]
    R --> C
    F -- No answer --> Q[Payment is being checked. EC-048]
    Q --> F
    F -- Paid --> S[Start the plan now. RULE-093]
    G -- Yes, marked as paid --> S
    S --> T[Send the tax invoice by ZATCA. RULE-100]
    T --> U([Customer works])
  end
```

## P-08 Plan or trial ends — To-be

```mermaid
flowchart TD
  subgraph System
    A([7, 3 and 1 days before the end]) --> B[Send a warning]
    B --> C{Paid before the end?}
    C -- Yes --> D([Continues])
    C -- No --> E[Lock at once, no grace period. RULE-087]
    E --> F{Is it a PMO?}
    F -- Yes --> G[Lock its workspaces too. RULE-088]
    F -- No --> H[Keep the data for 30 days]
    G --> H
    J{Paid within 30 days?}
    J -- No --> K[Last payment check. EC-063]
    K --> L([Delete the data, keep invoices])
    J -- Yes --> M([Open everything, new period starts])
  end
  subgraph Admin
    H --> I[Login works, only the plan page opens. Admins of a PMO's workspaces can also export]
    I --> J
  end
```

## P-09 Meeting and actions — As-is

```mermaid
flowchart TD
  subgraph Team
    A([Meeting]) --> B[Notes in a private file]
    B --> C[Email with minutes, sometimes]
    C --> D{Does someone follow the actions?}
    D -- No --> E([Forgotten until the next meeting])
    D -- Yes --> F([Asked by phone and chat])
  end
```

## P-09 Meeting and actions — To-be

```mermaid
flowchart TD
  subgraph Writer
    A([Meeting notes]) --> B{Use AI?}
    B -- No --> C[Write the minutes]
    D[Check and correct]
    C --> E
    D --> E{Every action has an owner and date? RULE-077}
    E -- No --> C
    E -- Yes --> F[Publish. RULE-078]
  end
  subgraph AI
    B -- Yes --> G[Draft minutes and actions. RULE-081]
    G --> D
  end
  subgraph System
    F --> H[Show the action in My tasks]
    H --> I[Remind before the date. RULE-104]
  end
  subgraph Action_owner["Action owner"]
    I --> J([Sets Done, also seen in the meeting])
  end
```

## P-10 Show a saved password — To-be

```mermaid
flowchart TD
  subgraph User
    A([Open credentials]) 
    P[Press the eye icon]
  end
  subgraph System
    A --> B{Can see the record and has Show passwords? RULE-049}
    B -- No --> C([Only dots, no eye icon])
    B -- Yes --> D[Show the eye icon]
    D --> P
    P --> E[Write the log entry first. RULE-050]
    E --> F[Show the value for 30 seconds]
    F --> G{20 or more in 10 minutes? EC-033}
    G -- Yes --> H([Workspace Admin is notified])
    G -- No --> I([Hidden again])
  end
```
