<!-- i18n source=email-campaigns/email-delivery.md sha=635f06735332 -->
# Zustellung der Backoffice-E-Mails

Die E-Mails, die Ihr Backoffice selbst versendet (Rechnungen, Einlieferungsabrechnungen, Gebotsbestätigungen, Benachrichtigungen und Berichte), können melden, was mit ihnen geschehen ist: zugestellt, geöffnet, unzustellbar. Sie sehen das Ergebnis in den **Nachrichten**-Listen und auf einer eigenen Seite, **E-Mail-Zustellung**, und eine Adresse, die nicht existiert, wird für Sie gesperrt.

Circuit Auction schaltet dies für Ihre Seite frei. Bis dahin werden diese E-Mails über den bisherigen E-Mail-Dienst ohne Rückmeldung versendet, und die folgenden Seiten zeigen keinen Status.

## Zustellstatus in den Nachrichten-Listen

Jede E-Mail zeigt einen **Zustellung**-Status in der Nachrichtenliste des Hauptmenüs, im Tab **Nachrichten** eines Kunden und auf der Einlieferungsseite.

| Status | Bedeutung |
| :--- | :--- |
| **Gesendet** | Die E-Mail ist hinausgegangen; mehr ist noch nicht bekannt. |
| **Zugestellt** | Der Mailserver des Kunden hat sie angenommen. |
| **Verzögert** | Der Mailserver hat sie noch nicht angenommen; der Versand wird weiter versucht. |
| **Weicher Bounce** | Der Mailserver konnte sie vorerst nicht annehmen, zum Beispiel wegen eines vollen Postfachs. Sie kann noch zugestellt werden. |
| **Geöffnet** | Der Kunde hat sie geöffnet. |
| **Unzustellbar** | Der Mailserver hat sie endgültig abgelehnt: Die Adresse existiert nicht oder die Domain ist falsch. |
| **Beschwerde** | Der Kunde hat die E-Mail als Spam gemeldet. |

![Der Tab Nachrichten eines Kunden mit der Spalte Zustellung: Geöffnet, Zugestellt, Verzögert, Vorübergehend unzustellbar, Gesendet und Unzustellbar](../../assets/screenshots/email-delivery-column.png)

Klicken Sie auf den Status, um zu sehen, was mit der E-Mail geschehen ist und wann.

![Die Ereignisse einer E-Mail: gesendet, zugestellt und geöffnet, jeweils mit Uhrzeit](../../assets/screenshots/email-delivery-events.png)

## Die Seite E-Mail-Zustellung

**E-Mail-Zustellung** im Hauptmenü neben **Nachrichten** listet die E-Mails mit ihrem Status auf. Standardmäßig zeigt sie die E-Mails, die **unzustellbar** waren oder eine **Beschwerde** ausgelöst haben, also die, die Ihre Aufmerksamkeit brauchen. Die Schnellfilter **Unzustellbar**, **Geöffnet**, **Zugestellt** und **Alle** ändern die Liste.

![Die Seite E-Mail-Zustellung mit den Schnellfiltern und den E-Mails, die unzustellbar waren oder eine Beschwerde ausgelöst haben](../../assets/screenshots/email-delivery-page.png)

## Wenn eine E-Mail unzustellbar ist

Wenn eine E-Mail endgültig unzustellbar ist, existiert die Adresse nicht, und das System handelt für Sie:

- Der Kunde wird auf **Alle E-Mails blockieren** gesetzt, damit niemand mehr an die tote Adresse schreibt;
- der Kunde erhält das Tag **Bounced email**;
- eine Notiz beim Kunden nennt, welche Adresse wann unzustellbar war.

So beheben Sie es:

1. Öffnen Sie den Kunden und korrigieren Sie die E-Mail-Adresse, oder fragen Sie den Kunden nach der richtigen.
2. Entfernen Sie das Häkchen bei **Alle E-Mails blockieren**.
3. Entfernen Sie das Tag **Bounced email**.

Nichts wird von selbst entsperrt. Ein vorübergehendes Problem, etwa ein volles Postfach, sperrt den Kunden nicht.

## Gut zu wissen

- **Öffnungen sind eine Schätzung.** Eine Öffnung wird bemerkt, wenn das Mailprogramm die Bilder der E-Mail lädt; manche Programme laden sie von selbst, andere blockieren sie. Siehe [Kampagnenergebnisse](/de/email-campaigns/campaign-results.md#die-zahlen).
- Nur **Öffnungen** werden erfasst. Die Links dieser E-Mails bleiben unverändert, sodass Zahlungslinks in einer Rechnung immer funktionieren.
- Die Kopie an die Adresse von **BCC all sent emails** zählt nie als Öffnung.
- **Antworten** gehen wie bisher an die Person, die die E-Mail gesendet hat. Die E-Mail selbst kommt von der administrativen Adresse Ihres Hauses.
- **Demo- und Testseiten** schreiben nur an die Adressen Ihres eigenen Teams.

## Einheiten pro Monat

Diese E-Mails werden pro Monat gezählt, wie die Kampagnen-E-Mails: Ein Kunde, der in einem Kalendermonat 1 bis 10 davon erhalten hat, ist eine Einheit, 11 bis 20 sind zwei Einheiten. Sie haben einen eigenen Zähler mit einem monatlichen Tarif, getrennt von den Einheiten der Kampagnen.

Es gibt kein hartes Limit: Eine E-Mail wird nie wegen ihres Volumens zurückgehalten. Einheiten über Ihrem Tarif sind zusätzliche Einheiten und werden mit der Rechnung des Folgemonats abgerechnet.

Wenden Sie sich an Circuit Auction, um den Zustellstatus für Ihre Seite freizuschalten.
