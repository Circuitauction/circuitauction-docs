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
* Tick the payments of a bank line: the **Selected** total adds up as you tick. **Clear selected** marks them cleared and can write a deposit batch on them. **Clear all listed** and **Un-clear** too.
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
