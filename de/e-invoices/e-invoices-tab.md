<!-- i18n source=e-invoices/e-invoices-tab.md sha=11455098d01b -->
# Der Tab E-Rechnungen

Die Seite **Buchhaltung exportieren** hat einen Tab **E-Rechnungen**. Er listet jede ausgestellte E-Rechnung. Hier finden Sie die, die Aufmerksamkeit brauchen, und hier exportieren Sie sie. Der Tab erscheint nur, wenn die E-Rechnung eingeschaltet ist.

![Der Tab E-Rechnungen: die Filter, die Anzahl je Status und die Liste der E-Rechnungen der Auktion](../../assets/screenshots/einvoices-tab.png)

## Die Liste

Jede Zeile ist eine E-Rechnung:

| Spalte | Bedeutung |
| :--- | :--- |
| **Nummer** | Die Rechnungs- oder Abrechnungsnummer. Ein Klick öffnet die Rechnung, die Stornorechnung oder die Abrechnung. |
| **Art** | Rechnung, Stornorechnung, Korrigierte Rechnung oder Gutschrift (Selbstfakturierung), also eine Einlieferungsabrechnung. |
| **Empfänger** | Der Kunde, und ob er ein Unternehmen im Inland, ein Privatkunde im Inland, ein Unternehmen in der EU oder ein Kunde im Ausland ist. |
| **Rechnungsdatum** | Das Datum der Rechnung. |
| **Status** | Siehe [Status](/de/e-invoices/issuing-and-sending.md#status). |
| **Zugestellt** | Das Datum, an dem die E-Rechnung das Haus verlassen hat, falls schon geschehen. |
| **Dateien** | **PDF** und **XML**. |
| **Prüfbericht** | Die Fehler und Warnungen der Prüfung. |

**Erneut versuchen** erscheint in einer Zeile mit dem Status **Fehlgeschlagen**.

Ersetzte E-Rechnungen sind ausgeblendet. Wählen Sie im Filter den Status **Ersetzt**, um sie zu sehen.

## Filter

* **Nummer**
* **Art**
* **Status**
* **Rechnungsdatum**, von und bis
* **Nur aktuelle Auktion**, beim Öffnen des Tabs angehakt

Über der Liste zählt eine Zeile die E-Rechnungen je Status. Ein Klick auf eine Zahl zeigt nur diese: So finden Sie nach einer Auktion am schnellsten die **gesperrten** und **ungültigen**.

## ZIP exportieren

**ZIP exportieren** erstellt eine Datei mit dem PDF und dem XML jeder E-Rechnung der Liste, jeweils nach der Rechnungsnummer benannt. Sie ist für Ihr Archiv und für Ihre Buchhaltung gedacht.

* Grenzen Sie die Liste zuerst ein: auf die aktuelle Auktion, auf ein Rechnungsdatum oder auf eine Nummer. Sonst ist die Schaltfläche ausgegraut.
* Der Export läuft im Hintergrund. Der Download-Link erscheint in den Benachrichtigungen, sobald er fertig ist.
* **Die exportierten E-Rechnungen werden als zugestellt markiert.** Ihre Rechnungen können nicht mehr geöffnet werden. Exportieren Sie, wenn die Rechnungen der Auktion endgültig sind.

## Aufbewahrung der E-Rechnungen

E-Rechnungen müssen mindestens acht Jahre lang unverändert aufbewahrt werden. Circuit Auction bewahrt jede ausgestellte E-Rechnung auf und ändert oder löscht keine. Der ZIP-Export gibt Ihnen Ihre eigene Kopie.

## Automatische Archivierung

Ein Archiv- oder Buchhaltungssystem kann die E-Rechnungen selbst abholen, nach Nummer oder nach Datum, ohne dass jemand **ZIP exportieren** anklickt. Es braucht dafür einen eigenen Benutzer mit der Rolle **einvoice archiver**. Ein so abgeholtes Dokument wird als zugestellt markiert. Der Support von Circuit Auction richtet das für Sie ein.
