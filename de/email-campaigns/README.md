<!-- i18n source=email-campaigns/README.md sha=7041dee16845 -->
# E-Mail-Kampagnen

Eine E-Mail-Kampagne sendet eine E-Mail an jeden Kunden einer Liste und zeigt Ihnen anschließend, was mit jeder E-Mail geschehen ist: zugestellt, geöffnet, angeklickt oder unzustellbar. Sie nutzen sie, um eine Auktion anzukündigen, Ihren Kunden mitzuteilen, dass der Katalog online ist, oder die Ergebnisse zu veröffentlichen.

Eine Kampagne besteht aus drei Dingen, die Sie bereits kennen:

| Teil | Was es ist | Wo |
| :--- | :--- | :--- |
| **Liste** | Eine gespeicherte Auswahl von Kunden: nach Tag, Land, Zone, Käufern oder Einlieferern einer Auktion und mehr. Dieselben Listen werden für Postsendungen verwendet. | **Adress-/ Mailinglisten** im Hauptmenü |
| **Vorlage** | Betreff und Text der E-Mail, je Sprache, mit Tokens wie dem Kundennamen. | **E-Mail-Vorlagen** im Hauptmenü, Gruppe **E-Mail-Kampagnen** |
| **Kampagne** | Eine Vorlage, die an eine Liste gesendet wird, mit ihren Ergebnissen. | **Adress-/ Mailinglisten**, Tab **E-Mail-Kampagnen** |

![Der Tab E-Mail-Kampagnen: die Listenauswahl, die Schaltfläche E-Mail-Kampagne erstellen und die Kampagnen der Liste](../../assets/screenshots/email-campaigns-tab.png)

## Der übliche Ablauf

1. [Erstellen Sie die Liste](/de/email-campaigns/mailing-lists.md) der Kunden oder wählen Sie eine vorhandene aus.
2. Schreiben Sie die E-Mail als Vorlage mit dem Ziel **E-Mail-Kampagne**. Siehe [Kampagne erstellen und senden](/de/email-campaigns/create-and-send-a-campaign.md#e-mail-schreiben).
3. [Erstellen Sie die Kampagne](/de/email-campaigns/create-and-send-a-campaign.md), prüfen Sie, wer sie erhält, sehen Sie sich die Vorschau an und senden Sie sich selbst einen Test.
4. Senden Sie sie sofort oder planen Sie den Versand.
5. [Lesen Sie die Ergebnisse](/de/email-campaigns/campaign-results.md): wer geöffnet hat, wer geklickt hat, welche Adressen unzustellbar waren.

## Wichtige Begriffe

| Begriff | Bedeutung |
| :--- | :--- |
| **Art der E-Mail** | Worum es in der E-Mail geht: *Auction announcements*, *Catalogue online*, *Results* oder *News and offers*. Jede Kampagne hat eine. |
| **Empfänger** | Ein Kunde der Liste in einer Kampagne. Die Empfänger werden in dem Moment festgelegt, in dem die Kampagne gesendet wird: Ein Kunde, der danach auf die Liste kommt, erhält diese Kampagne nicht. |
| **Übersprungen** | Ein Kunde der Liste, der die E-Mail nicht erhält, mit dem Grund: keine E-Mail-Adresse, E-Mails gesperrt, eine Adresse, die zuvor unzustellbar war, und so weiter. |
| **Bounce** | Eine E-Mail, die der Mailserver des Kunden abgelehnt hat. Eine Adresse, die unzustellbar war, wird bei Ihren nächsten Kampagnen ausgelassen. |
| **Entwurf** | Eine Kampagne, die noch nicht gesendet wurde. Nur ein Entwurf kann geändert werden. |

## Gut zu wissen

- Eine Kampagne wird an die **E-Mail-Adresse des Kunden** (die erste) gesendet, niemals an die weitere Adresse.
- Jeder Kunde erhält die E-Mail in **seiner eigenen Sprache**, wenn die Vorlage in diese übersetzt ist, andernfalls in der Standardsprache Ihrer Website.
- Die E-Mails gehen in kleinen Paketen hinaus, eine große Kampagne dauert daher eine Weile: etwa anderthalb Stunden für 50.000 Kunden. Sie können den Fortschritt auf der Kampagnenseite verfolgen und den Versand jederzeit pausieren.
- Rechnungen, Abrechnungen und die anderen E-Mails des Systems sind keine Kampagnen. Sie können ihren eigenen Zustellstatus melden; siehe [Zustellung der Backoffice-E-Mails](/de/email-campaigns/email-delivery.md).
- **Demo- und Testseiten senden niemals E-Mails an Ihre Kunden.** Auf einer solchen Seite erreicht eine Kampagne nur die Adressen Ihres eigenen Teams; die anderen Kunden werden als übersprungen angezeigt, mit dem Grund *Auf einer Testseite nicht erlaubt*.
- Jede Kampagnen-E-Mail enthält einen **Abmeldelink**, und ein Kunde kann eine Art von E-Mail oder alle abbestellen. Siehe [E-Mail-Einstellungen und Abmeldung](/de/email-campaigns/email-preferences.md).
- Eine E-Mail, die über die Stapelaktionen der Liste **Kunden** an zehn oder mehr Kunden gesendet wird, wird als Kampagne gesendet. Siehe [Aus der Kundenliste](/de/email-campaigns/create-and-send-a-campaign.md#aus-der-kundenliste).
- Eine **automatische Kampagne** sendet jedem Kunden die Lose einer Auktion, die zu ihm passen. Siehe [Automatische Kampagne für eine Auktion](/de/email-campaigns/automatic-campaign.md).
