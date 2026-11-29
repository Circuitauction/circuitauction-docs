<!-- i18n source=e-invoices/README.md sha=405957a22097 -->
# E-Rechnungen (ZUGFeRD)

Für Auktionshäuser in Deutschland. Ab dem 1. Januar 2027 muss eine Rechnung an einen deutschen Geschäftskunden eine **E-Rechnung** sein: ein Dokument, das ein Computer lesen kann, im europäischen Format EN 16931. Ein einfaches PDF ist für diese Kunden dann keine gültige Rechnung mehr.

Circuit Auction stellt E-Rechnungen im Format **ZUGFeRD** aus (auch Factur-X genannt): Die Rechnung bleibt ein PDF, das jeder öffnen und drucken kann, und dieselbe Datei enthält die Rechnung ein zweites Mal als Daten (XML) für die Buchhaltungssoftware des Kunden. Der Datenteil ist das rechtliche Original.

Die Funktion ist ein optionales Modul und wird je Installation eingeschaltet. Ist sie ausgeschaltet, erscheint im Backoffice nichts von dem, was hier beschrieben ist, und Rechnungen werden wie bisher verschickt.

## Was zur E-Rechnung wird

| Dokument | E-Rechnung |
| :--- | :--- |
| **Käuferrechnung** | Ja, für jeden Käufer: Unternehmen oder privat, in Deutschland oder im Ausland. |
| **Stornorechnung** | Ja. Sie nennt die Rechnung, die sie korrigiert. |
| **Einlieferungsabrechnung eines gewerblichen Einlieferers** | Ja, als ein Dokument unter der Abrechnungsnummer. Siehe [Einlieferungsabrechnungen](/de/e-invoices/issuing-and-sending.md#einlieferungsabrechnungen). |
| **Einlieferungsabrechnung eines privaten Einlieferers** | Nein. Die Abrechnung wird wie bisher als PDF verschickt. |
| Proforma-Rechnungen, Zahlungserinnerungen, Kontoauszüge | Nein. Das sind keine Rechnungen. |

Das Gesetz verlangt die E-Rechnung nur für deutsche Geschäftskunden. Die anderen Käufer erhalten sie ebenfalls, damit jede Rechnung das Haus auf demselben Weg verlässt.

## Wo Sie es finden

* **Auf einer Rechnung, einer Stornorechnung und einer Einlieferungsabrechnung:** Ein Feld zeigt die E-Rechnung, ihren Status und ihre beiden Dateien. Siehe [Ausstellen und Versenden](/de/e-invoices/issuing-and-sending.md).
* **Auf einem Kunden:** die Steuernummer, der Kundentyp und die Rechnungs-E-Mail. Siehe [Kundendaten für E-Rechnungen](/de/e-invoices/client-data.md).
* **Auf der Seite Buchhaltung exportieren:** Der Tab **E-Rechnungen** listet jede E-Rechnung und exportiert sie als ZIP. Siehe [Der Tab E-Rechnungen](/de/e-invoices/e-invoices-tab.md).
* **Einstellungen:** siehe [Einstellungen für E-Rechnungen](/de/e-invoices/e-invoice-settings.md).

## Wichtige Begriffe

| Begriff | Bedeutung |
| :--- | :--- |
| **E-Rechnung** | Eine Rechnung als strukturierte Daten im europäischen Format EN 16931. |
| **ZUGFeRD / Factur-X** | Ein PDF, das die Daten der E-Rechnung enthält. Eine Datei je Rechnung. |
| **XML** | Der Datenteil der E-Rechnung. Er lässt sich für ein Buchhaltungssystem einzeln herunterladen. |
| **Ausgestellt** | Die E-Rechnung entsteht, wenn die Rechnung **Fertig** ist. Von da an bleibt sie unverändert. |
| **Prüfung** | Jede E-Rechnung wird beim Ausstellen gegen die offiziellen Regeln geprüft. Das Ergebnis ist ihr Status. |
| **Zugestellt** | Die E-Rechnung hat das Haus verlassen: per E-Mail verschickt, exportiert, vom Archiv abgeholt, oder die Rechnung wurde gesperrt. |
| **Gutschrift (Selbstfakturierung)** | Die Einlieferungsabrechnung eines gewerblichen Einlieferers: Das Haus stellt die Rechnung im Namen des Einlieferers aus. |

## Der übliche Ablauf

1. Sie stellen eine Rechnung fertig, wie heute. Die Rechnung erhält ihre Nummer.
2. Einen Moment später wird die E-Rechnung ausgestellt und geprüft. Das Feld auf der Rechnung zeigt **Gültig**.
3. Sie verschicken die Rechnung per E-Mail, wie heute. Der Anhang ist jetzt das ZUGFeRD-PDF.
4. Die E-Rechnung wird als **Zugestellt** markiert. Die Rechnung kann nicht mehr geöffnet werden; ein Fehler wird mit **Stornieren und neu ausstellen** korrigiert.
5. Am Ende der Auktion oder des Monats exportiert die Buchhaltung die E-Rechnungen als ZIP im [Tab E-Rechnungen](/de/e-invoices/e-invoices-tab.md).

## Bevor Sie es einschalten

* Füllen Sie die [Einstellungen für E-Rechnungen](/de/e-invoices/e-invoice-settings.md) aus: Firmenname, Adresse, USt-IdNr. und Bankverbindung des Auktionshauses.
* Prüfen Sie Ihre Geschäftskunden: Jeder braucht eine E-Mail-Adresse und eine USt-IdNr. oder eine Steuernummer. Siehe [Kundendaten für E-Rechnungen](/de/e-invoices/client-data.md#kunden-mit-fehlenden-daten).
