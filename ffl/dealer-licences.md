# Dealer Licences

The **FFL** tab of a client lists the dealer licences the client may use. The same list shows in the FFL box of the client's invoices.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-client-licences/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-client-licences/final.mp4">Download the video</a>.</video>

![The FFL tab of a client: one valid licence with its actions, and Add an FFL certificate](../assets/screenshots/ffl-client-tab.png)

## Adding a licence

1. Open the client and click the **FFL** tab.
2. Click **Add an FFL certificate**.
3. Type the **FFL number** (with or without dashes, for example `1-59-103-01-3G-13478`).
4. Fill in the **Licensee**, the **Premise address** and the **Expiry date**, and attach a **Licence copy** if you have one.
5. Save.

If the number is already on file for another client, a message tells you so: saving links the existing licence to this client, and the values you typed are not used. A licence used by several clients shows **Used by N clients**; a change to it applies to all of them.

When the connection to EZ is on, a new licence is looked up at once: the licensee, the address and the expiry date are filled in from EZ.

## The status of a licence

| Status | Meaning |
| :--- | :--- |
| **Valid** | Validated, not expired, address checked. An invoice can ship to this dealer. |
| **To review** | Not validated yet. A member of staff has to look at it and click **Validate**. |
| **Address not checked** | Validated, but its address was never confirmed. |
| **Expired** | The expiry date has passed. |
| **Inactive** | No longer usable. The reason is shown: *Not found in the bound book system*, *Expired*, *Replaced by another FFL* or *Set inactive by staff*. |

Only a **Valid** licence releases an invoice.

## Actions on a licence

* **Validate** / **Back to review**: accept the licence, or send it back to *To review*.
* **Check now**: look the licence up in EZ now, even if it was already checked today. If the dealer's address changed, the parcels already labelled for the old address are flagged.
* **Make default**: the licence used first for the client's new invoices.
* **Set inactive** / **Reactivate**.
* **Remove from client**: removes the link to this client. The licence stays on file for the other clients that use it.

The **Invoices** column lists the invoices that use the licence, and **Address checked** shows when its address was last confirmed.

## Automatic checks

When the connection to EZ is on, a licence is looked up again:

* when an invoice uses it for the first time,
* on the morning a parcel is due to go to that dealer,
* once a day for every licence in use.

A licence that EZ no longer knows, or that has expired, becomes **Inactive**. The open parcels going to that dealer are flagged and a task is created.
