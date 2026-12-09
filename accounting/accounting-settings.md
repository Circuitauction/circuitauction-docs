# Accounting Settings

The settings of the Import Accounting page are in the **Bank reconciliation** section of the Server Settings.

| Setting | Meaning |
| :--- | :--- |
| **Cut-off date** | Payments dated before this day count as cleared on the [Bank reconciliation](bank-reconciliation.md) tab, so the list opens on current work. Format `YYYY-MM-DD`; empty means no cut-off. No payment is changed. |
| **Bank accounts** | The bank account each payment method is banked in, one account per line: the method codes, `=`, the account name. Example: `CC, ECHECK, PAYPAL = Sales & Receipts 5756`. A line starting with `* =` names the account of every other method. The accounts show on the payments, filter the list and total the [deposit log](deposit-log-and-card-payments.md). |
| **Exchange difference recorded automatically (%)** | A PayPal payment in another currency seldom ties to the invoice to the cent. When what is left on the invoice is at most this percentage of the payment, the [PayPal import](paypal-import.md) records it as an exchange-difference line. `0`, the default, never does. |
| **Shipping e-mail for the PayPal report** | Where the **E-mail to Shipping** button of a PayPal import sends its report. Several addresses: separate them with commas. |

The QuickBooks accounts of each account type are set on the account type itself. When they change, the old accounts are kept with their dates, so a journal of a past period is posted the way it was then.
