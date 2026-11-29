# FFL (Firearms)

For auction houses that sell firearms in the United States. A firearm lot may only be shipped to a licensed dealer (an **FFL**, Federal Firearms Licence holder) or handed over at the auction house with a Form 4473, and every firearm that comes in or goes out has to be written in the house's **bound book**. The FFL feature follows these rules for you: it knows which lots are firearms, asks the buyer for their dealer, sends firearm parcels to the dealer only, checks the dealer's licence before a parcel leaves, and keeps the bound book up to date.

The feature is an optional module. When it is switched off, nothing described here shows in the backoffice.

Prefer to watch? Six short videos cover the feature: [Tutorials: FFL (Firearms)](tutorials/ffl.md).

## Where to find it

* **On a client:** the **FFL** tab lists the dealer licences of the client. See [Dealer Licences](dealer-licences.md).
* **On an invoice:** the FFL box shows whether the invoice may ship, and the lot column marks the lots that require an FFL. See [Invoices and the Buyer's Dealer](invoices-and-buyer-request.md).
* **On the Shipping & Packing tab and the Shipments page:** FFL shipments, their daily address check and the dealer packing slip. See [FFL Shipments](ffl-shipments.md).
* **On a consignment, a lot and the FFL bound book page:** what was logged in and out. See [The Bound Book](bound-book.md).
* **On the website:** the buyer adds their dealer and answers for each invoice in **My Account**. See [Invoices and the Buyer's Dealer](invoices-and-buyer-request.md#what-the-buyer-does-on-the-website).
* **Settings:** see [FFL Settings](ffl-settings.md).

## Key ideas

| Term | Meaning |
| :--- | :--- |
| **FFL / dealer licence** | The licence of a firearms dealer: a 15-character number such as `1-59-103-01-3G-13478`, a licensee, a premise address and an expiry date. One licence can be used by several clients. |
| **Requires FFL** | A tick on a lot, taken from the lot's **Type**. A lot with this tick is a firearm lot: it follows every rule on these pages. See [FFL Settings](ffl-settings.md#marking-the-firearm-lots). |
| **EZ** | The bound book system of the auction house. The backoffice looks dealers up in it and sends it the firearms that come in and go out. |
| **FFL shipment** | A shipment that goes to the buyer's dealer, never to the buyer. It holds the firearm lots of an invoice. |
| **Pickup** | The buyer collects the firearm at the auction house. No dealer is needed; the house fills in a Form 4473 at the handover. |
| **Bound book** | The legal register of firearms: one **acquisition** when a firearm arrives, one **disposition** when it leaves. |
| **Address validation** | A last check of the dealer's licence and address on the morning a parcel is due to leave. |

## The usual flow

The video follows one rifle through the whole process, from its arrival at the auction house to the parcel leaving for the dealer.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-full-flow/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/ffl-full-flow/final.mp4">Download the video</a>.</video>

1. A consignment with firearms arrives. Its firearm lots are [logged in the bound book](bound-book.md#logging-firearms-in).
2. After the sale, the invoice of a buyer who won a firearm lot shows **FFL Required**. If the buyer has no valid dealer on file, the backoffice [emails them a request](invoices-and-buyer-request.md#the-request-to-the-buyer).
3. The buyer [adds their dealer on the website](invoices-and-buyer-request.md#what-the-buyer-does-on-the-website), or chooses to pick the firearm up.
4. The dealer's licence is checked. Once it is **Valid**, the invoice is released.
5. The firearm lots go in an [FFL shipment](ffl-shipments.md) to the dealer; the other lots of the invoice go in a normal shipment to the buyer.
6. On the morning the parcel is due, the dealer's [address is validated](ffl-shipments.md#the-morning-address-validation). Only then can the label be bought and the parcel leave.
7. When the carrier scans the parcel, the firearms are [logged out of the bound book](bound-book.md#logging-firearms-out).
