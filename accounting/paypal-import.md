# PayPal Import

The **PayPal import** tab of the **Import Accounting** page records the PayPal payments of your clients on their invoices from the activity file of PayPal.

## The file

In PayPal, download the activity of the period as the **Balance Affecting** report, in CSV.

## Check, then apply

![A PayPal file checked: two payments to apply, two exceptions, one already recorded, two lines that are not payments](../assets/screenshots/import-accounting-paypal-check.png)

1. Choose the file under **PayPal file (CSV)** and press **Check the file**. This is a check only: **nothing is recorded**.
2. Read the result. The lines are grouped by outcome, with the count, gross, fee and net of each:

| Outcome | Meaning |
| :--- | :--- |
| **To apply** | A completed incoming payment, matched to an invoice. |
| **Exceptions** | A payment that cannot be applied by guess. Its **Reason** and the **Possible invoices** are shown. |
| **Already recorded** | The PayPal transaction is already on a payment, or is listed twice in the file. Nothing happens twice. |
| **Not a payment** | Withdrawals to the bank, refunds, pending lines. |

3. Decide line by line:
   * Untick a payment to leave it out of this import. It can be applied with a later file.
   * On a matched line or an exception, **Choose the invoice**: click one of the possible invoices, or type an invoice number, the address of the invoice page or its ID, and press **Use this invoice**. **Back to the automatic match** undoes the choice. The chosen invoice must still be able to take the payment.
4. Press **Apply N selected payment(s)**.

Applying runs in the background: you can keep working, the progress shows on the tab and the result replaces it when it is done.

## How a payment is matched

* First by an **invoice number** found in the PayPal line (invoice number, custom number, item title, item ID, subject or note). The invoice is taken when it belongs to the payer, or when the payment is exactly its balance, and the payment is not larger than the balance.
* Otherwise by the **payer's e-mail address**: among that buyer's open invoices, the one whose balance equals the payment, else the buyer's only open invoice.

It is an **exception** when there is no invoice and no known payer, when several invoices are possible, when the payment is larger than the balance due, or when it was paid in another currency.

## What is recorded

Each applied line becomes a **PayPal** payment of the **gross** amount on its invoice, dated as in the file. Its note keeps the PayPal transaction ID, the payer, the fee and the net. The payments of one import share the deposit batch `PP-<import number>`, so they can be found and cleared together on the [Bank reconciliation](bank-reconciliation.md) tab.

The fees are not recorded as payments: the fee total of the applied lines is the figure to enter in QuickBooks.

### Another currency

A payment made in another currency than the invoice is an exception until you give the invoice and, under **Worth on the invoice**, what it is worth in the invoice currency. Both amounts are kept on the payment, and the rate goes in its note. A small difference left on the invoice can be recorded automatically as an exchange difference, see the [settings](accounting-settings.md).

## Reports

![The PayPal import report box and the list of applied imports](../assets/screenshots/import-accounting-paypal-imports.png)

![The report of the PayPal files applied in a period, with totals per outcome](../assets/screenshots/import-accounting-paypal-reports.png)

* **Download the exceptions (CSV)**: the lines to apply by hand on the invoice.
* **Download the report (CSV)**: every line with its outcome. Each line names the sale of its invoice.
* **E-mail to Shipping**, on an applied import: sends the payments it applied, with their invoices, to the shipping address of the [settings](accounting-settings.md), so Shipping can release the parcels.
* **Applied imports** lists every import that was applied, with the date, who applied it and the file. **Open the report** shows it again.
* **PayPal import report**: choose two days and **Show the report**: every line of the files applied between them, with totals per outcome. It prints with **Print**.

A check (before applying) keeps nothing.
