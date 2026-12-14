# Credit Card Fee and Wire Fee

The **credit card fee** is the surcharge a buyer pays for settling an invoice by card. It is an additional charge of the invoice, **Credit card fee**, set as a percentage (3% by default).

There are two ways to work with it:

* **By hand**, as before: staff add the fee to an invoice before it is closed, and the buyer is billed the fee whatever the way they pay.
* **Dynamically**, new in version 3.7: the invoice is closed without the fee, and the fee is added only when the buyer really pays by card on the website, for the amount of that payment.

## Where the fee shows on the invoice

The fee is a line of its own **directly under the Subtotal**, and it is part of the total:

![The totals of an invoice: Subtotal, then the Credit card fee line, then the total; below, the payment section with the QR code](../assets/screenshots/cc-fee-invoice-under-subtotal.png)

* The printed Subtotal is the amount before the fee.
* **VAT or sales tax on the fee** follows the additional charge **Credit card fee** itself: with or without VAT / sales tax, as set on the charge. A charge with no setting takes the default of the invoice's tax rules, as every additional charge does.
* An invoice closed before version 3.7 keeps its amounts. Printed again, it shows the fee under the Subtotal; the total is the same.
* **German tax mode is unchanged**: the percentage fee is printed with the other charges above the Subtotal, it is not part of the total, and the invoice ends with the line **Total include fee**. A fee added at payment (see below) is an ordinary charge of the invoice there, inside its total.
* The **wire fee** (see below) is printed the same way, on its own line under the Subtotal.

## The setting "Add CC fee dynamically"

In the Server Settings, section **Credit Card - payments**:

