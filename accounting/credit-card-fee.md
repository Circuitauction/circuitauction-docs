# Credit Card Fee, Wire Fee and PayPal Fee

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
* **Pay by PayPal** adds the PayPal fee, and takes the wire fee off. See [PayPal payments](#paypal-payments).
* **Pay by card instead** takes the wire fee and the PayPal fee off; the card fee comes with the card payment.

The invoices list of the website shows the choice and the total due after each change.

## PayPal payments

A buyer can pay an invoice with PayPal, with a fee of its own. It works like the wire fee, and the payment is recorded by itself.

Settings (Server Settings, **Credit Card - payments**):

| Setting | Effect |
| :--- | :--- |
| **Add PayPal fee dynamically** | Invoices are closed without a PayPal fee. The fee is added once to the invoice when the buyer chooses **Pay by PayPal** on the website and confirms, or when the invoice of a client who prefers PayPal is closed. |
| **PayPal account for invoice payments** | The primary email address of your PayPal account. With it, the invoice and its email get a **Pay by PayPal** block, and the website shows the link to PayPal. Empty: no PayPal block. |
| **PayPal sandbox** | The link and the check of the payments use the test site of PayPal. |

The fee is the default value of the additional charge **PayPal fee**, in percent. Without a value it is 5%.

What the buyer does:

1. They click **Pay with PayPal** on the invoice email, or scan the PayPal code of the invoice PDF, or click **Pay by PayPal** on the Billing & Payments page.
2. The website asks them to confirm the PayPal fee. Once confirmed, the fee is on the invoice and the page shows the total due and a **Pay with PayPal** link.
3. The link opens PayPal with your account, the total due, the currency of the site and the invoice number.
4. After paying, PayPal brings them back to the invoice on the website.

Until they pay, the buyer can change their mind: **Pay by card instead**, **Pay by wire transfer** or **I will pay by cheque or cash** take the PayPal fee off.

How the payment is recorded:

* PayPal tells the backoffice about each payment (PayPal calls this IPN). Nothing has to be set in your PayPal account: the address travels in the link.
* The backoffice asks PayPal to confirm every message. Only a confirmed, completed payment to your account, in the currency of the site, for an existing invoice becomes a **PayPal** transaction of that invoice. The same message twice records one transaction.
* The address of each invoice carries a token only the backoffice can make. A request without it is refused.
* The amount PayPal reports is recorded as paid: a lower amount leaves a balance due.
* A refund made in PayPal is not recorded; enter it by hand.
* PayPal must be able to reach the backoffice. On a site it cannot reach, payments are not recorded.

## The invoice PDF

The payment blocks of the invoice (credit card, wire transfer, PayPal), the notice boxes, the totals you can print in a notice and the layout settings have their own page: [The Invoice PDF: Payment Blocks, Notices and Layout](invoice-pdf.md).

## Payment tokens for the invoice email

The invoice email template (and the notices above) can use these tokens:

| Token | Meaning |
| :--- | :--- |
| `@total-due` | The balance due of the invoice. |
| `@total-due-card` | The total due by credit card, its fee included (when the card fee is added at payment). |
| `@total-due-wire` | The total due by wire transfer, its fee included (when the wire fee is on). |
| `@total-due-paypal` | The total due by PayPal, its fee included (when a PayPal account is set). |
| `@grand-total` | The total of the invoice as it is: with the card, wire or PayPal fee when one was added. |
| `@grand-total-no-fee` | The total of the invoice without any payment fee. |
| `@grand-total-cc`, `@grand-total-wire`, `@grand-total-paypal` | The total of the invoice with the card fee, the wire fee, the PayPal fee. |
| `@cc-fee-rate`, `@wire-fee`, `@paypal-fee-rate` | The card fee in percent; the wire fee; the PayPal fee in percent. |
| `@payment-url` | The link that logs the buyer in (valid 7 days) and opens the invoice on the billing page. |
| `@payment-url-wire`, `@payment-url-paypal` | The same link, opened on the wire transfer or on PayPal. |
| `!payment-options` | The payment blocks of the invoice PDF (card, wire transfer, PayPal), each with its total and a button. |
| `!payment-button` | A **Pay Securely Online** button to `@payment-url`. |
| `!email-header` | The logo and the header text of the PDFs, for the top of the email. |
| `!payment-notice`, `!no-fee-instruction`, `!sales-tax-policy`, `!shipping-information` | The four notices. The sales tax policy and the shipping information come under a rule and their title, the no fee instruction under a rule. A notice without a text gives nothing. |

The email template editor lists these tokens under **Available tokens**: click one to insert it.

The default **Invoice** email template of a new site uses them: the header, greeting, the sale, the total due, the payment notice, the payment blocks, then the no fee instruction, the sales tax policy and the shipping information. It exists in English, German, French, Dutch, Hebrew and Chinese. A site that already has its Invoice template keeps it; add the tokens to it by hand.

The one-click link of the [FFL dealer request](../ffl/invoices-and-buyer-request.md) email is valid 7 days too.

## See also

* [Card Payments with Authorize.Net](authorize-net.md): charge a card from the backoffice, one invoice or many.
* [Billing & Payments](../website/billing.md): the buyer's page on the website.
* [Bank Deposit Log and Card Payments](deposit-log-and-card-payments.md): every card payment and attempt.
