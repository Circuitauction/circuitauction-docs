<!-- i18n source=e-invoices/e-invoice-settings.md sha=31af4b3de800 -->
# Einstellungen für E-Rechnungen

Der Tab **E-Invoice** der Server Settings enthält, was jede E-Rechnung über das Auktionshaus wissen muss. Er erscheint, sobald Circuit Auction das Modul für Ihre Installation eingeschaltet hat. Die Einstellungsseite ist auf Englisch; die Namen der Felder stehen hier deshalb so, wie sie dort erscheinen.

![Der Tab E-Invoice der Server Settings mit den Angaben zum Auktionshaus](../../assets/screenshots/einvoice-settings.png)

## Einschalten

| Einstellung | Bedeutung |
| :--- | :--- |
| **Issue e-invoices** | Wenn angehakt, erhält jede Rechnung, Stornorechnung und gewerbliche Einlieferungsabrechnung, die von nun an fertiggestellt wird, eine E-Rechnung. Ohne Haken werden Rechnungen wieder als einfache PDFs verschickt; die bereits ausgestellten E-Rechnungen bleiben erhalten. |
| **Refuse to e-mail an invalid e-invoice to a domestic business customer** | Standardmäßig angehakt. Eine Rechnung, deren E-Rechnung die Prüfung nicht bestanden hat, kann nicht per E-Mail an ein deutsches Unternehmen verschickt werden. Lassen Sie den Haken gesetzt: Eine solche Rechnung ist keine gültige Rechnung. |

Füllen Sie den Rest des Tabs aus, bevor Sie **Issue e-invoices** anhaken.

## Das Auktionshaus

Diese Angaben stehen in jeder E-Rechnung als Verkäufer:

* **Legal name** (Firmenname), **Street and number** (Straße und Hausnummer), **Postcode** (Postleitzahl), **City** (Ort), **Country code** (Ländercode, `DE`)
* **VAT ID** (USt-IdNr.) und **Tax number** (Steuernummer). Mindestens eine ist erforderlich: Ohne sie besteht keine E-Rechnung die Prüfung.
* **Contact name**, **Contact phone**, **Contact e-mail**: der Ansprechpartner
* **IBAN**, **BIC**, **Account holder** (Kontoinhaber): das Konto, auf das der Kunde zahlt

## Zahlung und Daten

| Einstellung | Bedeutung |
| :--- | :--- |
| **Days until an invoice is due** | Das Fälligkeitsdatum in der E-Rechnung: das Rechnungsdatum plus diese Anzahl Tage. |
| **Payment terms text** | Eine Zeile zu Ihren Zahlungsbedingungen. |
| **Date of performance** | Das Leistungsdatum: **Auction date** (Auktionsdatum, die Voreinstellung) oder **Invoice date** (Rechnungsdatum). Deutsche Rechnungen müssen angeben, wann die Ware geliefert oder die Leistung erbracht wurde. |
| **Reference to the terms of sale** | Eine Zeile, die dem Hinweis jeder E-Rechnung hinzugefügt wird, zum Beispiel „Es gelten unsere Versteigerungsbedingungen“. |

## Wortlaut zur Umsatzsteuer

| Einstellung | Bedeutung |
| :--- | :--- |
| **Exemption text of lots of private consignors** | Der Grund, der in der E-Rechnung für einen Zuschlag ohne Umsatzsteuer steht, wenn das Los nicht differenzbesteuert verkauft wird. Fragen Sie Ihren Steuerberater nach dem Wortlaut. |
| **VAT category overrides** | Für den Support von Circuit Auction. Ändert, wie eine Art von Position in der E-Rechnung umsatzsteuerlich beschrieben wird, nach Rücksprache mit Ihrem Steuerberater. Lassen Sie das Feld leer. |

Die Umsatzsteuer, die auf einer Rechnung berechnet wird, wird nicht hier eingestellt. Die E-Rechnung beschreibt die Umsatzsteuer, die die Rechnung bereits ausweist; sie ändert nie einen Betrag.
