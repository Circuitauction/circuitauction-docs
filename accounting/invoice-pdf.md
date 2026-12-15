# The Invoice PDF: Payment Blocks, Notices and Layout

The default buyer invoice can carry everything a buyer needs to pay: a block per way to pay, each with its total, a QR code and a button; up to four notice boxes with your own texts; and a header with your logo and address. This page describes what is printed, and the settings that control it.

All of it belongs to the **default invoice template**. A site with its own invoice template does not get these blocks.

The fees themselves (credit card, wire, PayPal) are explained in [Credit Card Fee and Wire Fee](credit-card-fee.md).

## The payment blocks

The payment section is printed on an invoice with a **balance due**, when **Print the payment QR code on the invoice** is on (Server Settings, **Credit Card - payments**) and the website takes card payments. It holds up to three blocks, one above the other.

| Block | Printed when | What it shows |
| :--- | :--- | :--- |
| **Pay online (credit card)** | Always, in the payment section. | The total due by card, a **Pay Online Now** button, a QR code. |
| **Pay by wire transfer** | **Add wire fee dynamically** is on and the invoice does not carry the wire fee yet. | The total due by wire, a QR code. |
| **Pay by PayPal** | A **PayPal account for invoice payments** is set. | The total due by PayPal, a **Pay with PayPal** button, a QR code. |

### Pay online (credit card)

* The line **Credit card (3% fee) Total due** is printed when the card fee is added at payment (**Add CC fee dynamically**): it is the balance due plus the fee.
* The **Pay Online Now** button and the QR code open the same address: they log the buyer in to the website and open this invoice on the Billing & Payments page, with no password to type.
* The login of the button and of the code is **valid for 7 days**, and the block says until which day. After that the buyer lands on the login page. An invoice printed or sent again carries a new link.
* The last line tells the buyer they can also log in at your website and go to **Billing & Payments**. The site name is the website address of the Server Settings.

### Pay by wire transfer

* The line **Wire transfer ($25.00 fee) Total due** is the balance due plus the wire fee.
* The QR code opens the invoice on the website, on the confirmation of the wire fee. Scanning it changes nothing: the fee is added when the buyer confirms.
* The PDF has no button for the wire transfer; the invoice email has one.

### Pay by PayPal

* The line **PayPal (5% fee) Total due** is the balance due plus the PayPal fee.
* The button and the QR code open the invoice on the website. The buyer confirms the PayPal fee there, which adds it to the invoice, and then gets the **Pay with PayPal** link to PayPal for the total due.
* After paying, PayPal brings the buyer back to the invoice on the website, and the payment is recorded on the invoice by itself. See [PayPal payments](credit-card-fee.md#paypal-payments).

### Good to know

* The website address must be set in the Server Settings. Without it the links and the codes use the address of the backoffice.
* A QR code and a button are only as good as the day the PDF was made: the total printed is the balance of that day.

## The notice boxes

Four texts can be printed on the invoice, each in a box of the same design as the payment blocks, with an icon in place of the QR code. They are set per language in the Server Settings, section **Invoice PDF**.

| Setting | Box title | Icon | Email token |
| :--- | :--- | :--- | :--- |
| **General payment notice** | none | A person with a plus sign | `!payment-notice` |
| **No fee instruction** | none | A tick | `!no-fee-instruction` |
| **Sales tax policy** | Sales tax policy | A document with a percent sign | `!sales-tax-policy` |
| **Shipping information** | Shipping information | A truck | `!shipping-information` |

* A notice without a text prints no box. A language without a text uses the English one.
* The texts accept HTML, the tokens of the bottom notice (`@sale-title`, the client tokens) and the payment tokens of the invoice email.

### Totals in a notice text

A total is written between square brackets. Several can share a line, and each accepts a calculation.

| Expression | Value |
| :--- | :--- |
| `[@grandTotal]` | The total as the invoice holds it: with the card, wire or PayPal fee when one was added, without when none was. |
| `[@grandTotalNoFee]` | The total without any payment fee. |
| `[@grandTotalCc]` | The total with the credit card fee. |
| `[@grandTotalWire]` | The total with the wire fee. |
| `[@grandTotalPaypal]` | The total with the PayPal fee. |

For example: `Check (no fee) Total due $[@grandTotalNoFee]`, or `Half now: $[@grandTotalNoFee / 2]`.

* Outside square brackets these names are printed as they are typed.
* The "no fee" total takes the fee charges off the total. A tax that was charged on a fee stays in it.

## Layout settings

Server Settings, section **Invoice PDF**. All are off by default.

| Setting | Effect |
| :--- | :--- |
| **Display notices on top of invoice PDF** | The payment blocks and the notice boxes are printed above the lots, under the auction date and the top notice, instead of under the totals. |
| **Split invoice totals to second page** | The payment blocks and the notice boxes get a page of their own. With the notices on top, the first page holds the auction date, the top notice and the boxes; the address, the invoice details, the lots and the totals start on the second page. Without it, the boxes are printed on a new page after the totals. The lots and the totals are never separated. |
| **Repeat the logo and the title on every page of the invoice** | The header of the invoice (logo, tag line, title, and the header text beside the logo) is printed at the top of every page. |

## The header: logo, header text, signature

Server Settings, section **Reports**.

* **First page "header" right text**: your address, phone and email. On the invoice it is printed on the same row as the logo: the logo at the top left, the text at the top right, right aligned.
* **Font size of the "header" text**: the size of the header left and right texts, in pixels (6 to 40), on every PDF. Empty keeps the size of the document.
* **PDF signature**: when set, it is printed as the last text of the invoice, under the bottom notice.

## The invoice email

The default **Invoice** email template carries the same information: the header (`!email-header`: logo and header text), the total due, the payment notice, the payment blocks (`!payment-options`: one block per way to pay, each with its total and a button) and the other notices. The tokens are listed in [Payment tokens for the invoice email](credit-card-fee.md#payment-tokens-for-the-invoice-email).

## See also

* [Credit Card Fee and Wire Fee](credit-card-fee.md): the fees and when they are added.
* [Billing & Payments](../website/billing.md): the buyer's page on the website.
