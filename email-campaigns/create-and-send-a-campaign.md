# Create and Send a Campaign

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-setup/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-setup/final.mp4">Download the video</a>.</video>

## Write the email

The text of a campaign is an email template whose target is **Email Campaign**.

1. Open **Email Templates** in the main menu.
2. Click **New template**, give it a title and tick **Email campaigns** under **Bundle target**.
3. Write the **Email Subject** and the **Email Body**. Click a token, for example `@client-name`, to insert it: it is replaced for each client when the email is sent.
4. Choose another language at the top of the page to write the translation.
5. Click **Save**.

The templates are listed by type. The campaign templates are in the group **Email campaigns**; click the group to open it.

![The Email Templates page with the Email campaigns group open and a campaign template selected](../assets/screenshots/email-templates-campaign-group.png)

Tips for the text:

- Pictures are inserted with **Insert image**: they are linked in the email, not attached.
- Files attached to a template are **not** sent with a campaign. Link the file in the text instead, for example the PDF of the catalogue.
- Every link of the email is counted when a client clicks it, so give each thing you want to measure its own link.

## Create the campaign

1. Open **Address/ Mailing lists** and click the **Email campaigns** tab.
2. Choose the list in the **List** selector.
3. Click **Create email campaign**. The campaign opens as a **Draft**, named after the list.

## Set it up

![A draft campaign: name, type of email, template, sender, and who receives it](../assets/screenshots/email-campaign-setup.png)

1. **Name**: for your own use, the clients do not see it.
2. **Type of email**: *Auction announcements*, *Catalogue online*, *Results* or *News and offers*.
3. **Template**: the email to send.
4. **From name** and **Reply-to address**: leave them empty to use the ones of your site, or fill them to change the sender for this campaign only.
5. Click **Save**.

## Check who receives it

The block **Who receives it** counts the clients on the list, how many will receive the email, and why the others are skipped:

| Reason | Meaning |
| :--- | :--- |
| **No email address** | The client has no email address, or it is not a valid one. |
| **Does not want marketing email** | *Block emails* is ticked on the client. |
| **No recorded consent** | Your site only emails clients with a consent date, and this client has none. |
| **Address bounced before** | An earlier campaign to this address was refused by the mail server. Correct the address on the client page. |
| **Marked a previous email as spam** | The client reported an earlier campaign as spam. |
| **Same email address as another client** | Two clients share the address: the email is sent once. |
| **Not allowed on a test site** | You are on a demo or test site, which never emails clients. |

The count is made now. The list is read again, and fixed, at the moment the campaign is sent.

## Preview and test

![The preview of the email, the test address and the Send block](../assets/screenshots/email-campaign-preview-send.png)

1. Under **Preview and test**, choose the language and click **Show preview**. You see the email as a client of the list gets it, with the tokens replaced.
2. Enter your own address next to **Send a test to**, choose the language and click **Send test**. The subject of a test starts with *[Test]*.

Read the test in your mail program and click its links before you send the campaign.

## Send or schedule

- **Send now**: the page asks you to confirm, with the number of clients and the name of the list. After you confirm, the email cannot be recalled.
- **Schedule**: pick a date and time next to **or on**, then click **Schedule**. The campaign waits with the status *Scheduled* and leaves by itself. **Back to draft** cancels the schedule.

**Send now** stays disabled until the campaign has a template and a type of email, your changes are saved, at least one client can receive the email, and the campaign fits in [the emails left this month](#the-monthly-limit).

## The monthly limit

Your plan includes a number of emails per calendar month: 1,000 for every account, more with a paid plan. Every email counts, the test emails too. **Emails this month**, at the top of the **Email campaigns** tab, shows how many you sent, how many are left and the limit of your plan. A draft repeats it under **Who receives it**.

- A campaign that is **larger than what is left** cannot be sent now: the page says so and **Send now** is disabled. You can **schedule** it for next month, send it to a smaller list, or ask Circuit Auction to raise your limit.
- When the limit is **reached**, test emails are refused too.
- A campaign that is being sent while the limit is reached **pauses itself** and says why. **Resume** it next month, or once your limit is raised.

The count starts again on the first day of each month. Only Circuit Auction can change the limit.

## While it is being sent

The campaign page shows the progress and refreshes by itself.

- **Pause** holds back the emails that did not leave yet. **Resume** continues where it stopped.
- **Stop the campaign** ends it. The emails already sent stay sent; the others will not leave.

The system also protects your sender reputation: a campaign **pauses itself** when too many of its emails bounce (more than 5% once 200 were sent), and says so at the top of the page. Check the list before you resume. If the daily sending limit of your mail service is reached, the campaign waits and goes on by itself.

When the last email has left, the status becomes **Sent**. See [Campaign Results](campaign-results.md).
