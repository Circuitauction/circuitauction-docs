# Email Campaigns

An email campaign sends one email to every client of a list, and then shows you what happened to each email: delivered, opened, clicked or bounced. You use it to announce a sale, to tell your clients that the catalogue is online, or to publish the results.

A campaign is made of three things you already know:

| Part | What it is | Where |
| :--- | :--- | :--- |
| **List** | A saved selection of clients: by tag, country, zone, buyers or consignors of a sale, and more. The same lists are used for mailings by post. | **Address/ Mailing lists** in the main menu |
| **Template** | The subject and text of the email, per language, with tokens such as the client name. | **Email Templates** in the main menu, group **Email campaigns** |
| **Campaign** | One template sent to one list, with its results. | **Address/ Mailing lists**, tab **Email campaigns** |

![The Email campaigns tab: the list selector, the Create email campaign button and the campaigns of the list](../assets/screenshots/email-campaigns-tab.png)

## The usual flow

1. [Build the list](mailing-lists.md) of clients, or pick one you already have.
2. Write the email as a template with the target **Email Campaign**. See [Create and Send a Campaign](create-and-send-a-campaign.md#write-the-email).
3. [Create the campaign](create-and-send-a-campaign.md), check who receives it, look at the preview and send yourself a test.
4. Send it now or schedule it.
5. [Read the results](campaign-results.md): who opened, who clicked, which addresses bounced.

## Key ideas

| Term | Meaning |
| :--- | :--- |
| **Type of email** | What the email is about: *Auction announcements*, *Catalogue online*, *Results* or *News and offers*. Every campaign has one. |
| **Recipient** | A client of the list in a campaign. The recipients are fixed at the moment the campaign is sent: a client who joins the list afterwards does not get that campaign. |
| **Skipped** | A client of the list who does not get the email, with the reason: no email address, emails blocked, an address that bounced before, and so on. |
| **Bounce** | An email the mail server of the client refused. An address that bounced is left out of your next campaigns. |
| **Draft** | A campaign that was not sent yet. Only a draft can be changed. |

## Good to know

- A campaign is sent to the **email address of the client** (the first one), never to the secondary address.
- Each client gets the email in **their own language** when the template is translated into it, otherwise in the default language of your site.
- Emails leave in small batches, so a large campaign takes a while: about an hour and a half for 50,000 clients. You can follow the progress on the campaign page and pause it at any time.
- Invoices, statements and the other emails of the system are not campaigns. They can report their own delivery status; see [Delivery of the Backoffice Emails](email-delivery.md).
- **Demo and test sites never email your clients.** On such a site a campaign only reaches the addresses of your own team; the other clients are shown as skipped, with the reason *Not allowed on a test site*.
- Every campaign email carries an **unsubscribe link**, and a client can stop one type of email or all of them. See [Email Preferences and Unsubscribe](email-preferences.md).
- An email sent from the batch actions of the **Clients** list to ten clients or more is sent as a campaign. See [From the clients list](create-and-send-a-campaign.md#from-the-clients-list).
- An **automatic campaign** sends each client the lots of a sale that suit them. See [Automatic Campaign for a Sale](automatic-campaign.md).
