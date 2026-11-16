# Requisitions and Purchase Orders

**Chapter:** Procurement
**Effective Date:** 11/12/2026
**Last Revised:** 11/16/2026
**Maintained By:** Finance Department

## Overview

Any City purchase of $500 or more starts with a **Requisition** in the City's finance system, **[MMFS → Requisitions](https://int.mmfs.online/requisitions)**, before anything is ordered from a vendor. The system checks the budget, routes the requisition to your commissioner (and to Finance when required) and, once approved, issues a **Purchase Order (PO)**. The same requisition then carries the invoice, your confirmation that the goods arrived, and Finance's payment record.

The system follows the City's purchasing procedure, **R·A·P·R·A·P**:

| Step | What it means | In MMFS |
|---|---|---|
| **R** Requisition | A requisition is submitted. | New requisition, then **Submit**. |
| **A** Approve | It is approved before anyone buys. **No approval, no purchase.** | Your commissioner approves; Finance also approves at $5,000 and over. Then the PO is issued. |
| **P** Purchase | You make the purchase. | Download the PO and send it to the vendor. |
| **R** Receive | You receive what you bought. | Attach the invoice and confirm receipt. |
| **A** Approve | You approve what you received. | Your receipt confirmation is the approval (it goes back to your commissioner only if the invoice is higher than the PO). |
| **P** Payment | The vendor is paid. | Finance records the payment; the requisition is **Paid**. |

The **Purchasing procedure** link at the top of every Requisitions page opens a printable copy of this guide.

