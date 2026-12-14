# Delivery of the Backoffice Emails

The emails your backoffice sends by itself (invoices, consignment statements, bid confirmations, notifications and reports) can report what happened to them: delivered, opened, bounced. You see the result in the **Messages** lists and on a page of its own, **Email delivery**, and an address that does not exist is blocked for you.

Circuit Auction switches this on for your site. Until then these emails are sent through the previous email service, with no feedback, and the pages below show no status.

## Delivery status in the Messages lists

Each email shows a **Delivery** status in the Messages list of the main menu, in the **Messages** tab of a client and on the consignment page.

| Status | Meaning |
| :--- | :--- |
| **Sent** | The email left; nothing more is known yet. |
| **Delivered** | The mail server of the client accepted it. |
| **Delayed** | The mail server did not take it yet; it keeps trying. |
| **Soft bounce** | The mail server could not take it for now, for example a full mailbox. It may still be delivered. |
| **Opened** | The client opened it. |
| **Bounced** | The mail server refused it for good: the address does not exist or the domain is wrong. |
| **Complaint** | The client reported the email as spam. |

![The Messages tab of a client with the Delivery column: Opened, Delivered, Delayed, Temporary bounce, Sent and Bounced](../assets/screenshots/email-delivery-column.png)

Click the status to see what happened to the email and when.

![The events of an email: sent, delivered and opened, each with its time](../assets/screenshots/email-delivery-events.png)

## The Email delivery page

**Email delivery**, in the main menu next to **Messages**, lists the emails with their status. By default it shows the emails that **bounced** or got a **complaint**, which are the ones that need your attention. The quick filters **Bounced**, **Opened**, **Delivered** and **All** change the list.

![The Email delivery page with the quick filters and the emails that bounced or got a complaint](../assets/screenshots/email-delivery-page.png)

## When an email bounces

When an email bounces for good, the address does not exist, and the system acts for you:

- the client is set to **Block all emails**, so that nobody writes to the dead address again;
- the client gets the tag **Bounced email**;
- a note on the client says which address bounced and when.

To fix it:

1. Open the client and correct the email address, or ask the client for the right one.
2. Untick **Block all emails**.
3. Remove the tag **Bounced email**.

Nothing is unblocked by itself. A temporary problem, such as a full mailbox, does not block the client.

## Good to know

- **Opens are an estimate.** An open is noticed when the mail program loads the pictures of the email; some programs load them by themselves and others block them. See [Campaign Results](campaign-results.md#the-numbers).
- Only **opens** are tracked. The links of these emails are left as they are, so payment links in an invoice always work.
- The copy sent to the address of **BCC all sent emails** is never counted as an open.
- **Replies** go to the person who sent the email, as before. The email itself comes from the administrative address of your house.
- **Demo and test sites** only email the addresses of your own team.

## Units per month

These emails are counted per month, as the campaign emails are: one client who received 1 to 10 of them in a calendar month is one unit, 11 to 20 are two units. They have a counter of their own, with a monthly plan, separate from the units of the campaigns.

There is no hard limit: an email is never held back because of its volume. Units above your plan are extra units, billed with the invoice of the following month.

Contact Circuit Auction to switch the delivery status on for your site.
