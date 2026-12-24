<!-- i18n source=release-notes/version-3.8.md sha=5141d5929c1f -->
# Version 3.8

Kommende Version. Version 3.8 bringt die Bank- und PayPal-Seite der Buchhaltung in das Backoffice: eine neue Seite **Import Accounting**, um die Zahlungen mit dem Kontoauszug abzugleichen, die Einzahlungs- und Kartenberichte zu lesen und die PayPal-Aktivitätsdatei zu laden. Die Seite **Buchhaltung exportieren** erhält eine Monatsabschluss-Zusammenfassung für QuickBooks und die monatliche Avalara-Datei für alle Auktionen auf einmal.

Die vollständige Anleitung finden Sie im neuen Bereich [Accounting](/accounting/README.md) (auf Englisch).

Version 3.8 bringt außerdem das **Marketing & SEO dashboard**: Ihre Auktionen, Ihre Website, die Suche und die sozialen Medien an einem Ort, mit KI-Zusammenfassungen, einem Content studio, Auktionsplänen und einem Assistenten, der für Sie vorbereiten und veröffentlichen kann.

## Import Accounting

**Import Accounting** ist eine neue Seite der Seitenleiste mit fünf Reitern. Siehe [Accounting](/accounting/README.md).

### Bankabgleich

![Der Reiter Bank reconciliation: die Zahlungen mit den Zahlen ihrer Rechnungen, zwei Schecks einer Einzahlung angekreuzt](../../assets/screenshots/import-accounting-bank-reconciliation.png)

* Jede auf eine Rechnung erhaltene Zahlung und jede Zahlung auf eine Einliefererabrechnung in einer Liste, mit den Zahlen ihrer Rechnung: verkauft, Steuer, Anpassungen, Rechnungssumme, insgesamt bezahlt und offen.
* Filter für alles, was eine Bankzeile verraten kann: Betrag, Rechnungssumme, Schecknummer, Stapel, Kunde, E-Mail, Zahlungsart, Bankkonto, Gateway-Status, Zahlungs-, Abgleich- und Rechnungsdatum sowie ein Feld **Search anything**.
* Kreuzen Sie die Zahlungen einer Bankzeile an: Die Summe **Selected** zählt beim Ankreuzen mit. **Clear selected** markiert sie als abgeglichen und kann einen Einzahlungsstapel (Deposit batch) eintragen. **Clear all listed** und **Un-clear** gibt es ebenfalls.
* **Read card statuses** fragt bei Authorize.Net nach, wo die ausstehenden Kartenzahlungen stehen. Eine annullierte Kartenzahlung zählt auf ihrer Rechnung nicht mehr mit.
* Erfassen Sie eine **Kursdifferenz** (exchange difference) bei einer Zahlung in einer anderen Währung.
* Ein **Stichtag** (cut-off date) in den Einstellungen: Ältere Zahlungen gelten als abgeglichen, sodass die Liste mit der aktuellen Arbeit beginnt.

Siehe [Bank Reconciliation](/accounting/bank-reconciliation.md).

### Kontoauszug

* Laden Sie die CSV-Datei der Bank. Jede Bankzeile wird den Zahlungen zugeordnet, die sie gutschreibt: nach Schecknummer, nach Einzahlungsstapel, nach Betrag oder nach den Kartenzahlungen eines Tages.
* Nichts wird abgeglichen, bevor Sie es anwenden; eine Zeile mit mehreren möglichen Treffern wartet auf Ihre Auswahl.

Siehe [Loading a Bank Statement](/accounting/bank-statement.md).

### Einzahlungsprotokoll und Kartenzahlungen

* **Bank deposit log**: die Zahlungen eines Zeitraums nach Stapel, Typ und Zahlungsart, aufgeteilt in Zuschlag, Käuferprovision, Steuer, Versand und sonstige Kosten, mit Summen auf jeder Ebene. Drucken Sie es oder laden Sie es als CSV herunter.
* **QuickBooks journal** der Zahlungen eines Zeitraums, unabhängig von der Auktion: die tägliche Verbuchung der Zahlungseingänge.
* **Card payments**: jeder Kartenversuch eines Zeitraums, auch die fehlgeschlagenen, mit Status und Fehler.

Siehe [Bank Deposit Log and Card Payments](/accounting/deposit-log-and-card-payments.md).

