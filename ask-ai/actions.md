# Finding things and actions

When your administrator has switched on the agent and you have the **Use the Ask AI agent** permission, Ask AI does more than answer: it finds records, opens pages and prepares actions. It never acts on its own: it shows you a plan first.

## Finding and opening

Ask for a client, a lot, an invoice, a sale or a page: "Open the client William Brown", "Find lot 62 in the Memorabilia sale", "Filter the clients list to the approved clients".

- A request to go somewhere comes back as a short **plan** (for example *Find client "William Brown"*). Click **Run plan**.
- The page opens and a pointer shows where you are. The Ask AI panel steps aside while you look; click **Next** to bring it back.
- Lists open with the filter already set, ready to sort, export or open a record.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-find-and-open/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-find-and-open/final.mp4">Download the video</a>.</video>

## Actions you confirm

Ask AI can also change data: create a task for a client, change a status, send an email, record a payment and more. Every action goes through the same steps:

1. You ask: "Add a Payment approval required task for this client, due tomorrow."
2. Ask AI shows a **plan** with the exact values it will use. Nothing has run yet.
3. You click **Run plan**. Steps that only look something up run at once.
4. A step that changes data stops once more on its own button, with the exact values. This is your last check: click it to run the step, or **Cancel** to stop the plan.
5. The step shows its result. Some actions can be undone with **Undo**.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-actions/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-actions/final.mp4">Download the video</a>.</video>

Ask AI knows which record you are looking at: open the client first, then ask for "this client".

## Bulk actions

Requests that touch many records, like a bulk email, are split into steps you can check: first the list (for example the clients list filtered to the approved clients), then the bulk step. Its confirm button names the template and the number of clients, and nothing is sent until you click it.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-bulk-email/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-bulk-email/final.mp4">Download the video</a>.</video>

## In the Marketing & SEO dashboard

The **Assistant** of the [Marketing & SEO dashboard](../release-notes/version-3.8.md#marketing--seo-dashboard), and Ask AI when you ask about marketing, know the dashboard's own actions. They follow the same rules: a plan first, then your confirmation for every step that changes something.

| Ask for | What Ask AI does | Level |
|---|---|---|
| "Open the bidders section for the Memorabilia sale" | Opens a section of the dashboard for a sale. | 2 |
| "Summarise the revenue section" | Gives the plain-English summary of a section: what changed, what to do next. | 2 |
| "How many bidders registered so far?" | Compares the registrations of a sale with the comparison sale at the same number of days before its date. | 2 |
| "How many underbidders of the last sale are there?" | Counts the clients of a win-back segment: underbidders of the last sale, last-sale bidders not registered yet, clients lapsed for 2 sales or more, interest matches. | 2 |
| "Is the sale on track?" | Checks the pre-sale milestones: catalogue published, preview email, video, lot spotlights, viewing, absentee close. | 2 |
| "Draft three posts about the top lots" | Writes social posts, an email or page text with AI and saves it as a **draft** in the content studio. | 3 |
| "Schedule that post for Friday at 10" | Schedules a saved item to be published at a date and time. | 3 |
| "Refresh the Search Console data" | Queues a refresh of one data source (at most once per source and day). | 3 |
| "Propose a marketing plan for this sale" | Proposes targets (registrations, bidders, hammer, consignments) and the dates of the pre-sale milestones. | 3 |
| "Change the opening hours on the contact page" | Proposes a text edit of one page of your website. | 3 |
| "Publish it now" | Publishes a saved item to every enabled channel: Facebook, Instagram, YouTube, Google Business Profile, email. | 4 |
| "Email the underbidders of the last sale" | Sends an email to every client of a win-back segment. | 4 |
| "Open the pull request for that edit" | Opens a pull request on your website's repository; the site changes only when someone merges it. | 4 |

Publishing, emailing a segment and site pull requests are level 4: they reach the public or your clients, so they need the highest level and always your confirmation.

## Safety

- **Nothing runs without you**: a plan first, then your confirmation for every step that changes data.
- **Your rights**: Ask AI can only do what your user account may do.
- **Allowed actions**: your administrator chooses how far the agent may go (Server Settings → Ai Agent → *Agent rollout wave*):

| Level | Allows |
|---|---|
| 1 | Opening pages and filtering lists |
| 2 | Plus look-ups: find a lot, a client, an invoice, reports |
| 3 | Plus changes to one record: status, tags, notes, tasks, emails |
| 4 | Plus bulk and sensitive actions (bulk emails, closing invoices, publishing or closing sales) |

- **Traceability**: actions are logged in Activities with your name, and administrators see every question and action in the [RAG Inspector](inspector.md).
