# Accounting

Two pages of the sidebar move money information between the backoffice and the books of the auction house:

* **Export Accounting** sends invoices, credit notes and consignment statements out: to QuickBooks, to Avalara for US sales tax, to Dynamics, and the e-invoices. See [Export Accounting: QuickBooks and Avalara](export-accounting.md).
* **Import Accounting** brings what happened at the bank and at PayPal back in: you tick off the payments against the bank statement, read the deposit and card reports, and load the PayPal activity file. See below.

Both pages are hidden from the editor role.

To charge a buyer's card, on one invoice or on many at once, see [Card Payments with Authorize.Net](authorize-net.md). The surcharge of a card payment, the wire fee and PayPal payments have their own page: [Credit Card Fee](credit-card-fee.md). What the invoice PDF prints for the buyer (payment blocks, notices, layout) is in [The Invoice PDF](invoice-pdf.md).

## The Import Accounting page

**Import Accounting** in the sidebar has five tabs:

![The five tabs of the Import Accounting page and the filters of the Bank reconciliation tab](../assets/screenshots/import-accounting-filters.png)

| Tab | What it is for | Help page |
| :--- | :--- | :--- |
| **Bank reconciliation** | Every payment received on an invoice (and made on a consignor statement). Tick the ones on the bank statement and **clear** them. | [Bank Reconciliation](bank-reconciliation.md) |
| **Bank statement** | Load the CSV file of the bank: each bank line is matched to the payments it pays in, and cleared when you apply. | [Loading a Bank Statement](bank-statement.md) |
| **Bank deposit log** | The payments of a date range by batch, type and method, split over hammer, buyer fee, tax and shipping. Also the QuickBooks journal of those days. | [Bank Deposit Log and Card Payments](deposit-log-and-card-payments.md) |
| **Card payments** | Every card attempt of a date range, failed ones included, with its status and error. | [Bank Deposit Log and Card Payments](deposit-log-and-card-payments.md) |
| **PayPal import** | Load the PayPal activity file: each PayPal payment is recorded on its invoice. | [PayPal Import](paypal-import.md) |

The addresses of the older pages, `#/dashboard/bank-reconciliation` and `#/dashboard/paypal-import`, open the matching tab.

## Key ideas

| Term | Meaning |
| :--- | :--- |
| **Payment** | A transaction on an invoice: a check, a card charge, a wire, PayPal, cash... An adjustment (a write-off, a rounding, an exchange difference) is a payment line too, of type *Adjustment*. |
| **Cleared** | The payment was found on the bank statement. Clearing writes the date; un-clearing removes it. |
| **Cut-off date** | Payments dated before it count as cleared without carrying a date, so the list starts on current work. Set in the [settings](accounting-settings.md). |
| **Deposit batch** | The bank deposit or the card batch a payment went in with. It is typed on the payment, or written on the payments you clear. |
| **Gateway status** | Where a card payment stands at Authorize.Net: Pending review, Authorized, Voided, In dispute... A **voided** payment stops counting on its invoice. |
| **Bank account** | The account a payment method is banked in, from the [settings](accounting-settings.md). |

## On the payment form

The payment form of an invoice now also has:

* **Deposit batch**, for every method: the bank deposit or card batch number (optional).
* **Reference (ACH or wire number)**, for bank transfers.

A card payment that Authorize.Net holds for review is recorded as a payment **On hold**, with the gateway status **Pending review**. It does not count as paid until it is approved. Approve or void it at Authorize.Net, then set the status on the Bank reconciliation tab, or press **Read card statuses** there.

## A month at a glance

1. Payments come in during the month: recorded on the invoices, by card, or from the [PayPal import](paypal-import.md).
2. When the bank statement arrives, [load it](bank-statement.md) or [clear the payments by hand](bank-reconciliation.md) until the selected total ties to each bank line.
3. Print the [bank deposit log](deposit-log-and-card-payments.md) of the month and download its QuickBooks journal.
4. On [Export Accounting](export-accounting.md), export the month's invoices and statements, with the **Month-end summary** for QuickBooks and the **All sales** file for Avalara.
