# Automatic Campaign for a Sale

An automatic campaign sends each client the lots of a sale that suit them. You choose the sale and the clients; the system chooses the lots. It only prepares a **draft**: you check it and send it yourself.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-automatic-campaign/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-automatic-campaign/final.mp4">Download the video</a>.</video>

## Before you start

Write a campaign template for it. See [Write the email](create-and-send-a-campaign.md#write-the-email). Put the token `@recommended-items` where the lots should stand; without the token they come under the text.

## Create the draft

1. Open **Address/ Mailing lists** and click the **Automatic campaign** tab.
2. Choose the **Sale**.
3. Choose the **Clients**: *Every approved client*, or one of your lists.
4. Choose the **Template** and the **Type of email**.
5. Set **Lots per email**, from 1 to 6. The default is 3.
6. Tick **Also email the clients who never bought or bid** if you want them to hear about the sale. They get the highlights of the sale: the lots you tagged **Featured item**. Unticked, they are left out.
7. Click **Create the draft campaign**. Nothing is sent.

![The Automatic campaign tab: the sale with its numbers, who receives it, and how the lots are chosen](../assets/screenshots/email-campaign-automatic.png)

The campaign opens with the status *Choosing the lots*. After a moment it becomes a **Draft**, and a line at the top says how many clients got lots of their own.

## What the form tells you

When you choose the sale, the form shows how many lots it has, how many have a category, and how many are tagged **Featured item**.

- **No lot is tagged Featured item:** clients who never bought or bid have nothing to be shown, so they are left out even when the box is ticked. Tag some lots **Featured item** first if you want to email them.
- **Clients without history** get no lots of their own. They all receive the same featured lots, and each of them counts as a unit of your plan. The draft says how many they are.
- **No lot has a category:** no lot can be chosen for a client.

## How the lots are chosen

A lot suits a client when:

- it is in a category the client bought or bid in, and
- its price is close to what the client usually pays or bids in that category.

A purchase counts twice a bid that did not win, and recent activity counts more than old activity: something that happened a year ago counts half. A lot in a category the client never touched is not proposed.

## Check the emails

The block **Clients and their email** lists every client of the draft with the lots chosen for them.

1. Search a client by name if the list is long.
2. Click **Show the email** on a row. The preview below shows the email of that client, in their language.
3. **Show preview** shows the example of the whole campaign again.

A client marked *Highlights of the sale (no history)* gets the lots tagged **Featured item**, the highest priced first.

## Send it

The draft is a campaign like any other: preview, test, **Send now** or **Schedule**. See [Create and Send a Campaign](create-and-send-a-campaign.md#send-or-schedule). It follows the same rules for who receives it.
