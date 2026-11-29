# The Bound Book

Every firearm lot has a line in the bound book when it arrives (an **acquisition**) and when it leaves (a **disposition**). The backoffice writes these lines and sends them to EZ.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-bound-book/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-bound-book/final.mp4">Download the video</a>.</video>

## The inventory state of a lot

| State | Meaning |
| :--- | :--- |
| **Not in the bound book** | The firearm was never logged in. |
| **Logging in…** | The acquisition is on its way to EZ. |
| **In inventory** | The firearm is in the house. |
| **Leaving…** | The disposition is on its way to EZ. |
| **Shipped, no longer in inventory** | The firearm left and is logged out. |

The state shows on the lot, on the consignment, on FFL shipments, and in the items list: add the **Inventory (FFL)** column, which also has a filter.

## Logging firearms in

On a consignment, the **FFL bound book** panel lists the lots that require an FFL. **Log in bound book** sends one acquisition per lot, from the consignor, on the **Arrival date**.

A lot needs a **Serial number**, a **Make**, a **Model** and an EZ category (set on its Type). A lot with a missing value is marked **Missing** and is not sent until it is completed.

![The FFL bound book panel of a consignment: each lot with its serial number, make, model and inventory state](../assets/screenshots/ffl-bound-book-consignment.png)

A single lot can be logged in from its own page with the same button.

With the setting **log the firearm lots when the consignment is marked received**, this is done for you when the consignment becomes *In Process*.

## Logging firearms out

The disposition is written for you:

* when the carrier scans the parcel, or when the shipment is marked as sent or received;
* at a pickup, with [Hand over (Form 4473)](ffl-shipments.md#handing-a-firearm-over-at-a-pickup).

If a labelled parcel is never scanned by the carrier, it is listed as overdue after a few days. **Dispose now** on the shipment writes the disposition by hand.

## When a line fails

Each line has a status: **Pending**, **Logged**, **Failed**, **Recorded by hand** or **Cancelled**. A failed line is sent again automatically several times and once more each day. With the bound book permission you can also:

* **Retry**: send it again now.
* **Mark done by hand**: for a transaction you entered in EZ yourself; give its reference.
* **Cancel**: with a reason, kept in the note of the line.

**Record manually** adds a line for a transaction that is already in EZ: it is recorded in the backoffice and not sent.

When the connection to EZ is off, every line ends as **Recorded by hand**: enter it in EZ yourself.

## The FFL bound book page

The **FFL bound book** page lists every line, with filters, and a **To look at** block:

* Failed rows
* Pending for more than a day
* Left the house but still in the bound book
* Consignments in process: lots not logged in
* Labelled parcels without a carrier scan

![The FFL bound book page: filters and one line per acquisition or disposition](../assets/screenshots/ffl-bound-book-page.png)

## The daily check

Once a day the backoffice looks every licence in use up again, re-checks the open invoices, sends the reminders to the buyers, retries the failed bound book lines and lists the overdue parcels. A summary appears in the notifications bell.
