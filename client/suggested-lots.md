# Suggested Lots

Before a sale, the best results come from telling each good client about the lots they will want. The backoffice does the matching for you: on a client's page it lists the lots of the sale that fit them, best first, with the reason for each one, and you add them to an email in one click. Every night it also creates a task for the clients who have several lots to look at in an upcoming sale.

## Where to find them

1. Choose the sale in the **Sale context** at the top of the page.
2. Open the client and go to the **Emails** tab.
3. **Suggested lots in this sale** sits above the email form: up to 12 lots, each with its photo, lot number, title, estimate and why it is suggested.

The list follows the sale context: choose another sale and it reloads. The refresh button next to the title loads it again, for example after you added lots to the sale.

## Why a lot is suggested

The suggestions are built from what the client did in your past sales:

- the lots they **won**, and the lots they **bid on** without winning, recent sales counting more;
- their **interest per category**: wins, lost bids, watched lots, post-sale offers, viewings and the categories chosen on the client record, each with its weight;
- the price range they usually buy in, the symbols they prefer, and the catalogue numbers they already own (those lots are left out).

Each card says why it is there:

| Reason | Meaning |
|---|---|
| Similar to lot 12 they won in Memorabilia | Close to a lot the client bought. |
| Similar to lot 12 they bid on in Memorabilia | Close to a lot the client wanted but lost. |
| On their watch list | The client watches this lot on the website (eye icon). |
| Coins — they won 8 lots there | A category the client buys in. |
| Coins — one of their interests | A category the client is interested in. |

When [Ask AI](../ask-ai/README.md) is enabled on your site, the lots the client won or bid on are also used to find lots that **mean the same thing**, even in another category or described in other words. Those cards carry an **AI** badge. Without Ask AI, the suggestions come from the client's history only.

A client with no purchases, no bids and no interests on their record gets no suggestions yet.

## Send the lots to the client

1. Click **Add to email** on the lots you want to send. The lot's link to your website is added to the email below, and the card turns green.
2. Choose an **email template** if none is selected yet; the email editor opens with the lots in it, so you can write a few words around them.
3. Send the email as usual. It is listed in the client's emails and timeline.

To send the best lots of a sale to many clients at once, each with their own lots, use an [automatic campaign](../email-campaigns/automatic-campaign.md) instead.

## The "CRM: lot matches" task

Every night, for each sale **published on the website** whose live date is still ahead, the backoffice looks for the clients to call about it:

- the client is **tier A or B** (the top 25% of your clients by lifetime turnover, see [Client CRM](client-crm.md#status-tier-and-automatic-tasks));
- at least **3 lots** of the sale are in the client's **top 5 categories**, with an interest score of at least **5**.

Such a client gets a task **CRM: lot matches**, assigned to the client's responsible staff member (or the default secretary), due in a week. The task says how many lots match, in which categories, and links to the client's **Emails** tab with the suggested lots. Open it, add the lots to an email and send it, then complete the task.

A client gets one open task at a time: while the task is open, no new one is created. Find the tasks in **Tasks**, on the client's page, or in the timeline.

## For administrators

The **Client CRM** settings page (permission **administer client crm**) holds:

- **Lot matches: minimum matching lots in the upcoming sale to create a task** (default 3);
- **Lot matches: minimum category score** (default 5);
- **Disable the "lot matches" rule**, to stop the nightly tasks (the suggested lots on the client page stay);
- the **interest score weights** (won lot 5, post-sale offer 4, lost lot 3, category chosen on the client 3, viewing 2, watched lot 1) and the **decay** of an interest for every finished sale without activity in that category (0.9);
- the size of tiers A and B.

The tasks are created by the nightly CRM job, at 4:00 by default.
