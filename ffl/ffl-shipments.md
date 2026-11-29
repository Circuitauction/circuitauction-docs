# FFL Shipments

An **FFL shipment** goes to the buyer's dealer. For everything that is the same as a normal shipment (rates, labels, packing), see [Shipping](../shipping/README.md).

## Which lots go where

* Firearm lots go in an FFL shipment, to the dealer of the invoice's licence.
* Every other lot, ammunition included, goes in a normal shipment to the buyer. Firearms and ammunition never share a parcel.
* When the buyer chose pickup, the firearm lots go in a pickup shipment.

For an invoice that holds a firearm lot, the shipments are made for you when lots join the invoice: one FFL shipment (or pickup) and, if there are other lots, one shipment to the buyer. They are created without a price. Lots that are already packed, priced or labelled are never moved.

You can also create them yourself, from the FFL box of the invoice or with a new shipment on the **Shipping & Packing** tab: the first new shipment of a mixed invoice is split in the same way.

## The FFL shipment tick

A shipment has an **FFL shipment** tick. A shipment that is not an FFL shipment and not a pickup cannot take a firearm lot: saving it is refused with the message *Lots … require an FFL*. Tick **FFL shipment**, or mark the shipment as picked up at the auction house.

The tick is locked once the shipment has a label or is a pickup.

## The dealer address

The address of an FFL shipment is the premise address of the dealer; you do not choose it. It is set when the shipment is saved. While the invoice has no valid licence, the shipment has no destination and cannot take a rate or a label.

In the summary strip of the **Shipping & Packing** tab, an FFL shipment has its own colour and shows the **Dealer**, the **FFL number**, the **Licence** status, the **Address validation** and the **Bound book** state.

![The summary strip of an FFL shipment: dealer, FFL number, licence, address validation and bound book](../assets/screenshots/ffl-shipment-summary.png)

## Carriers for handguns

A lot Type can be ticked **USPS only** (Pistol and Revolver are by default). A shipment holding such a lot only offers the allowed carriers, and the rates list says why the others are missing.

## The morning address validation

An FFL shipment due today or tomorrow shows **Pending FFL address validation**. Every morning the dealer of each due shipment is looked up in EZ and its address is compared with the address on the parcel. Until that check has passed for the day:

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-morning-validation/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-morning-validation/final.mp4">Download the video</a>.</video>

* no label can be bought,
* the shipment cannot be marked as sent.

After the check the shipment shows **FFL address validated today**.

![The FFL dealer block of a shipment: the dealer's address, FFL address validated today, Validate now and Dealer packing slip](../assets/screenshots/ffl-shipment-dealer.png)

If the check finds a problem, the shipment is blocked and says why:

| Message | What to do |
| :--- | :--- |
| **FFL address changed: shipment blocked** | The dealer moved. **Use the new address** sends the parcel to the current address: the label is cancelled and the rate cleared, so price and validate it again. |
| **The FFL licence of this shipment is inactive** | The buyer needs another dealer. |
| **The last FFL check failed** | EZ did not answer. Click **Validate now** to try again. |

**Validate now** runs the same check at any time of the day.

If the morning check did not run, a red banner on the Shipments page gives the number of blocked shipments and a task is created.

## The dealer packing slip

**Dealer packing slip** prints one page for the dealer, to put in the parcel. It shows:

* **From**: the auction house. **To the FFL dealer**: the dealer's FFL number and premise address. **Transfer for**: the buyer, with phone, email and invoice number, so the dealer knows who will collect the firearm.
* One line per lot: its picture, lot number, title, and the **Make**, **Model**, **Caliber** and **Serial number** the dealer needs for their own bound book.
* The number of lots, and two signature lines: **Received by (dealer), date** and **Packed by, date**.
* No prices.

![A dealer packing slip: from, to the FFL dealer, transfer for, three firearm lots with make, model, caliber and serial number, and the signature lines](../assets/screenshots/ffl-packing-slip.png)

A setting adds a copy of the house's licence. On the Shipments page, select several FFL shipments and use **Dealer packing slips** to print them in one PDF, one slip per page.

## The FFL view of the Shipments page

Tick **FFL only** on the Shipments page to see the firearm shipments and the invoices whose firearm lots are in no parcel yet. Counters group them:

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-shipments-ffl-view/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-shipments-ffl-view/final.mp4">Download the video</a>.</video>

| Group | Stages |
| :--- | :--- |
| **Waiting for the buyer** | Waiting for the buyer's FFL |
| **To process** | Licence to validate, No dealer, Not in the bound book, No parcel yet, Pending FFL address validation |
| **Good to go** | Released, good to go; Pickup, waiting for the handover |
| **In transit** | Label printed, waiting for the carrier; Sent, bound book in progress |
| **Problems** | Bound book error; Address changed / licence inactive; Carrier scan overdue |
| **Done** | Shipped and logged; Picked up |

![The FFL panel of the Shipments page: the counters, the FFL stage filters and FFL only](../assets/screenshots/ffl-shipments-counters.png)

You can filter by **FFL stage** and by **No activity for (days)**. The **FFL** and **Last activity** columns carry the actions of the row: *Send the request again*, *Check with EZ now*, *Validate now*, *Use the new address*, *Dispose now*, *Retry*.

## Handing a firearm over at a pickup

On a pickup shipment, **Hand over (Form 4473)** asks for the Form 4473 / EZ reference. The house acts as the dealer: run the background check and the Form 4473 in EZ first, then give its reference. The pickup is marked handed over, and the firearm is logged out of the bound book, only with that reference.
