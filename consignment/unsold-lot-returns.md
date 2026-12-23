# Unsold Lot Returns

An **unsold lot return** is the statement of the lots you give back to their consignor. Unsold lot returns are a tab of the **Consignment statements** page, next to the statements and the finder fee statements.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Download the video</a>.</video>

## Return unsold lots to the consignor

1. Open the consignment statement of the consignor.
2. Tick the unsold lots to give back.
3. Choose **Actions → Create unsold lot return statement**. Sold lots cannot be returned: their checkboxes are disabled.

![The consignment statement: two unsold lots ticked and the Actions menu open](../assets/screenshots/unsold-lot-return-create.png)

When the return is created:

* Each returned item is set to **Returned to Consignor**.
* That status is locked while the lot is on the return. The item page shows a lock with the explanation instead of the status menu, and the status cannot be changed, also not from the bulk status change of the items table.
* The lot stays on its consignment statement (page, PDF and email) as an unsold lot, with its line, its place in the counts and totals, and its unsold commission. Its checkbox on the statement is disabled.

![The locked status on the item page, with its explanation](../assets/screenshots/item-status-returned-locked.png)

An item you set to **Returned to Consignor** by hand, without a return statement, is not locked.

## Take a lot back

If a lot was returned by mistake:

1. Open the unsold lot return (Consignment statements → **Unsold lot returns**).
2. Tick the lots to take back.
3. Choose **Actions → Take back: not returned to the consignor** and confirm.

![The unsold lot return: one lot ticked and the Actions menu open](../assets/screenshots/unsold-lot-return-take-back.png)

The lots are taken off the return, the item is set to **Ready**, and the item history is restored to what it was before the return. The lot can be returned again later.

A take back is refused when the return, or the consignment statement, is **Finished** or **Locked**. A return left with no lots is kept.

On an unsold lot return the **Actions** menu only offers **Take back** and **Move to other invoice (in status new) / Move to new invoice**: a return cannot get a credit note or be cancelled and reissued.

See also [How Consignment Statements are Created](how-consignment-statement-are-created.md) and the [Consignment statements tour](../tutorials/consignment-statements.md).
