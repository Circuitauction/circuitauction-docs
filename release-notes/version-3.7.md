# Version 3.7

Upcoming release. Version 3.7 brings FFL compliance for auction houses that sell firearms in the United States: firearm lots ship to a licensed dealer only, the buyer names their dealer on the website, the dealer's licence and address are checked before a parcel leaves, and the house's bound book is kept up to date.

Version 3.7 also adds **email campaigns**: one email sent to every client of a list, in the language of each client, with its results per client: delivered, opened, clicked or bounced.

## FFL (Firearms)

The FFL feature is an optional module, switched on per site. The full guide is in [FFL (Firearms)](../ffl/README.md).

### Dealer licences on the client

A new **FFL** tab on the client page lists the dealer licences the client may use, each with its status: *Valid*, *To review*, *Address not checked*, *Expired* or *Inactive*.

- A licence is on file once and can be linked to several clients.
- **Check now** looks the licence up in EZ, the house's bound book system, and updates the licensee, the address and the expiry date.
- Licences in use are looked up again every day; one that is no longer valid becomes *Inactive* and the parcels going to that dealer are flagged.

See [Dealer Licences](../ffl/dealer-licences.md).

### FFL box and firearm lots on the invoice

- A lot whose **Type** is ticked **Requires FFL** is a firearm lot. It carries an icon in the lot column of the invoice.
- The invoice shows an FFL box: the buyer's dealer, its status, and what is missing.
- An invoice with firearm lots is released only with a valid licence, or a pickup. A mixed invoice becomes **Partially Released**: its other lots may ship while the firearm lots wait for the dealer.
- The invoice lists its lots by destination: to the FFL dealer, to the buyer, picked up, and not shipped yet.

