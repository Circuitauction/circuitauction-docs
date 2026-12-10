# Export Accounting: QuickBooks and Avalara

The **Export Accounting** page sends the finished invoices, credit notes and consignment statements of a sale to the finance systems. A guided tour of the page is in [Tutorials → Export accounting](../tutorials/export-dynamics.md). This page covers what is new for **QuickBooks** and **Avalara**.

As always, leave **Dry run** ticked to preview an export without marking or locking anything.

![The Invoices tab of Export Accounting: the finished invoices of the sale, with the Export row and its Dry run box](../assets/screenshots/export-accounting-quickbooks.png)

## QuickBooks: the month-end summary

When an export to QuickBooks is done, the result offers its files to download. Next to the **Journal** (one line per posting of every payment of the exported invoices and statements), there is now the **Month-end summary**:

* the same journal **totalled per period and per account**, debits and credits kept apart, so it balances like the detail it totals;
* its first columns are those of the Zed Axis journal template, so it can be loaded into QuickBooks as a summary journal entry;
* the period, the journal lines and the payments behind each total follow, to trace any figure back.

The detail journal stays the record for reconciliation; the summary is what QuickBooks needs at month end.

The files of the last exports, the summary included, also stay in **Recent exports** at the top of the page, with who ran each export and what it covered:

![Recent exports: a dry run of the QuickBooks export of the sale, with its five files, Month-end summary last](../assets/screenshots/export-accounting-recent-exports.png)

If some payments have account types without QuickBooks accounts, a warning shows next to the files: they are posted as `UNMAPPED` in the journal.

The journal of a range of payment days, whatever the sale, is on the [Bank deposit log](deposit-log-and-card-payments.md#quickbooks-journal-of-the-period) tab of the Import Accounting page.

## Avalara: all sales of a lock-date range

The **Avalara** tab exported the invoices of the sale in context. For the monthly filing you can now export **every sale at once**:

1. Set the **Lock date** range: the month.
2. Tick **All sales**.
3. Press **Export all sales in the lock-date range**.

![The Avalara tab with All sales ticked: the button becomes Export all sales in the lock-date range](../assets/screenshots/export-accounting-avalara.png)

The file holds every finished or locked bidder invoice and credit note locked in that range, from every sale. Exporting per sale, for the sale verification, works as before.

The Avalara tab now exports invoices and credit notes only: consignment statements carry no sales tax and are no longer offered there.

The whole export is refused when one of its lots is still held for tax-code review: give the lot its tax code, then export again.
