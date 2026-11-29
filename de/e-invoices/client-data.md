<!-- i18n source=e-invoices/client-data.md sha=13fc462a2780 -->
# Kundendaten für E-Rechnungen

Eine E-Rechnung nennt den Kunden so, dass ein Computer es lesen kann. Drei Felder auf der Kundenseite, neben **USt-IdNr.**, enthalten, was dafür nötig ist. Sie erscheinen nur, wenn die E-Rechnung eingeschaltet ist.

| Feld | Wofür |
| :--- | :--- |
| **USt-IdNr.** | Die Umsatzsteuer-Identifikationsnummer des Kunden, zum Beispiel `DE123456789`. Sie steht in der E-Rechnung und ist für einen Geschäftskunden in einem anderen EU-Land erforderlich. |
| **Steuernummer** | Die deutsche Steuernummer eines Kunden ohne USt-IdNr., zum Beispiel `12/345/67890`. |
| **E-Rechnung Kundentyp** | **Automatisch**, **Privat** oder **Unternehmen**. Siehe unten. |
| **Rechnungs-E-Mail** | Die Adresse, die in der E-Rechnung als Rechnungsadresse des Kunden steht, wenn sie nicht die Haupt-E-Mail des Kunden ist. |

![Die USt-IdNr. eines Kunden und darunter die drei Felder für E-Rechnungen](../../assets/screenshots/einvoice-client-fields.png)

Eine Steuernummer, die im Feld **USt-IdNr.** eingetragen ist, wird erkannt: Sie wird als Steuernummer verwendet und nie als USt-IdNr. übermittelt.

## Unternehmen oder privat

Jede Rechnung erhält eine E-Rechnung. Ob der Kunde ein Unternehmen ist, entscheidet nur eines: was geschieht, wenn die E-Rechnung ihre Prüfung nicht besteht.

* Bei einem **deutschen Unternehmen** ist die Rechnung **Gesperrt** und kann nicht per E-Mail verschickt werden, bis sie korrigiert ist.
* Bei allen anderen wird die Rechnung als **Ungültig** markiert und kann weiterhin als normales PDF verschickt werden.

Mit **Automatisch** ist ein Kunde ein Unternehmen, wenn eines davon zutrifft:

* der Kunde hat eine USt-IdNr.;
* der Kunde hat eine Steuernummer;
* der Steuertyp des Kunden ist ein Händlertyp.

Wählen Sie **Unternehmen** oder **Privat**, um selbst zu entscheiden, zum Beispiel für eine Firma, die ihre Nummer noch nicht mitgeteilt hat, oder für einen Sammler, der eine USt-IdNr. hat, aber privat kauft.

## Kunden mit fehlenden Daten

Ab 2027 muss ein deutscher Geschäftskunde Rechnungen elektronisch empfangen können. Jeder braucht:

* eine E-Mail-Adresse;
* eine USt-IdNr. oder eine Steuernummer.

Der Support von Circuit Auction kann Ihnen die Liste der deutschen Geschäftskunden, denen das eine oder das andere fehlt, als Tabelle geben, damit Sie sie vor der ersten Auktion des Jahres ergänzen können.

Dasselbe gilt für gewerbliche Einlieferer: Die E-Rechnung einer Einlieferungsabrechnung wird im Namen des Einlieferers geschrieben und braucht dessen USt-IdNr. oder Steuernummer.
