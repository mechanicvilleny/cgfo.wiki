# Budget Transfer Flow

**Chapter:** Budget
**Last Revised:** 10/19/2026
**Maintained By:** Finance Department

## Overview

This page shows how a budget transfer moves from the person who submits it to the Finance Team, who acts at each step, and the check the budget system makes along the way. A budget transfer moves money from one budget line (the **From** line) to another (the **To** line) within the adopted budget.

A transfer is always in one of five statuses: **Draft**, **Submitted**, **Approved**, **Finalized** or **Rejected**.

## The Happy Path

The normal case: a user submits, their commissioner approves, and the Finance Team finalizes. Nothing is rejected, and no commissioner is submitting their own transfer.

```mermaid
flowchart LR
  A["<b>1 · User</b><br/>Creates and submits the transfer.<br/>The app confirms the funds are<br/>available, then sends it on."] -->|SUBMITTED| B["<b>2 · Commissioner</b><br/>Reviews and approves.<br/>Sees it in the waiting list<br/>on their Home page."]
  B -->|APPROVED| C["<b>3 · Finance Team</b><br/>Reviews and finalizes.<br/>Signs the PDF. Included<br/>in the Excel export."]
  C -->|FINALIZED| D(["Done"])
```

## The Full Process

The full process adds the funds check, rejections, and what happens when a commissioner or a Finance Team member submits the transfer.

```mermaid
flowchart TD
  subgraph USER["User: whoever submits, including deputy commissioners"]
    A["Create transfer<br/>(saved as Draft)"] --> B["Submit"]
    B --> C{"Funds<br/>available?"}
    C -- No --> X["Blocked. Lower the amount or pick<br/>another From line, then submit again"]
    X --> B
  end
  C -- Yes --> S(["SUBMITTED"])
  S --> D{"Submitted by a Commissioner<br/>or Finance Team?"}
  D -- "Yes: auto-approved" --> AP
  D -- No --> E
  subgraph COMM["Commissioner: the submitter's commissioner"]
    E["Commissioner reviews<br/>(waiting list on Home)"]
  end
  E -- Approve --> AP(["APPROVED"])
  E -- Reject --> R(["REJECTED<br/>Final. Submitter starts a new<br/>transfer if one is still needed"])
  subgraph FIN["Finance Team: System Admin can act here too"]
    F["Finance reviews<br/>and signs the PDF"]
  end
  AP --> F
  F -- Reject --> R
  F -- Finalize --> Z(["FINALIZED<br/>Included in the Finance Team's Excel export"])
```

**Auto-approval:** when a Commissioner submits a transfer, it is approved at submission, and the commissioner is recorded as both the submitter and the approver. When a Finance Team member submits, the commissioner step is skipped.

## What Each Status Means

| Status | Set by | Waiting on |
|---|---|---|
| **Draft** | The user who creates it | The submitter |
| **Submitted** | The user who submits | Their commissioner |
| **Approved** | The commissioner | Finance Team |
| **Finalized** | Finance Team | Nobody. Done. |
| **Rejected** | Commissioner or Finance Team | Nobody. Final. |

A rejected transfer is final. If the transfer is still needed, the submitter starts a new one.

## How the Funds Check Works

When a user submits a transfer, the budget system compares the transfer amount with what is still available on the **From** line:

- The **Revised** budget (or the **Original** budget if there is no Revised amount),
- **minus** year-to-date spending,
- **minus** money already leaving that line this month on other Submitted, Approved or Finalized transfers. A Finalized transfer is not in the accounting system until the Finance Team re-keys it, so the budget system counts it itself.

If the transfer amount is more than what is available, the transfer is blocked and stays a Draft. The submitter lowers the amount or picks another From line, then submits again. A transfer that passes is marked Submitted and goes on to the next step.

## Who Can Delete a Transfer

- **The submitter** can delete their own transfer until it is Finalized.
- **The commissioner** can delete their department's transfers until they are Finalized.
- **Once Finalized,** only the Finance Team (and System Admin) can delete it.