### PayPal-Import

* Laden Sie die PayPal-Aktivitätsdatei (Bericht „Balance Affecting“). Jede Zahlung wird ihrer Rechnung über die Rechnungsnummer oder die E-Mail-Adresse des Zahlers zugeordnet und mit ihrem Bruttobetrag erfasst.
* Erst prüfen: Nichts wird erfasst, bevor Sie es anwenden. Entfernen Sie das Häkchen einer Zahlung, um sie auszulassen, oder wählen Sie ihre Rechnung von Hand.
* Zahlungen in einer anderen Währung werden mit ihrem Wert auf der Rechnung erfasst; der gezahlte Betrag bleibt erhalten.
* Ausnahmen werden mit ihrem Grund und den möglichen Rechnungen aufgelistet und lassen sich als CSV herunterladen. Eine PayPal-Zahlung wird nie zweimal erfasst.
* Jeder angewendete Import behält seinen Bericht. **PayPal import report** zeigt die in einem Zeitraum angewendeten Dateien, und **E-mail to Shipping** sendet die bezahlten Rechnungen an den Versand.
* Die frühere Seite **PayPal import** ist jetzt dieser Reiter.

Siehe [PayPal Import](/accounting/paypal-import.md).

### Im Zahlungsformular

* Ein **Deposit batch** für jede Zahlungsart und die **Reference (ACH or wire number)** einer Banküberweisung.
* Eine Kartenzahlung, die Authorize.Net zur Prüfung zurückhält, wird als Zahlung mit dem Gateway-Status **Pending review** erfasst, nicht als fehlgeschlagener Versuch.

## Buchhaltung exportieren

![Letzte Exporte der Seite Buchhaltung exportieren: ein QuickBooks-Export mit seiner Datei Month-end summary](../../assets/screenshots/export-accounting-recent-exports.png)

* **Monatsabschluss-Zusammenfassung für QuickBooks** (Month-end summary): neben dem Journal eines Exports eine Übersichtsdatei mit Summen pro Periode und Konto, bereit für eine Monatsabschlussbuchung in QuickBooks.
* **Avalara, alle Auktionen**: Kreuzen Sie **All sales** an, um jede Rechnung und Gutschrift zu exportieren, die im gewählten Zeitraum der Sperrdaten gesperrt wurde, aus jeder Auktion, für die monatliche Meldung.
* Der Reiter Avalara exportiert nur Rechnungen und Gutschriften.

Siehe [Export Accounting: QuickBooks and Avalara](/accounting/export-accounting.md).

## Einstellungen

Der Abschnitt **Bank reconciliation** der Server Settings: der Stichtag, das Bankkonto jeder Zahlungsart, die automatische Kursdifferenz des PayPal-Imports und die Versandadresse des PayPal-Berichts. Siehe [Accounting Settings](/accounting/accounting-settings.md).

## Marketing & SEO dashboard

> Wenden Sie sich an Circuit Auction, um diese Funktion freizuschalten. Für die verbrauchten KI-Tokens fallen zusätzliche Kosten an.

Ein neuer Link **Marketing** in der Seitenleiste öffnet das Marketing & SEO dashboard, eine eigene Seite neben dem Backoffice. Alles wird für eine Auktion angezeigt, die Sie oben auswählen, im Vergleich mit einer früheren Auktion.

### Die Bereiche

* **Overview**: die bisherigen Registrierungen gegenüber der Vergleichsauktion zum selben Zeitpunkt, woher die neu Registrierten kamen und der Vorlauf der Auktion.
* **Revenue**, **Bidders** und **Consignments**: Zuschläge und Verkaufsquote, neue und wiederkehrende Bieter und die eingehenden Einlieferungen, mit den **Rückgewinnungssegmenten** (win-back segments: Unterbieter der letzten Auktion, noch nicht registrierte Bieter der letzten Auktion, seit 2 oder mehr Auktionen inaktive Kunden, passende Interessen), die sich als Kundenliste öffnen.
* **Geo / local**: wo Ihre Bieter und Besucher sind.
* **User flow**, **Search position** und **Technical**: die Zugriffe auf Ihre Website (Google Analytics), ihre Positionen bei Google (Search Console und Keyword-Tracking) sowie ihre Geschwindigkeit und ihr Zustand (PageSpeed, Microsoft Clarity, nächtliche Prüfungen der Website).
* **Social**: Ihre Konten bei Facebook, Instagram, YouTube und Google Business Profile.
* Jeder Bereich hat eine von der KI geschriebene Zusammenfassung **In plain English** (in einfachen Worten): was sich geändert hat und was als Nächstes zu tun ist.

