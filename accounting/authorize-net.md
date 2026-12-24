# Card Payments with Authorize.Net

With Authorize.Net connected, staff charge a buyer's card from the backoffice: one invoice at a time on the invoice page, or many invoices at once with a bulk action. You can also save a card for a buyer who gives it by phone.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/authorize-net-payments/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/authorize-net-payments/final.mp4">Download the video</a>.</video>

| I want to | Where |
| :--- | :--- |
| Save a card for a buyer | The invoice, **Transactions** panel, **Add New Payment Method** |
| Charge one invoice | The invoice, **Transactions** panel, **Pay Now** |
| Charge many invoices | The Invoices page, **Batch actions**, **Process payment** |
| See which invoices were not paid | The Invoices page, filter on the tag **Payment Failed** |

Buyers can also save cards and pay by themselves on the website: see [Billing & Payments](../website/billing.md).

## Before you start

The account is set once, in the Server Settings, section **Credit Card - payments**, under **Authorize.net Integrating Credentials**: the **API Login ID**, the **Transaction Key** and the **Public Client Key** of your Authorize.Net account. Without the public client key, the card form does not show on the invoices.

The card form is in the **Transactions** panel of a bidder invoice. The panel shows when the invoice is **finished**. To take payments on open invoices too, tick **Allow Transaction on unfinished Bidder Orders.** in the invoice and tax section of the Server Settings.

## Add a card for a customer

Use it when a buyer gives you a card by phone or at the counter.

1. Open an invoice of the buyer, then the **Transactions** panel.
2. Click **Add New Payment Method**.
3. Type the card number, the expiry date and the CVV. Check the first and last name on the card.
4. Choose the **Billing address**. The customer's default address is already chosen. A customer without an address gets empty address fields to fill in.
5. Tick **Make it the customer's default card** if it should be. It is already ticked for the first card.
6. Click **Add Payment Method**.

![The Add New Payment Method form: card number, expiry date, CVV, name, billing address and the default card box](../assets/screenshots/authorize-net-add-card.png)

The message *The card is saved and selected for this payment* confirms it. **Nothing is charged yet.**

* The card number goes straight to Authorize.Net and is saved on the customer's profile there. Circuit never stores it: afterwards you only see the card type and the last four digits.
* The first card creates the customer's Authorize.Net profile. The message *Customer profile ID is required. Add first card to create profile.* only means that the customer has no card yet.
* The card stays saved for the next invoices, and for the bulk action.

## Pay from the invoice page

1. Open the invoice, then the **Transactions** panel.
2. Choose the **Credit Card**. Check it when the customer has several: the default card is not chosen for you.
3. Check the **Amount to Charge**. It is the amount due. Type a lower amount for a part payment; more than the amount due is refused.
4. Click **Pay Now**.

![The card and the amount to charge on the invoice, with the Pay Now button](../assets/screenshots/authorize-net-charge.png)

When the card is approved, **Payment Successful!** shows with the transaction ID and the authorization code, and the payment is added to the transactions of the invoice.

![Payment Successful, and the payment recorded as a transaction of the invoice](../assets/screenshots/authorize-net-paid.png)

When it is refused, **Payment Failed!** shows with the reason of Authorize.Net, and the invoice stays due.

## Bulk payment

**Process payment** charges the saved card of each selected invoice, for the whole amount due.

1. Open the **Invoices** page and filter the list, for example on the sale.
2. Tick the invoices, or the box in the header to take every invoice of the filtered list, **the other pages included**.
3. Open **Batch actions**. Under **Payments**, tick **Process payment**.
4. Tick **Validate Released** as well if you use the release tags: they are then checked again after the payment.
5. Check the number of **invoices selected**, then click **Apply**.

![Batch actions with Process payment and Validate Released ticked, and five invoices selected](../assets/screenshots/authorize-net-bulk-process-payment.png)

The invoices are charged in the background, one task per invoice. The tags appear on their own; reload the page after a moment to see the amounts paid as well.

> **Which card is charged?** The customer's **default** card. When no card is the default, the one added last.

If you tick other actions in the same run, the credit card fee and the shipping cost are added **before** the payment, so the card is charged for them too. The email is sent after it. If adding the shipping cost fails, the payment is not tried, so the buyer is not charged an incomplete total.

## The tags of a bulk payment

Each invoice gets **one** of these tags. A new run replaces the tag of the run before, except **Payment On Hold** and **Payment Not Recorded**: those invoices are not charged, and keep their tag.

