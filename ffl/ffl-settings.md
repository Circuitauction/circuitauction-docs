# FFL Settings

The settings are for administrators: **Server Settings**, tab **FFL**. Times are in US Eastern time.

## Marking the firearm lots

A lot is a firearm lot through its **Type**. On each Type term set:

* **Requires FFL**: lots of this Type follow the FFL rules.
* The **shipping class**: handgun, firearm or ammunition.
* **USPS only**: lots of this Type only ship with the allowed carriers.
* The **EZ category**, used in the bound book.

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
