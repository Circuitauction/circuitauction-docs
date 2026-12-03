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
| **Unsubscribed from this type of email** | The client stopped this type of email. See [Email Preferences and Unsubscribe](email-preferences.md). |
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

**Send now** stays disabled until the campaign has a template and a type of email, your changes are saved and at least one client can receive the email.

## From the clients list

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-bulk-email-campaign/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-bulk-email-campaign/final.mp4">Download the video</a>.</video>

An email sent from the **Clients** list, with **Batch actions** and **Mass Email**, to **ten clients or more** is sent as a campaign.

1. Tick the clients, or select the whole filtered table.
2. Choose the email template, or write the subject and the text.
3. Choose the **Type of email**. The form asks for it from ten clients on.
4. Click **Send by mass mail**. The page links to the campaign, where you follow the sending and read the results.

Such an email follows the rules of a campaign: it skips the clients who blocked emails or stopped that type, and it carries the unsubscribe link. It cannot carry attachments: link the files in the text instead. With fewer than ten clients, the email is sent as before.

## While it is being sent

The campaign page shows the progress and refreshes by itself.

- **Pause** holds back the emails that did not leave yet. **Resume** continues where it stopped.
- **Stop the campaign** ends it. The emails already sent stay sent; the others will not leave.

The system also protects your sender reputation: a campaign **pauses itself** when too many of its emails bounce (more than 5% once 200 were sent), and says so at the top of the page. Check the list before you resume. If the daily sending limit of your mail service is reached, the campaign waits and goes on by itself.

When the last email has left, the status becomes **Sent**. See [Campaign Results](campaign-results.md).
