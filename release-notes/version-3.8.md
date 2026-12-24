# Version 3.8

Upcoming release. Version 3.8 brings the bank and PayPal side of accounting into the backoffice: a new **Import Accounting** page to reconcile the payments with the bank statement, read the deposit and card reports, and load the PayPal activity file. The **Export Accounting** page gets a QuickBooks month-end summary and the monthly Avalara file for all sales at once.

The full guide is in the new [Accounting](../accounting/README.md) section.

Version 3.8 also brings the **Marketing & SEO dashboard**: your sales, your website, search and social media in one place, with AI summaries, a content studio, sale plans and an assistant that can prepare and publish for you.

## Import Accounting

**Import Accounting** is a new page of the sidebar, with five tabs. See [Accounting](../accounting/README.md).

### Bank reconciliation

![The Bank reconciliation tab: the payments with the figures of their invoices, two checks of one deposit ticked](../assets/screenshots/import-accounting-bank-reconciliation.png)

* Every payment received on an invoice, and every payment made on a consignor statement, in one list with the figures of its invoice: sold, tax, adjustments, invoice total, total paid and outstanding.
* Filters for everything a bank line can tell: amount, invoice total, check number, batch, customer, e-mail, method, bank account, gateway status, dates paid, cleared and invoiced, and a **Search anything** box.
* Tick the payments of a bank line: the **Selected** total adds up as you tick. **Clear selected** marks them cleared and can write a deposit batch on them. **Clear all … listed** and **Un-clear** too.
* **Read card statuses** asks Authorize.Net where the pending card payments stand. A voided card payment stops counting on its invoice.
* Record an **exchange difference** on a payment made in another currency.
* A **cut-off date** in the settings: older payments count as cleared, so the list starts on current work.

See [Bank Reconciliation](../accounting/bank-reconciliation.md).

### Bank statement

* Load the CSV file of the bank. Each bank line is matched to the payments it pays in: by check number, by deposit batch, by amount, or by the card payments of one day.
* Nothing is cleared until you apply; a line with several possible matches waits for your choice.

See [Loading a Bank Statement](../accounting/bank-statement.md).

### Bank deposit log and card payments

* **Bank deposit log**: the payments of a date range by batch, type and method, split over hammer, buyer fee, tax, shipping and other charges, with totals at each level. Print it or download it as CSV.
* **QuickBooks journal** of the payments of a date range, whatever the sale: the daily posting of cash.
* **Card payments**: every card attempt of a date range, failed ones included, with its status and error.

See [Bank Deposit Log and Card Payments](../accounting/deposit-log-and-card-payments.md).

### PayPal import

* Load the PayPal activity file (Balance Affecting report). Each payment is matched to its invoice by invoice number or by the payer's e-mail, and recorded for its gross amount.
* Check first: nothing is recorded until you apply. Untick a payment to leave it out, or choose its invoice by hand.
* Payments in another currency are recorded for what they are worth on the invoice, with the amount paid kept.
* Exceptions are listed with their reason and the possible invoices, and download as CSV. A PayPal payment is never recorded twice.
* Every applied import keeps its report. **PayPal import report** shows the files applied over a period, and **E-mail to Shipping** sends the paid invoices to Shipping.
* The former **PayPal import** page is now this tab.

See [PayPal Import](../accounting/paypal-import.md).

### On the payment form

* A **Deposit batch** for every method, and the **Reference (ACH or wire number)** of a bank transfer.
* A card payment held for review at Authorize.Net is recorded as a payment with the gateway status **Pending review**, not as a failed attempt.

## Export Accounting

![Recent exports of Export Accounting: a QuickBooks export with its Month-end summary file](../assets/screenshots/export-accounting-recent-exports.png)

* **QuickBooks month-end summary**: next to the journal of an export, a summary file totalled per period and account, ready for a month-end journal entry in QuickBooks.
* **Avalara, all sales**: tick **All sales** to export every invoice and credit note locked in the lock-date range, from every sale, for the monthly filing.
* The Avalara tab exports invoices and credit notes only.

See [Export Accounting: QuickBooks and Avalara](../accounting/export-accounting.md).

## Settings

The **Bank reconciliation** section of the Server Settings: the cut-off date, the bank account of each payment method, the automatic exchange difference of the PayPal import, and the shipping address of the PayPal report. See [Accounting Settings](../accounting/accounting-settings.md).

