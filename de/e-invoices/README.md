<!-- i18n source=e-invoices/README.md sha=405957a22097 -->
# E-Invoices (ZUGFeRD)

For auction houses in Germany. From 1 January 2027 an invoice to a German business customer has to be an **e-invoice**: a document a computer can read, in the European format EN 16931. A plain PDF is then no longer a valid invoice for these customers.

Circuit Auction issues e-invoices in the **ZUGFeRD** format (also called Factur-X): the invoice stays a PDF that anyone can open and print, and the same file carries the invoice a second time as data (XML) for the customer's accounting software. The data part is the legal original.

The feature is an optional module, switched on per site. When it is switched off, nothing described here shows in the backoffice and invoices are sent as before.

## What becomes an e-invoice

| Document | E-invoice |
| :--- | :--- |
| **Bidder invoice** | Yes, for every buyer: business or private, in Germany or abroad. |
| **Credit note** | Yes. It names the invoice it corrects. |
| **Consignment statement of a business consignor** | Yes, as one document under the statement number. See [Consignment statements](/e-invoices/issuing-and-sending.md#consignment-statements). |
| **Consignment statement of a private consignor** | No. The statement is sent as a PDF, as before. |
| Pro-forma invoices, payment reminders, statements of account | No. They are not invoices. |

The law asks for an e-invoice only for German business customers. The other buyers get one too, so that every invoice leaves the house the same way.

## Where to find it

* **On an invoice, a credit note and a consignment statement:** a box shows the e-invoice, its status and its two files. See [Issuing and Sending](/e-invoices/issuing-and-sending.md).
* **On a client:** the tax number, the customer type and the invoice e-mail. See [Client Data for E-Invoices](/e-invoices/client-data.md).
* **On the Export Accounting page:** the **E-Invoices** tab lists every e-invoice and exports them as a ZIP. See [The E-Invoices Tab](/e-invoices/e-invoices-tab.md).
* **Settings:** see [E-Invoice Settings](/e-invoices/e-invoice-settings.md).

## Key ideas

| Term | Meaning |
| :--- | :--- |
| **E-invoice** | An invoice as structured data in the European format EN 16931. |
| **ZUGFeRD / Factur-X** | A PDF with the e-invoice data inside it. One file per invoice. |
| **XML** | The data part of the e-invoice. It can be downloaded on its own for an accounting system. |
| **Issued** | The e-invoice is created when the invoice is **finished**. From then on it is kept unchanged. |
| **Validation** | Each e-invoice is checked against the official rules when it is issued. The result is its status. |
| **Delivered** | The e-invoice has left the house: sent by e-mail, exported, fetched by the archive, or the invoice was locked. |
| **Self-billing** | The consignment statement of a business consignor: the house issues the invoice in the consignor's name ("Gutschrift"). |

## The usual flow

1. You finish an invoice, as today. The invoice gets its number.
2. A moment later the e-invoice is issued and checked. The box on the invoice shows **Valid**.
3. You send the invoice by e-mail, as today. The attachment is now the ZUGFeRD PDF.
4. The e-invoice is marked **Delivered**. The invoice can no longer be reopened; a mistake is corrected with **Cancel and reissue**.
5. At the end of the sale or the month, the accountant exports the e-invoices as a ZIP from the [E-Invoices tab](/e-invoices/e-invoices-tab.md).

## Before you switch it on

* Fill in the [E-Invoice settings](/e-invoices/e-invoice-settings.md): the legal name, address, VAT No. and bank account of the auction house.
* Check your business clients: each needs an e-mail address, and a VAT No. or a tax number. See [Client Data for E-Invoices](/e-invoices/client-data.md#clients-with-missing-data).
