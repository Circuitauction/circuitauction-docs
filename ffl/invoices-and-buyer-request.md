# Invoices and the Buyer's Dealer

## The FFL box of an invoice

An invoice that holds a firearm lot shows an FFL box, and the lots that require an FFL carry an icon in the **Lot** column of the items table.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-invoice-dealer/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-invoice-dealer/final.mp4">Download the video</a>.</video>

The box tells you where the invoice stands:

| Message | What to do |
| :--- | :--- |
| **FFL Valid**, valid until a date | Nothing. The firearm lots can ship to the dealer. |
| The buyer has no FFL on file | Wait for the buyer's answer, or add the dealer yourself. |
| The buyer's FFL certificate has not been validated yet | Open the client's FFL tab and validate the licence. |
| The address of the buyer's FFL has not been checked yet | Use **Check now** on the licence. |
| The buyer's FFL expired / is no longer valid | A new dealer is needed. |
| **Pickup at the auction house** | No dealer needed: Form 4473 at the handover. |

![The FFL box of an invoice with a valid licence: where each lot ships and the licence in use](../assets/screenshots/ffl-invoice-box.png)

From the box you can choose another licence of the client with **Use for this invoice**, and open the client's licences.

![The items table of an invoice: the lots that require an FFL carry an icon under the lot number](../assets/screenshots/ffl-invoice-lots.png)

An invoice with firearm lots is not **Released** until its licence is valid. A mixed invoice, with firearm lots and other lots, becomes **Partially Released**: the lots that ship to the buyer may leave while the firearm lots wait for the dealer.

## Where each lot goes

The invoice lists its lots by destination: **Shipped to the FFL dealer**, **Shipped to the buyer**, **Picked up at the auction house**, and the lots that are in no shipment yet, split in the same way.

When lots are in no shipment yet, the box offers to create what is missing: the **FFL shipment**, the **pickup shipment** or the **shipment to the buyer**. The new shipments have no price yet: price each one on the **Shipping & Packing** tab. See [FFL Shipments](ffl-shipments.md).

## The request to the buyer

When an invoice needs a dealer and the buyer has no usable licence, the backoffice:

* emails the buyer a request, with the link **Click here to update your FFL Dealer of choice for the shipment**. The link logs the buyer in to their account on the website, on the FFL section;
* creates a task **FFL required**;
* tags the invoice **FFL requested**.

One request covers all the open invoices of the buyer. Reminders follow every few days, up to a maximum number of emails; both are [settings](ffl-settings.md). The emails are listed under **Emails and Documents** on the invoice.

The FFL box shows the state of the request: emailed and not answered yet, not emailed (no email address: call the buyer), no answer after the last reminder, or answered. **Send again** sends the email once more.

![The FFL box of an invoice without a dealer: FFL Required, the lots not shipped yet, Create both shipments and the state of the request](../assets/screenshots/ffl-invoice-box-required.png)

## What the buyer does on the website

In **My Account**, the **FFL dealer** section shows:

* **Invoices that need an FFL dealer.** For each one the buyer chooses one of their valid dealers, or **I will pick it up at the auction house**.
* **Their dealers**, each with its status (*Valid*, *Under review*, *Expired*, *Inactive*).
* **Add a dealer.** The buyer types the FFL number only. The licensee, the address and the expiry date are loaded and shown as read-only fields, so the buyer can check that it is the right dealer before adding it. They can attach a copy of the licence (PDF, JPG or PNG, 10 MB at most) and make the dealer their default.

A number that is not found cannot be added. When the connection to EZ is off, the buyer types the licensee and the address themselves and the licence waits as **To review** until staff validate it.

As soon as the buyer has answered, the request is closed and the invoice is checked again.