## Marketing & SEO dashboard

> Contact Circuit Auction to enable this function. It is subject to extra costs for the AI tokens it uses.

A new **Marketing** link in the sidebar opens the Marketing & SEO dashboard, a page of its own next to the backoffice. Everything is shown for one sale, chosen at the top, compared with an earlier sale.

### The sections

* **Overview**: registrations so far against the comparison sale at the same point, where the new registrants came from, and the pre-sale runway of the sale.
* **Revenue**, **Bidders** and **Consignments**: hammer and sell-through, first-time and returning bidders, and the consignments coming in, with the **win-back segments** (underbidders of the last sale, last-sale bidders not registered yet, clients lapsed for 2 sales or more, interest matches) that open as a list of clients.
* **Geo / local**: where your bidders and visitors are.
* **User flow**, **Search position** and **Technical**: your website's traffic (Google Analytics), its positions on Google (Search Console and keyword tracking), and its speed and health (PageSpeed, Microsoft Clarity, nightly checks of the site).
* **Social**: your Facebook, Instagram, YouTube and Google Business Profile accounts.
* Each section has an **In plain English** summary written by AI: what changed, and what to do next.

### Content studio and publishing

* Write social posts, emails and page text about a sale and its lots with AI, and generate images; every text is a draft until you accept it.
* Schedule an item, or publish it now, to Facebook, Instagram, YouTube, Google Business Profile and email. Links carry tracking tags, so registrations can be traced back to the post or email that brought them.

### Sale plan and weekly digest

* **Sale plan**: targets for registrations, bidders, hammer and consignments, proposed by AI from an earlier sale, and the eight milestones of the pre-sale runway (catalogue online, preview email, video, lot spotlights, viewing, absentee close...), checked by themselves where the backoffice can tell.
* **Next actions**: what to do this week for the sale.
* A **weekly digest** email sums up the week for the team.

### Edit site

Ask for a text change on a page of your website ("change the opening hours on the contact page"). AI proposes the edit, you check it, and it becomes a pull request on your website's repository: the site changes only when it is merged.

### The Assistant

