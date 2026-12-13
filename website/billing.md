# Billing & Payments

**Selector:** `#billing-history` (also `#payment-method`) &nbsp;•&nbsp; *one per page* &nbsp;•&nbsp; **login required**

## What it does

The bidder's billing centre, with two tabs:

- **Billing History** — a list of invoices with a status filter (all / pending / overdue / paid), per‑invoice details and PDF links, transaction history, pagination, and a checkout flow to pay selected invoices.
- **Payment Methods** — saved cards (with brand logos), add‑card form (cardholder, number, expiry, CVV, billing address) and edit/delete actions. This tab is hidden when your site uses phone‑only payment.

When the auction house adds the **credit card fee** at payment, the checkout shows the amount, the card fee and the total charged before the buyer confirms a card payment, for example *1,000.00 + card fee (3%) 30.00 = 1,030.00*. The fee follows the amount the buyer chooses to pay; PayPal carries no fee. See [Credit Card Fee](accounting/credit-card-fee.md).

When the auction house charges a **wire fee**, an unpaid invoice offers **Pay by wire transfer** (the fee is added after a confirmation) and **I will pay by cheque or cash** (the fees come off and the card payment is hidden for that invoice). The buyer can change the choice until the invoice is paid.

The **QR code** printed on an invoice logs the buyer in and opens this page. It is valid 7 days; after that the buyer is sent to the login page and logs in the usual way.

The page supports deep links: the URL hash `#payment-methods` opens the Payment Methods tab, while `#billing` (or no hash) opens Billing History.

## How to add it

```html
<div id="billing-history" class="circuit-user-ui"></div>
```

Mounting on `#payment-method` instead renders the same billing centre — useful if you want the URL/anchor to read "payment-method".

## Options

None.

## See also

- [Credit Card Fee](accounting/credit-card-fee.md) — how the card fee is added and shown on the invoice
- [Balance Button](website/balance.md) — a compact "amount due" indicator that links here
</content>