**The Cognito requisition form was retired on 11/11/2026.** Do not use old bookmarks; the old form now points here. See [Requisitions entered before 11/12/2026](#requisitions-entered-before-11122026).

## Scope

This procedure applies to all City departments and staff with purchasing authority. It covers:

- All purchases of $500 or more paid from City funds
- Goods and services from outside vendors, including credit-card purchases and standing orders (for example, auto-delivered fuel)

This procedure does not cover:

- Purchases under $500 — no Requisition required; keep receipts per department policy
- Payroll and employee reimbursements

## Signing In and Access

- Sign in to MMFS with your City login. **Requisitions** and **Vendors** are under **FINANCES** in the left menu.
- Everyone except Read-Only users can raise a requisition. You are always the requester — you cannot raise one on someone else's behalf.
- You can charge only the departments assigned to your user profile. If you cannot add a line, or the system says "Ask Finance to assign your departments," contact Finance.
- Your requisitions go to the commissioner on your user profile. If the system says "Ask Finance to assign your commissioner," contact Finance.

## Key Thresholds

| Amount (grand total) | What is required |
|---|---|
| Under $500 | No requisition. |
| $500 to $4,999.99 | Requisition; **commissioner** approval issues the PO. |
| $5,000 and over | Requisition; commissioner **and Finance** approval before the PO is issued. |
| Council approval = Yes (any amount) | Goes to Finance after the commissioner. |

**Quotes** (checked by the system when you submit, based on the grand total and purchase type):

| Purchase type | No quotes | 2 verbal quotes | 3 written quotes | Sealed bid |
|---|---|---|---|---|
| **All others** (Supplies/Services) | under $3,000 | $3,000 – $4,999.99 | $5,000 – $20,000 | over $20,000 |
| **Public Works** (Construction/Repairs) | under $5,000 | — | $5,000 – $35,000 | over $35,000 |

- Three written quotes need **at least one quote document** attached (one file holding all three is fine).
- A sealed bid needs bid notes and at least one bid document.
- If an exception applies — piggyback/state contract, emergency, sole source or professional services — choose it and give a justification instead of quotes. See the [Procurement Policy](Procurement-Policy).

## Two Kinds of Requisition

The first question on the form is **"Has this purchase already been made?"**

| | **No, I need a PO** (the normal case) | **Yes, I have the invoice** (after the fact) |
|---|---|---|
| Use for | Anything not yet ordered | Credit-card purchases, standing orders such as fuel, emergencies |
| Invoice | Added later, when it arrives | Attached when you create the requisition |
| PO issued | Yes, after approval | No — the requisition number is the reference |
| After commissioner approval | PO issued (or Finance first at $5,000+) | Goes straight to Finance for payment |

After-the-fact requisitions must give a reason (credit card, standing order, emergency or other). They are flagged for the approvers.

## Requisition Statuses

| Status | Meaning | Who acts next |
|---|---|---|
| **Draft** | Saved, not submitted. No number yet. Does not hold any budget. | You |
| **Awaiting commissioner** | Submitted; waiting for your commissioner. | Commissioner |
| **Awaiting Finance approval** | $5,000 or more, or council approval needed. | Finance |
| **PO issued — awaiting invoice** | PO issued. Waiting in **your queue** for the invoice. | You |
| **Invoice over PO — awaiting commissioner** | The invoice is higher than the PO. | Commissioner |
| **Awaiting payment** | Invoice attached, receipt confirmed. | Finance |
| **Ready to print** | Finance has scheduled the payment date; the check is not printed yet. Shown as "Ready to print — payment {date}". | Finance |
| **Paid** | Finance recorded the payment. | — |
| **Rejected** | Rejected with a reason. Final — use **Copy as new** to start again. | You |
| **Void** | Withdrawn or cancelled. Final. | — |

A submitted requisition **holds its amount against the budget line** from the moment it is submitted until it is Paid, Rejected or Void (Ready to print still holds it), so two people cannot spend the same dollars.

## Procedure

```mermaid
flowchart LR
  A["<b>1 · You</b><br/>Create and submit.<br/>Budget check runs."] --> B["<b>2 · Commissioner</b><br/>Approves"]
  B -->|"under $5,000"| D["<b>PO issued</b><br/>You send it<br/>to the vendor"]
  B -->|"$5,000 and over"| C["<b>3 · Finance</b><br/>Approves"]
  C --> D
  D --> E["<b>4 · You</b><br/>Attach invoice,<br/>confirm receipt"]
  E --> F["<b>5 · Finance</b><br/>Ready to print, then<br/>records the check"]
  F --> G(["Paid"])
```

### A. Create and submit the requisition

1. **Department Staff —** Before contacting a vendor to order, open **Requisitions → New requisition**.
2. **Department Staff —** Answer **"Has this purchase already been made?"** (No, I need a PO / Yes, I have the invoice).
3. **Department Staff —** Fill in the form, top to bottom:
   - **Vendor** — start typing to pick an existing vendor, or **Add new vendor**. Check the address and email.
   - **PO instructions** (need-a-PO only, optional) — **Deliver by** date, **Ship to / deliver to**, and instructions for the vendor. These print on the PO.
   - **Purchase type** — *Public Works* or *All others*. It is preset for you; change it if needed.
   - **Internal note** (optional) — for approvers and Finance only; never printed on the PO.
   - **Line items** — for each line pick **Fund → Department → Budget line**, then the description, quantity and unit price. The panel shows the line's **Budget · Spent · Open · Available**, and **Available after this** turns red if you would go over.
   - **Procurement** — the section shows what quotes are needed for your total. Enter the quotes and attach the quote documents, or choose an exception and justify it.
   - **Council approval** — Yes or No.
   - **Additional attachments** (optional) — spec sheets, emails, photos.
   - **Certification** — tick the box.
4. **Department Staff —** **Save draft** at any time, or **Submit**. On submit the system:
   - checks every budget line has enough Available (blocked if not — see Section F);
   - checks the quote requirements;
   - assigns the requisition number (for example **2026-163**) and sends it to your commissioner.

The requisition date is the day you submit. For an already-purchased requisition you may enter the real purchase date (not a future date).

### B. Approval

5. **Commissioner —** Opens **Requisitions → Waiting for my approval** (also shown on the Dashboard) and **approves** or **rejects** with a reason. A commissioner's own requisition is approved automatically at this step.
6. **Finance Department —** For $5,000 and over, or when council approval is Yes, reviews under **Requisitions → Finance queue** and approves or rejects.

Nobody can approve, pay or return their own requisition.

### C. Purchase Order — send it to the vendor

7. **System —** Issues the PO as soon as the last required approval is given. The status becomes **PO issued — awaiting invoice**.
8. **Department Staff —** Opens the requisition, clicks **Purchase Order (PDF)**, and sends it to the vendor. **The system does not email POs to vendors at this time** — you send it yourself.
9. **Department Staff —** Places the order. The vendor's invoice must show the **PO number**.

The PO the vendor sees has no budget account codes, internal notes or quotes. The internal **Requisition (PDF)** has everything and is available at any status after submit.

### D. Receive and attach the invoice

10. **Department Staff —** When the goods or services and the invoice arrive, opens the requisition from **My queue** and clicks **Attach invoice**: invoice number, invoice date, the invoice file, and the amount on each line (prefilled from the PO).
11. **Department Staff —** Ticks **"I received these goods/services,"** enters the date received, and submits.
    - Invoice equal to or less than the PO → **Awaiting payment** (to Finance).
    - Invoice **higher** than the PO → the budget is checked for the increase and it goes back to the **commissioner** first.

POs waiting more than 30 days for an invoice are flagged in amber in your queue.

### E. Payment

12. **Finance Department —** Schedules the payment with **Ready to print**: picks the payment date (method Check by default, amount = invoice total). No check number yet. The requisition moves to the **Ready to print** tab, and you see **"Ready to print — payment {date}"**.
13. **Finance Department —** After the checks print, opens each one from the Ready to print tab and clicks **Record payment**. The date, method and amount are already filled in; the **check number** (or other reference) is required. The requisition becomes **Paid** and stops holding budget. For EFT or credit-card payments Finance may record the payment directly from Awaiting payment.
14. **Finance Department —** May **return** a requisition to you with a note (for example, a missing page); fix it from **My queue** and resubmit.

### F. Not enough budget

15. **Department Staff —** If submit is blocked with "Insufficient funds … short by $X," do not order. Submit a budget transfer to move funds to that line (see [Budget Transfer Flow](Budget-Transfer-Flow)), or lower the amount.
16. **Department Staff —** Once the transfer is finalized, open the draft and **Submit** again.

### G. Withdraw, reject, cancel

- **Withdraw** — you may withdraw your requisition while it is awaiting the commissioner or Finance (it becomes Void; the number is kept).
- **Rejected** — read the reason, then use **Copy as new** to start a corrected one.
- **Cancel after the PO is issued** — ask Finance; only Finance can void it, and you must tell the vendor.
- **Changes after submit** — amounts and budget lines cannot be changed. Void it (through Finance) and submit a new requisition.

## Vendors

**Vendors** (under FINANCES) lists every vendor. Anyone who can raise a requisition can add or correct a vendor's name, address, phone or email, and upload a **W-9** or **certificate of insurance**. Search before adding — duplicates are refused. Changing a vendor never changes a PO already issued. Only Finance can make a vendor inactive.

## Requisitions entered before 11/12/2026

- All 130 requisitions from the old Cognito form (**2026-33 to 2026-162**) are in MMFS as history, with their files and the original Cognito PO PDF attached. Search for them under **Requisitions → All**.
- They show **"Approved in Cognito — no approver recorded."** They are marked **Paid** (or Rejected if Cognito denied them) and do **not** hold any budget — their spending is already in the year-to-date figures.
- Cognito POs already sent to vendors remain valid.
- New numbers continue from **2026-163**.

## Important Reminders

- Do not order or commit to a vendor before the PO is issued. Unauthorized commitments may not be honored for payment.
- Make sure the vendor's invoice shows the PO number, and attach it to the requisition — do not hand invoices to Finance separately.
- A separate requisition is required for each purchase of $500 or more. Purchases may not be split to stay under a threshold; the approvers see other recent requisitions to the same vendor.
- Budget figures come from the latest monthly data load, not real time. Requisitions already submitted are subtracted as **Open**. If a balance looks wrong, contact Finance before submitting.
- The system does not send email for requisitions at this time. Check **My queue** and, for approvers, **Waiting for my approval** and the Dashboard.

## Related Documents

- [Procurement Policy](Procurement-Policy) — quote and bid requirements and exceptions
- [Budget Transfer Flow](Budget-Transfer-Flow) — when a requisition is blocked for insufficient funds
- [Financial Policies](Financial-Policies)
- Invoice Payment Procedure *(to be published)*
