# Loading a Bank Statement

The **Bank statement** tab of the **Import Accounting** page clears the payments from the file of the bank, instead of ticking them one by one on the [Bank reconciliation](bank-reconciliation.md) tab.

## The file

The CSV file downloaded from the bank. The columns used are the date, the description, the amount (or a debit and a credit column), and, when the bank gives them, a check number and a reference.

## How it works

![A bank statement checked: four lines matched, by reference number and by deposit batch, and two with no payment found](../assets/screenshots/import-accounting-bank-statement.png)

1. Choose the file. The lines are checked at once: **nothing is cleared yet**.
2. Each bank line is matched to the payments not cleared yet, dated up to 10 days before the bank date:
   * **by check or reference number**;
   * **by deposit batch**: the payments of one batch that add up to the line;
   * **by amount**: the one payment of that amount;
   * **payments of one day**: the payments of one method and one day that add up to the line, such as a card settlement.
3. Read the result. Each line has a status:

| Status | Meaning |
| :--- | :--- |
| **Matched** | The payments of the line were found. They are listed with links to their invoices. |
| **To choose** | Several groups of payments could be this line. Pick one in **Choose the payments of this line**; ✕ drops the choice. |
| **No payment found** | Nothing matches: clear it by hand on the Bank reconciliation tab, or look for the missing payment. |
| **Left out** | A line that is not a payment, such as a bank fee. |

4. Untick the matched lines you do not want to clear. **Selected** adds up the ticked lines.
5. Press **Clear the selected lines**. The payments are cleared, dated the bank's day. **Check again** reads the file once more.

**Export CSV** downloads the result. No separate report of a statement is kept: the cleared dates on the payments are the record.