### Content studio und Veröffentlichung

* Schreiben Sie mit KI Social-Media-Beiträge, E-Mails und Seitentexte zu einer Auktion und ihren Losen und erzeugen Sie Bilder; jeder Text ist ein Entwurf, bis Sie ihn annehmen.
* Planen Sie einen Beitrag oder veröffentlichen Sie ihn sofort, auf Facebook, Instagram, YouTube, Google Business Profile und per E-Mail. Die Links tragen Tracking-Tags, sodass sich Registrierungen zu dem Beitrag oder der E-Mail zurückverfolgen lassen, die sie gebracht hat.

### Auktionsplan und wöchentliche Zusammenfassung

* **Sale plan**: Ziele für Registrierungen, Bieter, Zuschläge und Einlieferungen, von der KI anhand einer früheren Auktion vorgeschlagen, und die acht Meilensteine des Vorlaufs (Katalog online, Vorschau-E-Mail, Video, Los-Highlights, Besichtigung, Schluss für schriftliche Gebote ...), die sich selbst abhaken, wo das Backoffice es erkennen kann.
* **Next actions**: was diese Woche für die Auktion zu tun ist.
* Eine **wöchentliche E-Mail** (weekly digest) fasst die Woche für das Team zusammen.

### Edit site

Bitten Sie um eine Textänderung auf einer Seite Ihrer Website („Ändere die Öffnungszeiten auf der Kontaktseite“). Die KI schlägt die Änderung vor, Sie prüfen sie, und sie wird zu einem Pull Request im Repository Ihrer Website: Die Website ändert sich erst, wenn er zusammengeführt (gemergt) wird.

### Der Assistant

