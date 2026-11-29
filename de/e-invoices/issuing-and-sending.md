<!-- i18n source=e-invoices/issuing-and-sending.md sha=fb796f72930a -->
# Issuing and Sending

## When an e-invoice is issued

An e-invoice is issued when an invoice, a credit note or a consignment statement becomes **Finished**. This is when the document gets its number.

It takes a moment: the totals are saved first, then the e-invoice is built from them and checked. The figures of the e-invoice are always the figures printed on the PDF. If they could not be made to match to the cent, no e-invoice is sent and the document is flagged instead.

An invoice finished before the feature was switched on has no e-invoice.

## The e-invoice box

![The e-invoice box under the print buttons of an invoice: status Valid, the number, and the PDF and XML files](../../assets/screenshots/einvoice-box-valid.png)

On the page of an invoice, a credit note or a consignment statement, next to the PDF, a box shows:

* the **status** of the e-invoice;
* its number and type;
* **PDF**: the ZUGFeRD file, the one the customer receives;
* **XML**: the data alone, as a download;
* the date it was **delivered**, once it has left the house;
* the errors and warnings of the check, if there are any;
* **Retry**, when the e-invoice could not be created.

## Statuses

| Status | Meaning | What to do |
| :--- | :--- | :--- |
| **Pending** | The e-invoice is being created. | Wait a moment. |
| **Valid** | The e-invoice passed every check. It is what the customer receives. | Nothing. |
| **Invalid** | The check found an error. The customer is not a German business, so the invoice can still be sent, as a normal PDF. | Read the errors, correct the data, issue again. |
| **Blocked** | The check found an error and the customer is a German business. The invoice **cannot be sent by e-mail**: without a valid e-invoice it is not a valid invoice. | Read the errors, correct the data, issue again. |
| **Failed** | The e-invoice could not be created for a technical reason. It is tried again by itself. | Click **Retry** if it stays. |
| **Superseded** | The invoice was reopened before the e-invoice left the house. A new one replaced it. | Nothing. |
| **Stale** | An administrator reopened an invoice whose e-invoice was already delivered. The e-invoice no longer matches the invoice. | Correct the invoice with **Cancel and reissue**. |

![A blocked e-invoice with its error opened](../../assets/screenshots/einvoice-box-blocked.png)

### The most common errors

* **The seller or the buyer has no VAT No. or tax number.** Add it on the client, or in the [settings](/e-invoices/e-invoice-settings.md) for the auction house.
* **The buyer needs a VAT No.** A business buyer in another EU country is invoiced without VAT only with a VAT No. on the client.
* **Totals reconciliation.** The total of the invoice cannot be split by VAT rate to the cent. Ask Circuit Auction support.

To issue again after a correction: reopen the invoice, correct it, and finish it again. This is possible as long as the e-invoice was not delivered.

## Sending by e-mail

Sending an invoice by e-mail works as before. The difference is the attachment:

* With a **Valid** e-invoice, the attachment is the ZUGFeRD PDF, named after the invoice number: `Rechnung-365-1001.pdf`, `Rechnungskorrektur-…` for a credit note, `Gutschrift-…` for a consignment statement.
* With a **Blocked** e-invoice, the e-mail is refused with a message that names the invoice.
* With any other status, the normal PDF is attached.

The e-mail goes to the address you choose when you send, as before. The **Invoice e-mail** of the client is the address written inside the e-invoice. See [Client Data for E-Invoices](/e-invoices/client-data.md).

## Delivered, and reopening an invoice

An e-invoice is **delivered** the first time it leaves the house:

* it was sent by e-mail;
* it was exported in a ZIP from the [E-Invoices tab](/e-invoices/e-invoices-tab.md);
* it was fetched by the archive of the auction house;
* the invoice became **Locked**.

What reopening does depends on it:

* **Not delivered yet:** the invoice can be reopened. The e-invoice becomes **Superseded**, and a new one is issued under the same number when the invoice is finished again. Nobody received the first one.
* **Delivered:** the invoice cannot be reopened. An invoice the customer holds is never changed. Use **Cancel and reissue**: the customer gets a cancellation invoice for the old one and a new invoice with a new number, each with its own e-invoice.

## Consignment statements

A consignment statement to a business consignor is an invoice the house writes in the consignor's name, so it is an e-invoice too. It stays **one document, under the number of the statement**:

* the sold lots at hammer price are the lines of the e-invoice;
* the commission, the insurance and the other charges of the house are shown as deductions, with their VAT;
* the total of the e-invoice is the settlement amount of the statement.

The PDF of the statement looks as before. Nothing changes in the export to accounting.

![The e-invoice of a consignment statement, next to its print buttons: type 389, under the statement number](../../assets/screenshots/einvoice-box-statement.png)

A consignor counts as a business when the tax type of the consignment is a dealer type, or when the client is a business (see [Client Data for E-Invoices](/e-invoices/client-data.md#business-or-private)). A private consignor gets the statement as a PDF, with no e-invoice.

> A business consignor needs a VAT No. or a tax number on their client page. Without one the e-invoice of the statement is **Blocked**.

A statement on which no lot was sold has no e-invoice; it is flagged in the list.