| Setting | Meaning |
| :--- | :--- |
| **Add CC fee dynamically** | Off by default. When on, the fee is added to an invoice at the moment the buyer pays by card on the website. |
| **Add wire fee dynamically** | Off by default. When on, the wire fee is added to an invoice when the buyer chooses the wire transfer. See [The wire fee](#the-wire-fee). |
| **Round up Credit Card Fee** | Rounds the fee up to the next whole amount. It applies to the dynamic fee too. |
| **Print the payment QR code on the invoice** | Off by default. Prints the payment section, with the QR code, on invoices made with the default template. See below. |

![The Credit Card - payments tab of the Server Settings with Add CC fee dynamically and Print the payment QR code on the invoice ticked](../assets/screenshots/cc-fee-settings.png)

The rate is the default value of the additional charge **Credit card fee**.

## What happens when the buyer pays by card

With the setting on, on the [Billing & Payments](../website/billing.md) page of the website:

1. The buyer chooses the amount to pay, the whole invoice or a part of it.
2. The checkout shows the amount, the card fee and the total charged, for example *1,000.00 + card fee (3%) 30.00 = 1,030.00*.
3. The fee is added to the invoice as a **Credit card fee** charge of a fixed amount, then the card is charged the amount and the fee. It is a charge like any other: the accounting exports and the tax rules treat it as such. When the charge carries VAT, the fee shown and charged already contains it: the invoice total grows by exactly the fee the card is charged.
4. If the card is declined, the fee is taken off again. The invoice is as it was.

Good to know:

* **One fee per card payment.** A buyer who pays 1,000.00 by card and the rest by check pays the fee on the 1,000.00 only. A second card payment adds its own fee to the same line of the invoice.
* **The invoice stays closed.** Its total grows by the fee, and its balance, its control list line and the accounting exports follow.
* **An invoice whose stored amounts no longer match a calculation** (a migrated invoice, or one closed under other rules) gets no fee: a closed invoice is never recalculated to other amounts. The buyer pays it by card without the fee.
* **Every card payment on the website gets the fee**, whether the buyer came through the QR code of the invoice or logged in the usual way.
* **No fee** on a PayPal payment, on a payment recorded by staff, or when staff charge a saved card from the backoffice.
* An invoice that already carries a fee added by hand gets no second fee.
* **Refunds.** When a card payment is refunded, or its payment line is deleted, the fee it carried comes off the invoice, in proportion to the amount refunded. If the rules of the invoice changed since the fee was added, the fee stays on the invoice for staff to settle: a closed invoice is never recalculated.
* A card payment that never ended (the buyer's connection dropped before the answer of the card processor) has its fee taken off within the hour.

Staff can still add the fee by hand, on the invoice or with the bulk action **Add credit card fee** of the Invoices page, when the setting is on.

## The wire fee

The **wire fee** works like the dynamic card fee, for buyers who pay by wire transfer. It is the additional charge **Wire fee**; its default value is the fee: an amount such as `25`, or a percentage of the invoice written `1%`.

With the setting **Add wire fee dynamically** on (Server Settings, **Credit Card - payments**, off by default):

* Invoices are closed without a wire fee.
* The fee is added **once** to the invoice when the buyer chooses **Pay by wire transfer** on the [Billing & Payments](../website/billing.md) page and confirms. Scanning the wire QR code of the invoice opens that confirmation; the scan alone changes nothing.
* The invoice stays closed; its total, its balance and the exports follow, as for the card fee.
* VAT or sales tax on the wire fee follows the **Wire fee** charge, as for every additional charge.

## The payment way of a client and of an invoice

A client has a **Preferred payment way** (client page, next to the default payment method): credit card, wire transfer, cheque or cash, or no preference.

| Preferred payment way | When an invoice of the client is closed |
| :--- | :--- |
| **Credit card** | The invoice gets the percentage **Credit card fee**, as the bulk action adds it. |
| **Wire transfer** | The invoice gets the **Wire fee** (with **Add wire fee dynamically** on). |
| **Cheque or cash**, or no preference | No fee. |

The invoice keeps its own **payment way**, which starts from the client's preference. On the website the buyer can change it for an invoice that is not paid:

* **Pay by wire transfer** adds the wire fee.
* **I will pay by cheque or cash** takes the wire fee off, and the card fee that came from the preference. The website then hides the card payment for that invoice.
* **Pay by card instead** takes the wire fee off; the card fee comes with the card payment.

The invoices list of the website shows the choice and the total due after each change.

## The payment section of the invoice

With the setting **Print the payment QR code on the invoice** on (Server Settings, **Credit Card - payments**, off by default), the default invoice template prints a payment section on an invoice with a balance due:

![The payment section of an invoice: the QR code, the note that it is valid 7 days, and the total due by check or bank transfer and by credit card](../assets/screenshots/cc-fee-invoice-payment-section.png)

* The **QR code** logs the buyer in to the website and opens the invoice on the billing page, with no password to type.
* With **Add wire fee dynamically** on, a **second QR code** is printed for the wire transfer: it opens the same invoice on the confirmation of the wire fee. The section then also prints the total due by wire. An invoice that already carries the wire fee prints one code.
* The code is **valid 7 days** from the day the PDF was made, and the invoice says so beside the code. After that, the buyer lands on the login page and logs in the usual way. An invoice printed or sent again carries a new code.
* The **totals** are printed when a fee is added dynamically: the total due without a fee, the total due by card (the fee calculated on the whole balance) and the total due by wire.
* When the buyer has no account on the website, the code opens the billing page without logging in.
* The section is printed only on a site that takes card payments on the website (Authorize.Net is set up).
* The section is part of the default invoice template. A site with its own invoice template does not get it.

## The notice boxes of the invoice

Four texts can be printed on the default invoice, each in a box of the same design as the payment section, with an icon in place of the QR code. They are set per language in the Server Settings, section **Invoice PDF**:

| Setting | Box title | Email token |
| :--- | :--- | :--- |
| **General payment notice** | Payment | `!payment-notice` |
| **No fee instruction** | Pay without a fee | `!no-fee-instruction` |
| **Sales tax policy** | Sales tax policy | `!sales-tax-policy` |
| **Shipping information** | Shipping information | `!shipping-information` |

* A notice without a text prints no box. A language without a text uses the English one.
* The texts accept the tokens of the bottom notice (`@sale-title`, the client tokens, `[@grandTotal * 2]`) and the payment tokens below.
* **Display notices on top of invoice PDF** (off by default) prints the payment section and the notice boxes above the lots, under the auction date and the top notice, instead of under the totals.
* **Split invoice totals to second page** (off by default) gives the payment section and the notice boxes a page of their own. With the notices on top, the first page holds the auction date, the top notice and the boxes, and the address, the invoice details, the lots and the totals start on the second page. Without it, the boxes are printed on a new page after the totals. The lots and the totals are never separated.
* **Repeat the logo and the title on every page of the invoice** (off by default) prints the logo, the tag line and the title at the top of every page.

## Payment tokens for the invoice email

The invoice email template (and the notices above) can use these tokens:

| Token | Meaning |
| :--- | :--- |
| `@total-due` | The balance due of the invoice. |
| `@total-due-card` | The total due by credit card, its fee included (when the card fee is added at payment). |
| `@total-due-wire` | The total due by wire transfer, its fee included (when the wire fee is on). |
| `@cc-fee-rate`, `@wire-fee` | The card fee in percent; the wire fee. |
| `@payment-url` | The link that logs the buyer in (valid 7 days) and opens the invoice on the billing page. |
| `@payment-url-wire` | The same link, opened on the wire transfer. |
| `!payment-button` | A **Pay Securely Online** button to `@payment-url`. |
| `!payment-notice`, `!no-fee-instruction`, `!sales-tax-policy`, `!shipping-information` | The four notices; all but the payment notice come under a rule and their title. A notice without a text gives nothing. |

The default **Invoice** email template of a new site uses them: greeting, the sale, the total due, the payment notice, the button, then the sales tax policy and the shipping information. It exists in English, German, French, Dutch, Hebrew and Chinese. A site that already has its Invoice template keeps it; add the tokens to it by hand.

The one-click link of the [FFL dealer request](../ffl/invoices-and-buyer-request.md) email is valid 7 days too.

## See also

* [Billing & Payments](../website/billing.md): the buyer's page on the website.
* [Bank Deposit Log and Card Payments](deposit-log-and-card-payments.md): every card payment and attempt.
