<!-- i18n source=e-invoices/e-invoice-settings.md sha=31af4b3de800 -->
# E-Invoice Settings

The **E-Invoice** tab of the Server Settings holds what every e-invoice needs to know about the auction house. It shows once Circuit Auction has switched the module on for your site.

![The E-Invoice tab of the Server Settings with the details of the auction house](../../assets/screenshots/einvoice-settings.png)

## Switching it on

| Setting | Meaning |
| :--- | :--- |
| **Issue e-invoices** | When ticked, every invoice, credit note and business consignment statement that is finished from now on gets an e-invoice. Untick it and invoices are sent as plain PDFs again; the e-invoices already issued are kept. |
| **Refuse to e-mail an invalid e-invoice to a domestic business customer** | Ticked by default. An invoice whose e-invoice failed its check cannot be e-mailed to a German business. Leave it ticked: such an invoice is not a valid invoice. |

Fill in the rest of the tab before you tick **Issue e-invoices**.

## The auction house

These are written in every e-invoice as the seller:

* **Legal name**, **Street and number**, **Postcode**, **City**, **Country code** (`DE`)
* **VAT ID** and **Tax number**. At least one is required: without it every e-invoice fails its check.
* **Contact name**, **Contact phone**, **Contact e-mail**
* **IBAN**, **BIC**, **Account holder**: the account the customer pays into

## Payment and dates

| Setting | Meaning |
| :--- | :--- |
| **Days until an invoice is due** | The due date written in the e-invoice: the invoice date plus this number of days. |
| **Payment terms text** | One line about your payment terms. |
| **Date of performance** | **Auction date**, the default, or **Invoice date**. German invoices have to state when the goods or the service were supplied. |
| **Reference to the terms of sale** | A line added to the note of every e-invoice, for example "Es gelten unsere Versteigerungsbedingungen". |

## VAT wording

| Setting | Meaning |
| :--- | :--- |
| **Exemption text of lots of private consignors** | The reason printed in the e-invoice for a hammer price without VAT, when the lot is not sold under the margin scheme. Ask your tax adviser for the wording. |
| **VAT category overrides** | For Circuit Auction support. It changes how a kind of line is described for VAT in the e-invoice, after advice from your tax adviser. Leave it empty. |

The VAT charged on an invoice is not set here. The e-invoice describes the VAT the invoice already shows; it never changes an amount.
