<!-- i18n source=e-invoices/issuing-and-sending.md sha=fb796f72930a -->
# Ausstellen und Versenden

## Wann eine E-Rechnung ausgestellt wird

Eine E-Rechnung wird ausgestellt, wenn eine Rechnung, eine Stornorechnung oder eine Einlieferungsabrechnung den Status **Fertig** erhält. In diesem Moment bekommt das Dokument seine Nummer.

Das dauert einen Moment: Zuerst werden die Summen gespeichert, dann wird die E-Rechnung daraus erstellt und geprüft. Die Beträge der E-Rechnung sind immer die Beträge, die auf dem PDF stehen. Lassen sie sich nicht auf den Cent in Übereinstimmung bringen, wird keine E-Rechnung verschickt und das Dokument stattdessen markiert.

Eine Rechnung, die vor dem Einschalten der Funktion fertiggestellt wurde, hat keine E-Rechnung.

## Das Feld der E-Rechnung

![Das Feld der E-Rechnung unter den Druckschaltflächen einer Rechnung: Status Gültig, die Nummer und die Dateien PDF und XML](../../assets/screenshots/einvoice-box-valid.png)

Auf der Seite einer Rechnung, einer Stornorechnung oder einer Einlieferungsabrechnung zeigt ein Feld neben dem PDF:

* den **Status** der E-Rechnung;
* ihre Nummer und ihre Art;
* **PDF**: die ZUGFeRD-Datei, die der Kunde erhält;
* **XML**: nur die Daten, als Download;
* das Datum, an dem sie **zugestellt** wurde, sobald sie das Haus verlassen hat;
* die Fehler und Warnungen der Prüfung, falls es welche gibt;
* **Erneut versuchen**, wenn die E-Rechnung nicht erstellt werden konnte.

## Status

| Status | Bedeutung | Was zu tun ist |
| :--- | :--- | :--- |
| **In Arbeit** | Die E-Rechnung wird erstellt. | Einen Moment warten. |
| **Gültig** | Die E-Rechnung hat jede Prüfung bestanden. Der Kunde erhält sie. | Nichts. |
| **Ungültig** | Die Prüfung hat einen Fehler gefunden. Der Kunde ist kein deutsches Unternehmen, die Rechnung kann daher weiterhin verschickt werden, als normales PDF. | Fehler lesen, Daten korrigieren, erneut ausstellen. |
| **Gesperrt** | Die Prüfung hat einen Fehler gefunden und der Kunde ist ein deutsches Unternehmen. Die Rechnung **kann nicht per E-Mail verschickt werden**: Ohne gültige E-Rechnung ist sie keine gültige Rechnung. | Fehler lesen, Daten korrigieren, erneut ausstellen. |
| **Fehlgeschlagen** | Die E-Rechnung konnte aus einem technischen Grund nicht erstellt werden. Es wird von selbst erneut versucht. | **Erneut versuchen** anklicken, wenn der Status bleibt. |
| **Ersetzt** | Die Rechnung wurde wieder geöffnet, bevor die E-Rechnung das Haus verlassen hat. Eine neue hat sie ersetzt. | Nichts. |
| **Veraltet** | Ein Administrator hat eine Rechnung wieder geöffnet, deren E-Rechnung bereits zugestellt war. Die E-Rechnung passt nicht mehr zur Rechnung. | Die Rechnung mit **Stornieren und neu ausstellen** korrigieren. |

![Eine gesperrte E-Rechnung mit geöffnetem Fehler](../../assets/screenshots/einvoice-box-blocked.png)

### Die häufigsten Fehler

* **Der Verkäufer oder der Käufer hat keine USt-IdNr. oder Steuernummer.** Tragen Sie sie beim Kunden ein, oder für das Auktionshaus in den [Einstellungen](/de/e-invoices/e-invoice-settings.md).
* **Der Käufer braucht eine USt-IdNr.** Ein Geschäftskunde in einem anderen EU-Land erhält nur dann eine Rechnung ohne Umsatzsteuer, wenn beim Kunden eine USt-IdNr. eingetragen ist.
* **Summenabgleich.** Die Summe der Rechnung lässt sich nicht auf den Cent nach Steuersätzen aufteilen. Wenden Sie sich an den Support von Circuit Auction.

