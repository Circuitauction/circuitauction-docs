# Bank Reconciliation

The **Bank reconciliation** tab of the **Import Accounting** page lists the payments and lets you mark the ones that are on the bank statement as **cleared**. The goal is simple: the **Selected** total has to tie to a line of the bank statement, or to a deposit batch.

The tab opens on the payments of the last 30 days that are not cleared yet.

## Filters

Set the filters, then press **Search**. **Reset** goes back to the defaults.

![The filters of the Bank reconciliation tab](../assets/screenshots/import-accounting-filters.png)

| Filter | Meaning |
| :--- | :--- |
| **Payments** | **Received (invoices)**, the default; **Made (consignor statements)**, the payments to consignors; or **Received and made**. In the last case the totals are the net, a payment made counting as money out. |
| **Bank account** | The account the payment method is banked in. Shows when bank accounts are set in the [settings](accounting-settings.md). |
| **Cleared** | Not cleared, Cleared, Cleared or not, or **Invoice partially cleared**: the payments of an invoice that has both cleared and not cleared payments. |
| **Invoice** | Whether the invoice is paid, partially paid or unpaid. |
| **Type** | Payments, Adjustments (write-offs, roundings, exchange differences), or both. |
| **How paid** | The payment method: CC, CK, WIRE, ACH, PAYPAL, CASH... |
| **Invoice #**, **Customer #**, **Last name**, **E-mail** | Find the payments of one invoice or one customer. |
| **Amount** | The amount of the payment. |
| **Invoice total** | The total of the invoice, to find a payment by the invoice it pays. |
| **Batch** | The deposit batch. |
| **Gateway status** | For card payments. |
| **Date paid**, **Cleared on**, **Invoice date** | Date ranges. |
| **Search anything** | Any text in the invoice number, customer, company, e-mail, check number, note or batch. |

A search on a large period without a **Date paid** range can take a few seconds.

## The list

Each line is one payment. Click a column title to sort.

![The payments of November and December, with the two checks of the deposit DEP-1201 ticked: Selected 2, $3,840](../assets/screenshots/import-accounting-bank-reconciliation.png)

| Column | Meaning |
| :--- | :--- |
| **Date paid** | The date of the payment. |
| **Invoice** | Click to open the invoice. A payment to a consignor shows the statement and the label **Paid out**. |
| **Sale**, **Customer #**, **Customer** | The sale of the invoice and its buyer, with the company. |
| **How paid** | The method, with the check number or bank reference and the bank account under it. |
| **Amount** | The payment. The ⇄ icon records an exchange difference (see below). |
| **Sold**, **Tax**, **Adjust.** | The hammer, the tax and the other figures of the invoice. **Adjust.** is what the invoice carries besides sold amount, buyer's premium, tax and shipping. |
| **Invoice total**, **Total paid**, **Outstanding** | The invoice, with its status: Paid, Partially paid or Unpaid. |
| **Batch** | The deposit batch. Type in the box to change it; it is saved when you leave the box. |
| **Gateway status** | For card payments: choose the status. **Voided** makes the payment stop counting on its invoice; another status afterwards restores it. |
| **Cleared** | The date and time the payment was cleared, or *before the cut-off*. |

Above the list:

* **Listed**, **Cleared**, **Not cleared**: the count and the amount of each.
* **Invoices behind these payments**: the invoices of the listed payments, each counted once, with their total, sold amount, tax and what is still outstanding.
* **Export CSV** downloads the list.

## Clearing payments

1. Tick the payments that make up a line of the bank statement. The blue **Selected** label adds them up as you tick.
2. When it ties to the bank line, optionally type a **Batch to write**: it is written on every payment you clear.
3. Press **Clear selected**.

Other ways:

* **Clear** on one line clears that payment alone.
* **Clear all N listed** clears every payment of the filtered list, on every page, after a confirmation.
* **Un-clear selected**, **Un-clear all N listed**, or the ↺ icon next to a date undo a clearing.

Clearing a card payment that is still pending at the gateway sets its gateway status to **Authorized**.

To match a whole bank statement at once, see [Loading a Bank Statement](bank-statement.md).

## Read card statuses

**Read card statuses** asks Authorize.Net where every card payment that is still pending stands, and updates the gateway status here: settled payments become **Authorized**; voided, declined and failed-review payments become **Voided** and stop counting on their invoice. Payments **on hold** (under review) are also checked every hour, and count on their invoice once they are approved; for the others, press the button when you need it. A message tells how many payments were asked and how many changed.

## Exchange difference

A payment made in another currency rarely ties to the invoice to the cent. Click the ⇄ icon next to its amount and enter the difference:

* A **positive** amount writes off what is still owed.
* A **negative** amount takes back what was paid too much.

The difference is recorded as a line of its own on the same invoice, of type *Adjustment*. The [PayPal import](paypal-import.md) can record small differences by itself, see the [settings](accounting-settings.md).
