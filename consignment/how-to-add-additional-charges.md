# How to Add Additional Charges

An additional charge is an amount billed on top of the hammer price: a shipping fee, an expertise, a photo fee, a storage fee and so on. The charge types and their default values are the terms of the **Additional charges** list.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Download the video</a>.</video>

You add a charge in the **Additional charges** block of the page it belongs to:

| Where | Billed on |
| :--- | :--- |
| A **consignment** | the consignor's consignment statement |
| An **item** | the invoice of the buyer of the item |
| A **client** | the next invoice of that client |

## Add a charge

1. Open the consignment, the item or the client.
2. In **Additional charges**, click **Add additional charge**.
3. Choose the charge and check its amount.
4. Save.

A charge is billed once. Once it is on an invoice or a statement, the block shows the document it is on, with a link to open it.

## Charges of an item or a client on the buyer's invoice

* A new invoice takes the open charges of its client.
* An item put on a new invoice brings its open charges with it.
* A charge added to an item later goes on the item's invoice while that invoice is still *New*.
* A charge added later to a client, or to an item whose invoice is no longer *New*, waits in the block with the button **Create invoice or add to an open invoice**:
  * for a **client**, choose the sale in **Sale context** at the top of the page first: the charge goes on the client's invoice of that sale, or on a new one;
  * for an **item**, the charge goes on the invoice of the item's buyer in the item's sale, or on a new one. The item must be sold.

![A charge of a client that waits for an invoice, with the button Create invoice or add to an open invoice](../assets/screenshots/additional-charge-client.png)

If **Never add the charges of a client to an invoice automatically** is ticked in **Server Settings → Invoice & Tax**, a new invoice does not take the client's charges: put each one on an invoice with **Create invoice or add to an open invoice**.

See also [How Consignment Statements are Created](how-consignment-statement-are-created.md).