See [Invoices and the Buyer's Dealer](../ffl/invoices-and-buyer-request.md).

### The buyer names their dealer on the website

- When an invoice needs a dealer, the buyer gets an email with a one-click link to their account, a task **FFL required** is created and the invoice is tagged **FFL requested**. Reminders follow, and the emails are listed under **Emails and Documents** on the invoice.
- In **My Account**, a new **FFL dealer** section lets the buyer add a dealer by its FFL number, attach a copy of the licence, and choose for each invoice a dealer or **pickup at the auction house**.
- The buyer types the FFL number only: the licensee, the address and the expiry date are loaded and shown read-only.

### FFL shipments

- Firearm lots go in an **FFL shipment**, addressed to the dealer and never to the buyer. The other lots of the invoice, ammunition included, go in a normal shipment to the buyer.
- Both shipments are created with the invoice, and the FFL box can create the ones that are missing.
- A shipment that is not an FFL shipment or a pickup refuses firearm lots.
- A lot Type ticked **USPS only** (Pistol and Revolver by default) limits the carriers offered.
- **Morning address validation**: an FFL shipment due today or tomorrow cannot get a label or leave before that morning's check of the dealer's licence and address has passed. **Validate now** and **Use the new address** handle the exceptions.
- **Dealer packing slip**: one page per FFL shipment, with serial numbers and no prices; several at once from the Shipments page.
- The **Shipments** page has an **FFL only** view with counters by stage, stage and idle filters, and the actions of each row.
- The summary strip of an FFL shipment on the **Shipping & Packing** tab shows the dealer, the licence, the address validation and the bound book state.

See [FFL Shipments](../ffl/ffl-shipments.md).

### The bound book

- Firearm lots are logged in the bound book from the consignment (**Log in bound book**), or automatically when the consignment is marked received.
- They are logged out when the carrier scans the parcel, or at a pickup with the Form 4473 reference.
- Each lot shows its inventory state; the items list has a new **Inventory (FFL)** column and filter.
- A new **FFL bound book** page lists every line and what needs attention: failed lines, lines pending for more than a day, lots that left but are still in the book, lots not logged in, and labelled parcels the carrier never scanned.

See [The Bound Book](../ffl/bound-book.md).

### Settings

A new **FFL** tab in the Server Settings holds the connection to EZ (off, dry run, live or demo), the times of the daily checks, the buyer request emails and the house's own licence. See [FFL Settings](../ffl/ffl-settings.md).

## Email campaigns

Start with the [overview of email campaigns](../email-campaigns/README.md): what a campaign is made of, the usual flow and the terms used on the pages.

### Address/ Mailing lists: one page, three tabs

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-mailing-lists/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-mailing-lists/final.mp4">Download the video</a>.</video>

![The Client list tab: the list selector and the clients of the list with their email address](../assets/screenshots/mailing-lists-client-list.png)

The **Address export** page is now called **Address/ Mailing lists** and has three tabs:

- **Exports**: create a list with filters and see every list that was built, as before.
- **Client list**: the clients of one list, with their email address next to the postal address. Click the title of a list in **Export History** to open it here, or choose it in the **List** selector. Clients are added and removed by hand on this tab.
- **Email campaigns**: the campaigns sent to a list, and the **Create email campaign** button.

See [Lists of Clients](../email-campaigns/mailing-lists.md).

### Campaign templates

![The Email Templates page with the Email campaigns group open and a campaign template selected](../assets/screenshots/email-templates-campaign-group.png)

The email of a campaign is written on the **Email Templates** page, as a template with the new target **Email campaigns**. It has a subject and a body per language, and tokens such as the client name that are replaced for each client. The campaign templates have their own group in the list of templates.

See [Write the email](../email-campaigns/create-and-send-a-campaign.md#write-the-email).

### Create a campaign and check who receives it

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-setup/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-setup/final.mp4">Download the video</a>.</video>

![A draft campaign: name, type of email, template, sender, and who receives it](../assets/screenshots/email-campaign-setup.png)

A campaign is one template sent to one list. A new campaign is a **Draft** until it is sent:

- Give it a name, a **type of email** (*Auction announcements*, *Catalogue online*, *Results* or *News and offers*) and a template. The sender name and the reply-to address can be changed for one campaign.
- **Who receives it** counts the clients of the list, how many will get the email, and why the others are skipped: no email address, *Block emails* ticked on the client, an address that bounced before, two clients with the same address, and so on.
- The email goes to the first email address of the client, never to the secondary one.

See [Create and Send a Campaign](../email-campaigns/create-and-send-a-campaign.md) and [Check who receives it](../email-campaigns/create-and-send-a-campaign.md#check-who-receives-it).

### Preview, test, send or schedule

![The preview of the email, the test address and the Send block](../assets/screenshots/email-campaign-preview-send.png)

- **Show preview** displays the email as a client of the list gets it, in the language you choose.
- **Send test** sends it to your own address; the subject starts with *[Test]*.
- **Send now** asks you to confirm with the number of clients and the name of the list. **Schedule** sends the campaign by itself at the date and time you pick.
- While a campaign is being sent, the page shows the progress. **Pause**, **Resume** and **Stop the campaign** act on the emails that did not leave yet.
- A campaign pauses itself when too many of its emails bounce, to protect the reputation of your sender address.

See [Preview and test](../email-campaigns/create-and-send-a-campaign.md#preview-and-test), [Send or schedule](../email-campaigns/create-and-send-a-campaign.md#send-or-schedule) and [While it is being sent](../email-campaigns/create-and-send-a-campaign.md#while-it-is-being-sent).

### Campaign results

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-results/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-results/final.mp4">Download the video</a>.</video>

![The page of a sent campaign: the numbers, the opens and clicks over time, and the links clicked](../assets/screenshots/email-campaign-results.png)

The page of a sent campaign shows what happened to it:

- The numbers: recipients, delivered, opened, clicked, bounced, unsubscribed and spam complaints, each with its percentage.
- **Opens and clicks over time**, hour by hour over the first two days.
- **Links clicked**: each link of the email with its clicks and the number of people who clicked it.
- **Recipients**: every client of the campaign with the status of their email, when it was opened, the number of clicks and, for a bounce or a skipped client, the reason.

An address that bounced, and a client who marked an email as spam, are left out of the next campaigns.

See [Campaign Results](../email-campaigns/campaign-results.md) and [What to do with bounces](../email-campaigns/campaign-results.md#what-to-do-with-bounces).

### Emails per month

![The Email campaigns tab: the emails of the month, the list selector and the campaigns of the list](../assets/screenshots/email-campaigns-tab.png)

Every account includes **1,000 emails per calendar month**; a paid plan raises the number. Every email counts, the test emails too.

- **Emails this month**, at the top of the **Email campaigns** tab, shows how many emails were sent, how many are left and the limit of your plan. A draft repeats it under **Who receives it**.
- A campaign larger than what is left cannot be sent now: schedule it for next month, send it to a smaller list, or ask Circuit Auction to raise your limit.
- A campaign that is being sent when the limit is reached pauses itself, and can be resumed next month or once the limit is raised.

See [The monthly limit](../email-campaigns/create-and-send-a-campaign.md#the-monthly-limit).

### Good to know

- Campaigns are sent through a mail service of their own. Invoices, statements and the other emails of the system are sent as before.
- **Demo and test sites never email your clients.** On such a site a campaign only reaches the addresses of your own team.
- Sending a campaign to your clients from your live site is switched on together with the unsubscribe page, which lets a client stop one type of email. Until then you can prepare campaigns and send test emails.
- Email campaigns are switched on per site by Circuit Auction, who also set up the sender address of your domain.
