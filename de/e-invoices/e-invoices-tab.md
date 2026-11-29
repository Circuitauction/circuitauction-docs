<!-- i18n source=e-invoices/e-invoices-tab.md sha=11455098d01b -->
# The E-Invoices Tab

The **Export Accounting** page has a tab **E-Invoices**. It lists every e-invoice that was issued and is the place to find the ones that need attention and to export them. The tab shows only when the e-invoice feature is switched on.

![The E-Invoices tab: the filters, the count by status and the list of e-invoices of the sale](../../assets/screenshots/einvoices-tab.png)

## The list

Each line is one e-invoice:

| Column | Meaning |
| :--- | :--- |
| **Number** | The invoice or statement number. Click it to open the invoice, the credit note or the statement. |
| **Type** | Invoice, Credit note, Corrected invoice or Self-billing (a consignment statement). |
| **Recipient** | The customer, and whether they are a domestic business, a domestic private client, an EU business or a foreign client. |
| **Issue date** | The date of the invoice. |
| **Status** | See [Statuses](/de/e-invoices/issuing-and-sending.md#statuses). |
| **Delivered** | The date the e-invoice left the house, if it did. |
| **Files** | **PDF** and **XML**. |
| **Report** | The errors and warnings of the check. |

**Retry** shows on a line whose status is **Failed**.

Superseded e-invoices are hidden. Choose the status **Superseded** in the filter to see them.

## Filters

* **Number**
* **Type**
* **Status**
* **Issue date**, from and to
* **Current sale only**, ticked when you open the tab

Above the list, a line counts the e-invoices by status. Click a count to see only those: this is the quickest way to find the **Blocked** and **Invalid** ones after a sale.

## Export ZIP

**Export ZIP** builds one file with the PDF and the XML of every e-invoice of the list, each named after its invoice number. It is meant for your archive and for your accountant.

* Limit the list first: to the current sale, to an issue date, or to a number. The button is greyed out otherwise.
* The export runs in the background. The download link appears in the notifications when it is ready.
* **The exported e-invoices are marked as delivered.** Their invoices can no longer be reopened. Export once the invoices of the sale are final.

## Keeping the e-invoices

E-invoices have to be kept, unchanged, for at least eight years. Circuit Auction keeps every e-invoice it issued and never changes or deletes one. The ZIP export gives you your own copy.

## Automatic archiving

An archive or accounting system can fetch the e-invoices by itself, by number or by date, without anyone clicking **Export ZIP**. It needs a user of its own with the role **einvoice archiver**. A document fetched this way is marked as delivered. Ask Circuit Auction support to set it up.
