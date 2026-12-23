# Consignor Contract

The consignor contract is the intake form you fill in with a consignor at the counter: it registers the consignor when they are new, creates the consignment and its items, and keeps the contract they signed as a PDF. Open it from the main menu: **Consignments → Consignor Contract**.

From a client's page, the **Create consignment** menu has **Create consignor contract**: the form opens for that client.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Download the video</a>.</video>

## Fill in the contract

1. **Email address, client number or name.** Type the consignor's email, their client number, or part of their name or email and pick them from the list. **Check** looks them up. A registered client is shown with their name, customer number and address; a new consignor needs an email, and you enter their name and address (and, for a dealer, their US sales tax ID).
2. **Consignment.** Choose the sale (sales in status *New*), the commission rate and any special instructions. The commission is pre-filled from your default commission settings.
3. **Items.** One row per item: title, description and reserve price. **Total items** is optional: it opens that many rows and checks that you filled them all in.
4. **Documents.** Upload files, or take a photo with the camera of a tablet or phone.
5. **Terms and signature.** The consignor reads the terms of your auction house and signs in the box, with a finger, a pen or the mouse. **Clear** empties the box.
6. **Preview PDF** shows the contract as it will be printed, without creating anything. **Submit** takes the contract in.

![Finding a registered consignor by a part of their name](../assets/screenshots/consignor-contract-client.png)

![The signature box of the contract](../assets/screenshots/consignor-contract-signature.png)

## On a firearms site

The **Items** step has two tables.

**Firearms**: make, model, serial number, caliber, type and reserve price.

* **Make** and **Caliber** are picked from your lists: the list opens when you click in the field and narrows as you type. If the value is not in the list, choose **Other…** at the end of the list and type it; it is kept in the item's title and description, and an administrator can add it to the list later.
* **Type** is required: it is one of the firearm types of the bound book. Its **Other** asks for a description.
* **Total firearms** is optional, like **Total items**.

**Other items**: what you take in besides firearms. Each row is **Optics**, **Knives**, **Ammo** or **Accessories**, with a quantity (empty means 1), a description (required for Accessories) and a reserve price.

![The two tables of a firearms site: a rifle, and two rifle scopes under Other items](../assets/screenshots/consignor-contract-items.png)

A contract can hold firearms, other items or both, up to 200 rows together.

## What Submit creates

* The client, when the consignor is new, with their address as default address.
* The consignment on the chosen sale, with the commission rate, the special instructions and the uploaded documents.
* The signed contract as a PDF, added to the documents of the consignment right away, so you can hand it out.
* The items, created in the background a moment later. Progress is shown in the notifications.

See also [How to Create a Consignment](how-to-create-a-consignment.md) and [Consignment Workflow](consignment-workflow.md).