The dashboard has its own Ask AI page, the **Assistant**, which knows the dashboard: open a section, explain a figure, draft a post, propose a plan, email a win-back segment. Changes always wait for your confirmation. See [In the Marketing & SEO dashboard](../ask-ai/actions.md#in-the-marketing--seo-dashboard).

### Settings and permissions

* **Server Settings → Marketing** switches the dashboard on and sets its nightly data refresh.
* The **Settings** page of the dashboard connects the data sources and channels (Google Analytics, Search Console, Meta, YouTube, Google Business Profile, GitHub and others). Keys are kept encrypted and never shown again.
* Two permissions: **View the Marketing & SEO dashboard**, and **Administer marketing connectors, keys and publishing** for the settings.

<!-- release-fragments:start -->

## Fixes and improvements

### Address export

* With a sale selected, the Buyers filter of an address export lists the clients who bought at least one lot, and Underbidders those who bid and won nothing. The count shown is a number of clients. See [Lists of Clients](../email-campaigns/mailing-lists.md).
* Address / Mailing lists has an Interest category filter: pick categories to keep only the clients who have them on their Areas of interest tab. See [Lists of Clients](../email-campaigns/mailing-lists.md).
* Address / Mailing lists can leave out clients who blocked all email or opted out of a selected email type, the same preferences as on the client page. See [Lists of Clients](../email-campaigns/mailing-lists.md).

### Categories

* Typing parts of a category path (for example "stampless registered") now finds the category in every category field: Destinations and Search tags on the item page, the sale lots screens, the address export filters, bulk item update and enquiries.

### Clients

* The Email filter of the clients list now also finds clients who have only a secondary email and no main email.
* The client page has Previous and Next buttons in its header. They follow the sort last used on the Clients list. See [Understanding the Client Page](../client/understanding-client-page.md).
* Merging two clients now checks first whether the merge can finish (for example, active bids on the client being merged away) and stops with a message before anything is moved, instead of failing halfway.

### Consignment statements

* Returning unsold lots to their consignor on an unsold lot return now sets each item to "Returned to Consignor" and locks that status while the lot is on the return; the lot stays listed on its consignment statement. A return made by mistake is undone on the unsold lot return with Actions → "Take back: not returned to the consignor". See [Unsold Lot Returns](../consignment/unsold-lot-returns.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Download the video</a>.</video>

* The consignment statement PDF can list the payments made to the consignor (date, reference, type and amount) under "Payment made", as invoices already do. Turn it on with "Display payments on the statement" on Server Settings → Consignment statement PDF. See [How Consignment Statements are Created](../consignment/how-consignment-statement-are-created.md).
* On the consignment statement PDF, the cheque / bank transfer and unsold lots lines can be shown again, and the lot list can start on a new page. Both are options in Server Settings → Consignment statement PDF, off by default. See [How Consignment Statements are Created](../consignment/how-consignment-statement-are-created.md).

### Consignments

* On a firearms site the consignor contract now lists firearms and other items (optics, knives, ammo, accessories) in two tables. The firearm type is picked from the types of the EZ bound book, the make and caliber from closed lists, with "Other" for a value that is not listed. The consignor can also be found by their client number. See [Consignor Contract](../consignment/consignor-contract.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Download the video</a>.</video>

* The consignment lot list and the consignment confirmation show an icon under the lot number when a lot is withdrawn (red) or under extension (amber), with a short legend under the table. See [Under extension worflow](../items/under-extension-worflow.md).
* Changing the consignment of a knocked-down lot no longer removes the knockdown: the lot keeps its buyer, stays on its invoice and appears as sold on the new consignment's statement.

### Emails and PDFs

* A zero or empty opening price can print "Make an Offer" instead of 0 in bid confirmation emails and bid statements. Turn it on in Server Settings → Emails, PDF, Reports & Contact us → Bids confirmation; it is off by default.
* The "Preview email & PDF" dialog now opens at the top and scrolls inside, so the subject and the start of the email are always visible.

### Invoices

* Additional charges on an item or a client are billed on the buyer's invoice: a new invoice takes the client's open charges, an item put on a new invoice brings its charges, and a charge added later can be put on an open invoice with "Create invoice or add to an open invoice". See [How to Add Additional Charges](../consignment/how-to-add-additional-charges.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Download the video</a>.</video>

* Sites with "Never add the charges of a client to an invoice automatically" turned on keep a client's open charges off new invoices. See [How to Add Additional Charges](../consignment/how-to-add-additional-charges.md).

### Item stickers

* The item label can be printed without the lot number: untick "Print the lot number on the item label" in Server Settings → Item Sticker. It stays printed until you change it.

### Items

* When an item moves to another sale, its images, PDFs and videos can now move to the folder of that sale. Links to the old files keep working for 3 months, or as long as you set. Moving an item to an inventory sale leaves its files where they are.
* The image uploader can now find the sale of each image, PDF and video by the item number in its file name, and shows the uploaded files on the item. A replaced image also gets new thumbnails.
* "Authored by" on an item history now shows the person who made the change, also when the change ran in the background, instead of the person who created the item. Knock-downs from the live auction are still recorded as the Robot user.
* The "Next lot" and "Previous lot" buttons on the item page now stay within the current consignment when you move by position of consignment.

### Live auction

* The clerk screen no longer shows an empty current lot, and reserve bids are no longer counted as bids in the lot and sale statistics.

### Reports

* The Large Lots report can leave out the Pos. column and set how many column blocks each page prints. Both are in Server Settings → Large Lots report; sites that do not change them keep today's report.

### Sales

* In Sale → Sessions, "Lots with additional items" now shows lettered lots correctly, for example 1421A instead of 1421-.
* A sale can be closed for adding lots: tick "Close Sale for adding lots" on the sale. New items are refused with the same message as a finished sale; lots already on the sale can still be edited. See [How to Create a Sale](../sale/how-to-create-a-sale.md).

### Subscriptions

* Clients can buy a subscription on the website: they get an invoice for it, and once it is paid the subscription is added to their client card (extended when one is still running) and they receive a confirmation email with the paid invoice. See [Purchase Subscription](../website/subscription-purchase.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Download the video</a>.</video>


### Translations

* The German buttons of the delete dialog for notes and documents now read "Ja, löschen" and "Nein, nicht löschen".

<!-- release-fragments:end -->
