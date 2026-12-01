---
description: Import the items of one consignment from a Google Sheet, without a consignment column (ServerItemsConsignmentMigrate).
---

# Items of a Consignment

Handler: `ServerItemsConsignmentMigrate` — extends [Items (Self-Service)](items.md) (`ServerItemsSelfServiceMigrate`).

Imports the items of **one consignment** from a CSV / Google Sheet. It is the items import of the sale, started from the consignment page instead: every row of the sheet becomes an item of that consignment, so the sheet needs no consignment or consignor column.

Use it when a consignor, or your own intake, gives you a list of what is coming in with a consignment.

## How it differs from the sale's Item Import

| | Item Import of the sale | Import items of the consignment |
|---|---|---|
| Where | The sale page, **Item Import** | The consignment page, **Import items** tab |
| Consignment of a row | Read from the `_consignment` column; created when missing | Always the consignment of the page; the `_consignment` column is ignored |
| Consignor | Found or created from the row | Never created: it is the owner of the consignment |
| Sale of the item | The sale of the page | The sale of the consignment; none when the consignment has no sale yet |
| `_unique_id` | Unique within the sale's sheet | Unique within the consignment's sheet |
| Results | One table per sale | One table per consignment |

Each consignment has its own import and its own results: you can load several consignments of the same sale, each from its own sheet, and row `1` of one sheet never collides with row `1` of another.

## Running from the Backoffice

Open the consignment and go to the **Import items** tab. It works like the [Items (Self-Service)](items.md) import:

1. Paste the Google Sheet URL in the **Google drive file URL** textbox — the regular `edit` link is fine, it is converted to the CSV export form automatically — or upload a CSV file instead.
2. Click **Queue import items**. The import runs in the background and its progress shows on the tab and in the notifications panel. Only rows never imported before are imported, so it is safe to run again after adding rows to the sheet.
3. Click **Load Results** to see the status of each row and its error messages.
4. Click **Queue failed import items** to retry only the rows that failed, once the sheet is corrected.
5. **Queue update All items data (will overwrite changes)** imports every row again and overwrites the items.

{% hint style="warning" %}
The update option overrides any change made by hand on the items in the back-office. Use it carefully.
{% endhint %}

When the tab is left empty, the import runs on the sheet or file of the consignment's last import.

## Columns

The columns are those of [Items (Self-Service)](items.md#required-fields), with these differences:

| Column | In this import |
|---|---|
| `_unique_id` | Required, as in every import. It only has to be unique within this consignment's sheet |
| `_consignment` | Not needed. Ignored when present |
| `_sale`, `_sale_number` | Not needed. The item takes the sale of the consignment |
| `_position_of_consignment` | Optional, as in the items import |

A minimal sheet:

| `_unique_id` | `_title_en` | `_body_en` | `_opening_price` |
|---|---|---|---|
| 1 | Colt Single Action Army | .45 Colt, 5 1/2" barrel, nickel finish | 1200 |
| 2 | Leather holster | Tooled, for a 5 1/2" barrel | 50 |

Images are imported from the `image_url` column as in the items import, see [Images](items.md#images).

## Good to know

- A consignment with no sale yet can be loaded: its items are created without a sale.
- An item's **Type** decides the fields it shows and, on sites with the [FFL (Firearms)](../ffl/README.md) module, whether it **Requires FFL**. Firearm lots imported this way are logged in the bound book like any other: from the consignment, or automatically when the consignment is marked received. The import itself writes nothing to the bound book.
- The import never creates a consignment or a client. A row is refused when the consignment no longer exists.
