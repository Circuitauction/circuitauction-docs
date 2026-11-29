# FFL Settings

The settings are for administrators: **Server Settings**, tab **FFL**. Times are in US Eastern time.

## Marking the firearm lots

A lot is a firearm lot when its **Requires FFL** box is ticked. You do not tick it lot by lot: each lot **Type** says whether its lots require an FFL, and a lot takes the value of its Type.

### The FFL fields of a Type

Types are the terms of the **Topics** vocabulary. An administrator edits a Type under **Structure → Taxonomy → Topics** (edit the term). With the FFL module on, the form has four more fields:

![The FFL fields of the Type "Pistol": Requires FFL ticked, Shipping class Handgun, FFL category Pistol, USPS only ticked](../assets/screenshots/ffl-type-term.png)

| Field | What it does |
| :--- | :--- |
| **Requires FFL** | Lots of this Type are firearm lots. Choosing the Type on a lot ticks the lot's own **Requires FFL** box. Such a lot holds its invoice until the buyer has a valid dealer, ships only in an FFL shipment or a pickup, and is written in the bound book. Leave it unticked for Types that need no licence, such as antique arms or ammunition. |
| **Shipping class** | *Handgun*, *Firearm* or *Ammunition*; empty for everything else. It decides what may share a parcel: ammunition never travels with a firearm, so on a mixed invoice the ammunition goes in the shipment to the buyer. |
| **FFL category** | The category of the firearm as the bound book (EZ) names it, for example *Pistol*, *Revolver*, *Rifle*, *Shotgun*, *Receiver/Frame* or *Silencer*. It is sent with every bound book line. A lot whose Type has no category is marked **Missing** and cannot be logged in. |
| **USPS only** | A lot of this Type that requires an FFL is only offered the carriers of the setting **Carriers allowed for a *USPS only* Type** (`USPS` by default). Ticked on Pistol and Revolver by default. |

Example, as set on the demo sale:

| Type | Requires FFL | Shipping class | FFL category | USPS only |
| :--- | :--- | :--- | :--- | :--- |
| Pistol | Yes | Handgun | Pistol | Yes |
| Revolver | Yes | Handgun | Revolver | Yes |
| Rifle | Yes | Firearm | Rifle | No |
| Shotgun | Yes | Firearm | Shotgun | No |
| Receiver | Yes | Firearm | Receiver/Frame | No |
| Suppressor | Yes | Firearm | Silencer | No |
| Ammunition | No | Ammunition | | No |

### One lot that differs from its Type

On the lot's form, the **Requires FFL** box can be changed by hand, for example to untick it on an antique revolver that needs no licence. A value set by hand is kept: changing the Type's setting later does not change lots that already have a value.

## Connection to EZ

| Mode | What happens |
| :--- | :--- |
| **Off** | Nothing is sent. Staff validate the licences by hand and enter the bound book lines in EZ themselves. |
| **Dry run** | Nothing is sent, but what would be sent is stored on each line. |
| **Live** | The backoffice looks dealers up in EZ and sends it the bound book lines. |
| **Demo** | A built-in fake EZ answers. For demo and test sites only. |

The **EZ URL** and the **EZ key** are entered here.

![The FFL tab of the Server settings page: the EZ mode, URL and key, the house's FFL number and the check times](../assets/screenshots/ffl-settings.png)

## Settings

| Setting | Meaning |
| :--- | :--- |
| House FFL number | The house's own licence, used for pickups and on the dealer packing slip. |
| Copy of the house licence | A file; a second setting adds it to the dealer packing slip. |
| Email the buyer when an invoice needs an FFL | On by default. |
| Days between reminders, and number of emails | 3 days and 3 emails by default. After the last one the request shows *no answer*. |
| Assignee of the *FFL required* tasks | Empty: unassigned. |
| Morning validation time | When the due shipments are checked (05:00 by default). |
| Days ahead validated | Shipments due today plus this number of days (1 by default). |
| Watchdog time | When a task is created for due shipments still not validated (09:00). |
| Daily check time | 05:30 by default. |
| Cancel the label when the dealer address changed | Off by default. |
| Assignees of the alert and validation tasks | Who gets *FFL address changed*, *licence no longer valid* and *validation did not complete*. |
| Carriers allowed for a *USPS only* Type | `USPS` by default. |
| Days before a labelled parcel without a carrier scan is overdue | 2 by default. |
| Log the firearm lots when the consignment is marked received | Off by default. |

## Permission

**Administer FFL bound book** allows *Dispose now*, *Retry*, *Mark done by hand* and *Cancel* on bound book lines.