Das Dashboard hat eine eigene Ask-AI-Seite, den **Assistant**, der das Dashboard kennt: einen Bereich öffnen, eine Zahl erklären, einen Beitrag entwerfen, einen Plan vorschlagen, einem Rückgewinnungssegment eine E-Mail senden. Änderungen warten immer auf Ihre Bestätigung. Siehe [In the Marketing & SEO dashboard](/ask-ai/actions.md#in-the-marketing--seo-dashboard) (auf Englisch).

### Einstellungen und Berechtigungen

* **Server Settings → Marketing** schaltet das Dashboard ein und legt die nächtliche Aktualisierung seiner Daten fest.
* Die Seite **Settings** des Dashboards verbindet die Datenquellen und Kanäle (Google Analytics, Search Console, Meta, YouTube, Google Business Profile, GitHub und andere). Schlüssel werden verschlüsselt gespeichert und nie wieder angezeigt.
* Zwei Berechtigungen: **View the Marketing & SEO dashboard** und, für die Einstellungen, **Administer marketing connectors, keys and publishing**.

<!-- release-fragments:start -->

## Korrekturen und Verbesserungen

### Adressexport

* Ist eine Auktion gewählt, listet der Filter Käufer eines Adressexports die Kunden auf, die mindestens ein Los gekauft haben, und Unterbieter diejenigen, die geboten und nichts gewonnen haben. Die angezeigte Zahl ist eine Anzahl von Kunden. Siehe [Kundenlisten](/de/email-campaigns/mailing-lists.md).
* Adress-/ Mailinglisten hat einen Filter für Interessen-Kategorien: Wählen Sie Kategorien, um nur die Kunden zu behalten, die sie auf ihrem Tab Interessengebiete haben. Siehe [Kundenlisten](/de/email-campaigns/mailing-lists.md).
* Adress-/ Mailinglisten kann Kunden auslassen, die alle E-Mails blockiert oder einen gewählten E-Mail-Typ abbestellt haben, nach denselben Einstellungen wie auf der Kundenseite. Siehe [Kundenlisten](/de/email-campaigns/mailing-lists.md).

### Kategorien

* Die Eingabe von Teilen eines Kategoriepfads (zum Beispiel „stampless registered“) findet die Kategorie jetzt in jedem Kategoriefeld: Destinationen und Suchworte auf der Losseite, die Los-Bildschirme der Auktion, die Filter des Adressexports, die Massenaktualisierung von Losen und die Anfragen.

### Kunden

* Der E-Mail-Filter der Kundenliste findet jetzt auch Kunden, die nur eine zweite E-Mail-Adresse und keine Haupt-E-Mail-Adresse haben.
* Die Kundenseite hat in ihrer Kopfzeile Schaltflächen für den vorherigen und den nächsten Kunden. Sie folgen der zuletzt in der Kundenliste verwendeten Sortierung. Siehe [Die Kundenseite verstehen](/de/client/understanding-client-page.md).
* Beim Zusammenführen zweier Kunden wird jetzt zuerst geprüft, ob der Vorgang abgeschlossen werden kann (Hindernis sind zum Beispiel aktive Gebote des Kunden, der im anderen aufgeht). Wenn nicht, bricht er mit einer Meldung ab, bevor etwas verschoben wird, statt auf halbem Weg zu scheitern.

### Einlieferungsabrechnungen

* Werden unverkaufte Lose mit einer Rückgaberechnung an ihren Einlieferer zurückgegeben, erhält jedes Los jetzt den Status „An Einlieferer retourniert“, und dieser Status ist gesperrt, solange das Los auf der Rückgaberechnung steht; das Los bleibt auf seiner Einlieferungsabrechnung aufgeführt. Eine versehentliche Rückgabe machen Sie auf der Rückgaberechnung mit Aktionen → „Zurücknehmen: nicht an den Einlieferer zurückgegeben“ rückgängig. Siehe [Rückgabe unverkaufter Lose](/de/consignment/unsold-lot-returns.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Download the video</a>.</video>

* Das PDF der Einlieferungsabrechnung kann die an den Einlieferer geleisteten Zahlungen (Datum, Referenz, Art und Betrag) unter „Payment made“ auflisten, wie es die Rechnungen bereits tun. Schalten Sie dies mit „Display payments on the statement“ unter Server Settings → Consignment statement PDF ein. Siehe [Wie Einlieferungsabrechnungen erstellt werden](/de/consignment/how-consignment-statement-are-created.md).
* Auf dem PDF der Einlieferungsabrechnung können die Zeilen für Scheck / Überweisung und unverkaufte Lose wieder angezeigt werden, und die Losliste kann auf einer neuen Seite beginnen. Beides sind Optionen unter Server Settings → Consignment statement PDF, standardmäßig ausgeschaltet. Siehe [Wie Einlieferungsabrechnungen erstellt werden](/de/consignment/how-consignment-statement-are-created.md).

### Einlieferungen

* Auf einer Website für Schusswaffen führt der Einlieferervertrag Schusswaffen und weitere Artikel (Optik, Messer, Munition, Zubehör) jetzt in zwei Tabellen auf. Der Waffentyp wird aus den Typen des EZ-Waffenbuchs gewählt, Hersteller und Kaliber aus festen Listen, mit „Andere…“ für einen Wert, der nicht aufgeführt ist. Der Einlieferer lässt sich auch über seine Kundennummer finden. Siehe [Einlieferervertrag](/de/consignment/consignor-contract.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Download the video</a>.</video>

* Die Losliste der Einlieferung und die Einlieferungsbestätigung zeigen unter der Losnummer ein Symbol, wenn ein Los zurückgezogen (rot) oder in Verlängerung (bernsteinfarben) ist, mit einer kurzen Legende unter der Tabelle. Siehe [Ablauf bei „uV Prüfung“ (UE)](/de/items/under-extension-worflow.md).
* Wird die Einlieferung eines zugeschlagenen Loses geändert, geht der Zuschlag nicht mehr verloren: Das Los behält seinen Käufer, bleibt auf seiner Rechnung und erscheint auf der Abrechnung der neuen Einlieferung als verkauft.

### E-Mails und PDFs

* Ein Eröffnungspreis, der null oder leer ist, kann in Gebotsbestätigungen per E-Mail und in Gebotsübersichten als „Make an Offer“ statt als 0 gedruckt werden. Schalten Sie dies unter Server Settings → Emails, PDF, Reports & Contact us → Bids confirmation ein; standardmäßig ist es ausgeschaltet.
* Das Fenster „E-Mail & PDF-Vorschau“ öffnet sich jetzt oben und wird innen gescrollt, sodass der Betreff und der Anfang der E-Mail immer sichtbar sind.

### Rechnungen

* Zusätzliche Kosten eines Loses oder eines Kunden werden auf der Rechnung des Käufers berechnet: Eine neue Rechnung übernimmt die offenen Kosten des Kunden, ein Los, das auf eine neue Rechnung gesetzt wird, bringt seine Kosten mit, und später hinzugefügte Kosten können mit „Rechnung erstellen oder zu offener Rechnung hinzufügen“ auf eine offene Rechnung gesetzt werden. Siehe [So fügen Sie zusätzliche Kosten hinzu](/de/consignment/how-to-add-additional-charges.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Download the video</a>.</video>

* Websites, auf denen „Never add the charges of a client to an invoice automatically“ eingeschaltet ist, halten die offenen Kosten eines Kunden von neuen Rechnungen fern. Siehe [So fügen Sie zusätzliche Kosten hinzu](/de/consignment/how-to-add-additional-charges.md).

### Losetiketten

* Das Losetikett kann ohne die Losnummer gedruckt werden: Entfernen Sie das Häkchen bei „Print the lot number on the item label“ unter Server Settings → Item Sticker. Bis Sie dies ändern, wird sie weiterhin gedruckt.

### Lose

* Wird ein Los in eine andere Auktion verschoben, können seine Bilder, PDFs und Videos jetzt in den Ordner dieser Auktion mitziehen. Links auf die alten Dateien funktionieren noch 3 Monate oder so lange, wie Sie es einstellen. Beim Verschieben in eine Inventar-Auktion bleiben die Dateien, wo sie sind.
* Der Bild-Uploader findet jetzt die Auktion jedes Bildes, PDFs und Videos anhand der Los-ID im Dateinamen und zeigt die hochgeladenen Dateien am Los an. Ein ersetztes Bild erhält auch neue Vorschaubilder.
* „Erstellt von“ in einem Losverlauf zeigt jetzt die Person, die die Änderung vorgenommen hat, auch wenn die Änderung im Hintergrund lief, statt der Person, die das Los angelegt hat. Zuschläge aus der Live-Auktion werden weiterhin unter dem Benutzer Robot erfasst.
* Die Schaltflächen „nächstes Los“ und „vorheriges Los“ auf der Losseite bleiben jetzt innerhalb der aktuellen Einlieferung, wenn Sie nach der Position der Einlieferung blättern.

### Live-Auktion

* Der Clerk-Bildschirm zeigt kein leeres aktuelles Los mehr, und Mindestpreisgebote werden in den Statistiken der Lose und der Auktion nicht mehr als Gebote gezählt.

### Auswertungen

* Der Bericht Large Lots kann die Spalte Pos. weglassen, und Sie können festlegen, wie viele Spaltenblöcke jede Seite druckt. Beides finden Sie unter Server Settings → Large Lots report; Websites, die nichts ändern, behalten den heutigen Bericht.

### Auktionen

* Unter Auktion → Sessions zeigt „Lots with additional items“ Lose mit Buchstaben jetzt richtig an, zum Beispiel 1421A statt 1421-.
* Eine Auktion kann für neue Lose geschlossen werden: Kreuzen Sie bei der Auktion „Auktion für neue Lose schließen“ an. Neue Lose werden mit derselben Meldung abgelehnt wie bei einer beendeten Auktion; Lose, die bereits in der Auktion sind, können weiterhin bearbeitet werden. Siehe [So legen Sie eine Auktion an](/de/sale/how-to-create-a-sale.md).

### Abonnements

* Kunden können auf der Website ein Abonnement kaufen: Sie erhalten dafür eine Rechnung, und sobald sie bezahlt ist, wird das Abonnement auf ihrer Kundenkarte eingetragen (verlängert, wenn noch eines läuft), und sie erhalten eine Bestätigungs-E-Mail mit der bezahlten Rechnung. Siehe [Abonnement kaufen](/de/website/subscription-purchase.md).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Download the video</a>.</video>


### Übersetzungen

* Die deutschen Schaltflächen im Löschdialog für Notizen und Dokumente lauten jetzt „Ja, löschen“ und „Nein, nicht löschen“.

<!-- release-fragments:end -->