| Tag | What happened | What to do |
| :--- | :--- | :--- |
| **Payment Processed** | The card was charged and the payment is on the invoice. | Nothing. |
| **Payment On Hold** | Authorize.Net keeps the payment for review. The card is neither charged nor declined yet, and the invoice stays unpaid. | Approve or decline it at Authorize.Net. See [When a payment is on hold](#when-a-payment-is-on-hold). |
| **Payment Skipped** | Nothing was charged: the invoice has nothing due, or it is not a bidder invoice. | Nothing. |
| **Payment Failed** | The payment did not go through: the card was declined, the customer has no saved card, or Authorize.Net gave an error. | Open the invoice and read the reason. See [When a payment failed](#when-a-payment-failed). |
| **Payment Not Recorded** | Rare: the card **was charged**, but the payment could not be saved on the invoice. | Do not charge the card again. Find the charge at Authorize.Net, add it to the invoice with **Add New Transaction**, then take the tag off. Until then, a bulk payment leaves the invoice alone. |

![The invoices list after a bulk payment, with the tags Payment Processed, Payment Skipped and Payment Failed](../assets/screenshots/authorize-net-bulk-tags.png)

These tags can come with them:

| Tag | When |
| :--- | :--- |
| **Released** | With **Validate Released**: the invoice passes all the release checks. |
| **Not Released: Not Paid**, and the other **Not Released: ...** tags | With **Validate Released**: a check failed; the tag names it. |
| **CC fee blocked - order closed** | **Add CC Fee** was ticked, but the invoice is closed: the fee was not added. The payment is still made, without the fee. |
| **Shipment failed**, **Shipment skipped - over weight**, **Shipment skipped - partial pickup**, **Shipment skipped - split shipments** | **Add shipping cost** was ticked and could not be done. **The payment was not tried**, and the invoice gets no payment tag from this run. |

To find the invoices again, use **Filter by order tags** on the Invoices page.

### When a payment is on hold

The fraud filters of your Authorize.Net account can keep a payment for review, for example after many charges in a short time. The payment is then in the **Transactions** panel with the status **On hold**, and:

* it does **not** count as paid: the balance stays open, and the invoice is not released;
* the amount cannot be charged a second time, neither from the invoice, in bulk, nor by the buyer on the website;
* no payment reminder is sent to the buyer.

A buyer who pays on the website sees **Payment on hold**, with the request not to pay the invoice again.

![An invoice with a payment on hold: the message after Pay Now, and the payment with the status On hold](../assets/screenshots/authorize-net-on-hold.png)

Approve or decline the payment in your Authorize.Net account. Circuit Auction asks for the result every hour. You can also get it at once with [Read card statuses](bank-reconciliation.md#read-card-statuses). Then:

| At Authorize.Net | On the invoice |
| :--- | :--- |
| Approved | The payment becomes **Success**, the balance is paid, and the tag becomes **Payment Processed**. |
| Declined, voided or expired | The payment becomes **Failed**, and the tag becomes **Payment Failed**. You can charge the invoice again. |

The tag is also set for a payment made on the invoice page or on the website.

### When a payment failed

Open the invoice. The failed attempt is in the **Transactions** panel, with the status **Failed**, the amount 0 and the reason:

![A failed payment on the invoice, with the reason: This transaction has been declined](../assets/screenshots/authorize-net-failed.png)

| Reason | What to do |
| :--- | :--- |
| *This transaction has been declined.* | Ask the buyer for another card, add it, and charge the invoice again. |
| *No Authorize.Net customer profile for client ...* | The buyer has no saved card. Add one, or ask the buyer to add it on the website. |
| *No answer from Authorize.Net*, or another message starting with *Exception* | **Look for the charge at Authorize.Net before you try again.** The card may have been charged. |

You can run **Process payment** again on the invoices tagged **Payment Failed**: an invoice paid in the meantime is skipped.

## Good to know

* **No credit card fee is added by itself** on a card charged by staff, also with [Add CC fee dynamically](credit-card-fee.md) on. Add the fee to the invoice first if you want it.
* **Every attempt is listed**, failed ones included, on the [Card payments](deposit-log-and-card-payments.md#card-payments) tab of Import Accounting.
* Deleting a payment line in the backoffice gives no money back.

## See also

* [Credit Card Fee, Wire Fee and PayPal Fee](credit-card-fee.md)
* [Bank Deposit Log and Card Payments](deposit-log-and-card-payments.md)
* [Bank Reconciliation](bank-reconciliation.md)
* [Automatic tags](../understanding-automatic-tags.md)
