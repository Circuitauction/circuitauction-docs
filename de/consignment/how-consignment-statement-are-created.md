<!-- i18n source=consignment/how-consignment-statement-are-created.md sha=13e21f63d243 -->
# So werden Einlieferungsabrechnungen erstellt

Einlieferungsabrechnungen werden während einer Live-Auktion automatisch erstellt und enthalten eine Liste aller Lose des Einlieferers in dieser Auktion. Sie führt jedes Detail eines Loses auf, etwa den Ausruf, ob es verkauft wurde oder nicht, den Zuschlagspreis und alle zusätzlichen Kosten.

Eine Einlieferungsabrechnung hat 5 verschiedene Status:

**Neu** - Eine Einlieferungsabrechnung wurde erstellt.

**In Bearbeitung** - Mitarbeiter bearbeiten die Einlieferungsabrechnung.

**Fertig** - Die Einlieferungsabrechnung nimmt keine weiteren Änderungen mehr entgegen. Wenn Sie die Schaltfläche Print for Accounting verwenden, wechselt die Abrechnung automatisch in diesen Status.

**gesperrt** - Entspricht „Fertig“, bedeutet aber zusätzlich, dass die Abrechnung in ein Microsoft-Dynamics-Buchhaltungssystem exportiert wurde. Dies ist ein optionaler Service. Bitte wenden Sie sich für weitere Details an Ihren Ansprechpartner.

**Storniert** - Ein Mitarbeiter hat die Einlieferungsabrechnung storniert.

**Zweite Einlieferungsabrechnung -** Solange eine Einlieferungsabrechnung offen ist \(d. h. **Neu** oder **In Bearbeitung**\), wird jede Änderung an einem Los oder an den zusätzlichen Kosten in dieser Einlieferungsabrechnung aktualisiert. Sobald die Abrechnung abgeschlossen ist \(d. h. **Fertig** oder **gesperrt**\), erzeugen Änderungen an einem Los eine zweite Einlieferungsabrechnung.

**Was löst einen neuen Einlieferungseintrag aus?**

1. Ein unverkauftes Los wurde verkauft.
2. Eine Gutschrift wurde ausgestellt.
3. Der Einlieferung wurden neue zusätzliche Kosten hinzugefügt. 
4. Bei einem Los, das als „nicht an den Einlieferer auszahlen“ markiert war, wurde die Markierung entfernt.

**Zurückgegebene Lose** - Ein Los, das Sie seinem Einlieferer über eine Rückgaberechnung zurückgeben, bleibt als unverkauftes Los auf der Abrechnung. Siehe [Rückgabe unverkaufter Lose](/de/consignment/unsold-lot-returns.md).

## Optionen für das PDF der Abrechnung

Diese Optionen finden Sie unter **Server Settings → Consignment statement PDF**. Sie sind standardmäßig ausgeschaltet, die Abrechnung wird also wie bisher gedruckt, bis Sie sie ankreuzen.

* **Display payments on the statement** druckt die an den Einlieferer geleisteten Zahlungen (Datum, Referenz, Art und Betrag) auf die erste Seite, unter die Summen, mit der Überschrift „Payment made“. Es ist dieselbe Tabelle, die die Rechnung unter „Zahlung erhalten“ druckt.
* **Show cheque / bank transfer and unsold lots lines** druckt unter die Summen die Zeilen, die von Hand ausgefüllt werden: Scheck oder Überweisung und die unverkauften Lose. Haben Sie eine eigene Fußzeile, ersetzt sie diesen Block.
* **Start the lot list on a new page** setzt die Lose auf eine eigene Seite, mit dem darüber wiederholten Kopf der Abrechnung (Adresse, Datum, Abrechnungs-, Kunden- und Einlieferungsnummer).

Die letzten beiden Optionen gelten für die Standardvorlage der Abrechnung.
