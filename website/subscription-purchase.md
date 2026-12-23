# Purchase Subscription

**Selector:** `#subscription-purchase` &nbsp;•&nbsp; *one per page*

## What it does

Displays the available subscription plans as a grid (ordered by price), each with its name, price and description. The bidder picks a plan, confirms in a summary modal, and is taken to billing to complete the purchase. Visitors who aren't logged in are prompted to sign in first.

## How to add it

```html
<div id="subscription-purchase" class="circuit-user-ui"></div>
```

## Options

None.

## In the backoffice

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Download the video</a>.</video>

* The subscription types are the items of the subscriptions sale: open that sale and its **Subscription types** tab. Each type has a title, a price, a number of months (12 when left empty) and a description.
* A purchase creates an invoice for the client with one line, the subscription. The client pays it from the billing page.
* Once the invoice is paid in full, it is closed, the client card gets the subscription and its end date, and the client receives a confirmation email with the paid invoice. The months are added to a subscription that is still running.
* A refund does not take the subscription back.

![Two subscription types with their price and number of months](../assets/screenshots/subscription-types.png)

## See also

- [Magazine Subscription](website/subscription-magazine.md) — the content a subscription unlocks
