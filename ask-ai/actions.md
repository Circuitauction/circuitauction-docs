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