Erneut ausstellen nach einer Korrektur: die Rechnung wieder öffnen, korrigieren und erneut fertigstellen. Das ist möglich, solange die E-Rechnung nicht zugestellt wurde.

## Versand per E-Mail

Der Versand einer Rechnung per E-Mail funktioniert wie bisher. Der Unterschied ist der Anhang:

* Bei einer **gültigen** E-Rechnung ist der Anhang das ZUGFeRD-PDF, benannt nach der Rechnungsnummer: `Rechnung-365-1001.pdf`, `Rechnungskorrektur-…` für eine Stornorechnung, `Gutschrift-…` für eine Einlieferungsabrechnung.
* Bei einer **gesperrten** E-Rechnung wird die E-Mail abgelehnt, mit einer Meldung, die die Rechnung nennt.
* Bei jedem anderen Status wird das normale PDF angehängt.

Die E-Mail geht wie bisher an die Adresse, die Sie beim Versenden wählen. Die **Rechnungs-E-Mail** des Kunden ist die Adresse, die in der E-Rechnung selbst steht. Siehe [Kundendaten für E-Rechnungen](/de/e-invoices/client-data.md).

## Zugestellt, und eine Rechnung wieder öffnen

Eine E-Rechnung ist **zugestellt**, sobald sie das Haus zum ersten Mal verlässt:

* sie wurde per E-Mail verschickt;
* sie wurde im [Tab E-Rechnungen](/de/e-invoices/e-invoices-tab.md) in einem ZIP exportiert;
* sie wurde vom Archiv des Auktionshauses abgeholt;
* die Rechnung wurde **gesperrt**.

Davon hängt ab, was beim Wiederöffnen geschieht:

* **Noch nicht zugestellt:** Die Rechnung kann wieder geöffnet werden. Die E-Rechnung wird **Ersetzt**, und beim erneuten Fertigstellen wird unter derselben Nummer eine neue ausgestellt. Niemand hat die erste erhalten.
* **Zugestellt:** Die Rechnung kann nicht wieder geöffnet werden. Eine Rechnung, die der Kunde in Händen hält, wird nie geändert. Verwenden Sie **Stornieren und neu ausstellen**: Der Kunde erhält eine Stornorechnung für die alte und eine neue Rechnung mit neuer Nummer, jede mit ihrer eigenen E-Rechnung.

## Einlieferungsabrechnungen

Eine Einlieferungsabrechnung an einen gewerblichen Einlieferer ist eine Rechnung, die das Haus im Namen des Einlieferers schreibt, also ebenfalls eine E-Rechnung. Sie bleibt **ein Dokument, unter der Nummer der Abrechnung**:

* die verkauften Lose zum Zuschlag sind die Positionen der E-Rechnung;
* die Provision, die Versicherung und die weiteren Gebühren des Hauses erscheinen als Abzüge, mit ihrer Umsatzsteuer;
* die Summe der E-Rechnung ist der Abrechnungsbetrag.

Das PDF der Abrechnung sieht aus wie bisher. Am Export in die Buchhaltung ändert sich nichts.

![Die E-Rechnung einer Einlieferungsabrechnung neben den Druckschaltflächen: Art 389, unter der Abrechnungsnummer](../../assets/screenshots/einvoice-box-statement.png)

Ein Einlieferer gilt als gewerblich, wenn der Steuertyp der Einlieferung ein Händlertyp ist oder wenn der Kunde ein Unternehmen ist (siehe [Kundendaten für E-Rechnungen](/de/e-invoices/client-data.md#unternehmen-oder-privat)). Ein privater Einlieferer erhält die Abrechnung als PDF, ohne E-Rechnung.

> Ein gewerblicher Einlieferer braucht auf seiner Kundenseite eine USt-IdNr. oder eine Steuernummer. Ohne sie ist die E-Rechnung der Abrechnung **Gesperrt**.

Eine Abrechnung, auf der kein Los verkauft wurde, hat keine E-Rechnung; sie wird in der Liste markiert.
