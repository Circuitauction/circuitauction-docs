# Campaign Results

Open a campaign to see what happened to it: **Address/ Mailing lists**, tab **Email campaigns**, then click the title of the campaign. The tab lists the campaigns with their status and their main numbers; choose **All lists** in the **List** selector to see the campaigns of every list.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-results/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-results/final.mp4">Download the video</a>.</video>

![The page of a sent campaign: the numbers, the opens and clicks over time, and the links clicked](../assets/screenshots/email-campaign-results.png)

## The numbers

| Number | Meaning | The percentage is a share of |
| :--- | :--- | :--- |
| **Recipients** | Clients the email was meant for (the skipped ones are not counted). | |
| **Delivered** | Emails accepted by the mail server of the client. | the emails sent |
| **Opened** | Clients who opened the email at least once. | the emails delivered |
| **Clicked** | Clients who clicked at least one link. | the emails delivered |
| **Bounced** | Emails refused for good: the address does not exist or the domain is wrong. | the emails sent |
| **Unsubscribed** | Clients who unsubscribed from this email. | the emails delivered |
| **Spam complaints** | Clients who reported the email as spam. | the emails delivered |

**Opens are an estimate.** An open is noticed when the mail program loads the pictures of the email. Some programs load them by themselves, which counts opens that did not happen, and others block them, which hides real ones. Use the number to compare campaigns, not as an exact count. Clicks are exact.

## Opens and clicks over time

The two charts show the opens and the clicks hour by hour over the first two days. They tell you when your clients read their email, which helps to choose the hour of the next campaign.

## Links clicked

Each link of the email, with the number of **Clicks** and the number of **People** who clicked it. One client who clicks the same link three times counts for three clicks and one person.

## Recipients

![The Recipients table of a campaign with the status of each email](../assets/screenshots/email-campaign-recipients.png)

The **Recipients** table lists every client of the campaign: the client (a link to the client page), the email address, the **Status**, when the email was first **Opened**, the number of **Clicks** and a **Detail**. Use the selector at the top right to show one status only.

| Status | Meaning |
| :--- | :--- |
| **Waiting** | The email did not leave yet. |
| **Sent** | The email left; nothing more is known yet. |
| **Delivered** | The mail server of the client accepted it. |
| **Opened** | The client opened it. |
| **Clicked** | The client clicked a link. |
| **Temporary bounce** | The mail server could not take it for now, for example a full mailbox. It may still be delivered. |
| **Bounced** | The mail server refused it for good. The **Detail** column gives its reason. |
| **Marked as spam** | The client reported the email as spam. |
| **Unsubscribed** | The client unsubscribed. |
| **Failed** | The email could not be sent. The **Detail** column says why. |
| **Skipped** | The client was on the list but did not get the email. The **Detail** column gives the reason; see [Check who receives it](create-and-send-a-campaign.md#check-who-receives-it). |

## What to do with bounces

An address that **bounced** is left out of your next campaigns, so that your emails keep arriving in the inboxes of the other clients: mail services distrust a sender who keeps writing to addresses that do not exist.

1. Show the status **Bounced** in the Recipients table.
2. Read the **Detail**: it usually says that the mailbox does not exist.
3. Open the client and correct the email address, or ask the client for the right one.

A client who **marked an email as spam** is left out of the next campaigns too.
