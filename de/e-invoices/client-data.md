<!-- i18n source=e-invoices/client-data.md sha=13fc462a2780 -->
# Client Data for E-Invoices

An e-invoice names the customer in a way a computer can read. Three fields on the client page, next to **VAT No.**, hold what it needs. They show only when the e-invoice feature is switched on.

| Field | What it is for |
| :--- | :--- |
| **VAT No.** | The VAT identification number of the client, for example `DE123456789`. It is written in the e-invoice, and it is required for a business buyer in another EU country. |
| **Tax number** | The German tax number (Steuernummer) of a client who has no VAT No., for example `12/345/67890`. |
| **E-invoice customer type** | **Automatic**, **Private** or **Business**. See below. |
| **Invoice e-mail** | The address written inside the e-invoice as the customer's invoice address, when it is not the client's main e-mail. |

![The VAT No. of a client and the three e-invoice fields under it](../../assets/screenshots/einvoice-client-fields.png)

A tax number typed in the **VAT No.** field is recognised: it is used as the tax number and never sent as a VAT No.

## Business or private

Every invoice gets an e-invoice. Whether the client is a business decides one thing: what happens when the e-invoice fails its check.

* For a **German business**, the invoice is **Blocked** and cannot be sent by e-mail until it is corrected.
* For everyone else, the invoice is flagged **Invalid** and can still be sent as a normal PDF.

With **Automatic**, a client is a business when one of these is true:

* the client has a VAT No.;
* the client has a tax number;
* the tax type of the client is a dealer type.

Choose **Business** or **Private** to decide yourself, for example for a company that has not given its number yet, or a collector who has a VAT No. but buys privately.

## Clients with missing data

From 2027 a German business customer has to be able to receive invoices electronically. Each needs:

* an e-mail address;
* a VAT No. or a tax number.

Circuit Auction support can give you the list of the German business clients who miss one or the other, as a spreadsheet, so that you can complete them before the first sale of the year.

The same goes for business consignors: the e-invoice of a consignment statement is written in the consignor's name and needs their VAT No. or tax number.
