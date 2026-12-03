# Email Preferences and Unsubscribe

A client chooses which emails they receive, one type at a time. You see and change the choice on the client page; the client changes it through the unsubscribe link of any campaign email.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-email-preferences/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-email-preferences/final.mp4">Download the video</a>.</video>

## The types of email

| Type | What it covers |
| :--- | :--- |
| The types of your campaigns | *Auction announcements*, *Catalogue online*, *Results*, *News and offers*, and any type you add. Every campaign has one. |
| **Operational notices** | The emails the system sends by itself from its standard templates: outbid notices, payment reminders, shipment tracking, the answer to a credit request or to a question about a lot. |
| **Bid confirmations** | The confirmation sent when the client places a bid. |

Invoices, statements, and the emails that give access to the account (registration, email confirmation, password, login) have no type. They are always sent, unless the client blocked all emails. The same goes for an email you write yourself to one client.

## On the client page

1. Open the client. In the **Client** tab, find the block **Emails this client receives**.
2. Untick a type to stop sending it to this client. Tick it to allow it again.
3. Tick **Block all emails** to send this client no email at all, except password emails.

Each change is saved at once. **Changes** lists who changed what and when, and whether it came from staff or from the unsubscribe link.

## What the client sees

Every campaign email ends with the line *Unsubscribe or choose which emails you receive*.

1. The link opens the client's email preferences on your website. No login is needed.
2. The type of the email the client came from is already unticked.
3. The client ticks or unticks what they want and clicks **Save**.

Some mail programs show their own **Unsubscribe** button next to the sender. One click on it stops the type of that email, without opening the page.

In a campaign template, the token `@unsubscribe-url` puts the link where you want it. Without the token, the line is added under the text.

## What happens next

- A campaign **skips** the clients who stopped its type. They are listed under **Who receives it** and in the recipients with the reason *Unsubscribed from this type of email*.
- The campaign the client unsubscribed from counts them under **Unsubscribed**. See [Campaign Results](campaign-results.md).
- An automatic email of a type the client stopped is not sent to them.

## Check the page

On the client page, **Open this client's unsubscribe page** opens the page exactly as that client sees it. Use it on a demo client: what you change on the page is saved for the client.
