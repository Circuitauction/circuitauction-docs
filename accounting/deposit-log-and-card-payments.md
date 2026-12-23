# Bank Deposit Log and Card Payments

Two reports of the **Import Accounting** page. Choose the **Date paid** range, then press **Show**. Both print with **Print** and download with **Export CSV**.

## Bank deposit log

![The bank deposit log of November and December, by batch, type and method](../assets/screenshots/import-accounting-deposit-log.png)

The **Bank deposit log** tab lists the payments of the date range grouped by **batch**, then by **type** (payments, adjustments), then by **method**, with a total at each level and a **Total for date range**. Type a **Batch** to see one deposit only. When bank accounts are set in the [settings](accounting-settings.md), the log also totals per bank account.

| Column | Meaning |
| :--- | :--- |
| **Invoice**, **Sale**, **Customer #**, **Customer** | The invoice the payment is on. |
| **Date paid** | The date of the payment. |
| **Deposit** | The amount of the payment. |
| **Check #** | The check number or bank reference. |
| **Hammer**, **Buyer fee**, **Tax**, **Shipping** | The payment's share of its invoice, in the proportions of the invoice. |
| **Other** | The rest of the invoice: other charges. |
| **Unapplied** | What was paid beyond the invoice total. |

### QuickBooks journal of the period

**QuickBooks journal** downloads the journal file of every payment of these days, received and made, whatever the sale. It is the same journal as the one of the [Export Accounting](export-accounting.md) page, for a range of payment days instead of a sale: the daily posting of cash.

Each payment is posted to the QuickBooks accounts of its account type, as they were on the payment date. A type without QuickBooks accounts is posted as `UNMAPPED`, and a message lists those types after the download: map them on the account type and download again.

## Card payments

![The card payments of the period: paid, pending settlement, declined with its error, and pending review](../assets/screenshots/import-accounting-card-payments.png)

The **Card payments** tab lists every card attempt of the date range, **failed ones included**, with its **Status** and its **Error**, and a total per status and for the date range. Use it to follow up the declined cards and to compare with the Authorize.Net batch report. To charge a card, see [Card Payments with Authorize.Net](authorize-net.md).
