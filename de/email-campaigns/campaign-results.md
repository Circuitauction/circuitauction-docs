<!-- i18n source=email-campaigns/campaign-results.md sha=f18a77b739b6 -->
# Kampagnenergebnisse

Öffnen Sie eine Kampagne, um zu sehen, was mit ihr geschehen ist: **Adress-/ Mailinglisten**, Tab **E-Mail-Kampagnen**, dann klicken Sie auf den Titel der Kampagne. Der Tab listet die Kampagnen mit ihrem Status und ihren wichtigsten Zahlen auf; wählen Sie **Alle Listen** in der Auswahl **Liste**, um die Kampagnen aller Listen zu sehen.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-results/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-results/final.mp4">Download the video</a>.</video>

![Die Seite einer gesendeten Kampagne: die Zahlen, die Öffnungen und Klicks im Zeitverlauf und die angeklickten Links](../../assets/screenshots/email-campaign-results.png)

## Die Zahlen

| Zahl | Bedeutung | Der Prozentsatz ist ein Anteil an |
| :--- | :--- | :--- |
| **Empfänger** | Kunden, für die die E-Mail bestimmt war (die übersprungenen werden nicht mitgezählt). | |
| **Zugestellt** | E-Mails, die der Mailserver des Kunden angenommen hat. | den gesendeten E-Mails |
| **Geöffnet** | Kunden, die die E-Mail mindestens einmal geöffnet haben. | den zugestellten E-Mails |
| **Geklickt** | Kunden, die mindestens einen Link angeklickt haben. | den zugestellten E-Mails |
| **Unzustellbar** | Endgültig abgelehnte E-Mails: Die Adresse existiert nicht oder die Domain ist falsch. | den gesendeten E-Mails |
| **Abgemeldet** | Kunden, die sich über diese E-Mail abgemeldet haben. | den zugestellten E-Mails |
| **Spam-Beschwerden** | Kunden, die die E-Mail als Spam gemeldet haben. | den zugestellten E-Mails |

**Öffnungen sind eine Schätzung.** Eine Öffnung wird bemerkt, wenn das E-Mail-Programm die Bilder der E-Mail lädt. Manche Programme laden sie von selbst, was Öffnungen zählt, die nicht stattgefunden haben, und andere blockieren sie, was echte Öffnungen verbirgt. Nutzen Sie die Zahl, um Kampagnen zu vergleichen, nicht als exakte Zählung. Klicks sind exakt.

## Öffnungen und Klicks im Zeitverlauf

Die beiden Diagramme zeigen die Öffnungen und die Klicks Stunde für Stunde über die ersten zwei Tage. Sie zeigen Ihnen, wann Ihre Kunden ihre E-Mails lesen, was bei der Wahl der Uhrzeit für die nächste Kampagne hilft.

## Angeklickte Links

Jeder Link der E-Mail, mit der Anzahl der **Klicks** und der Anzahl der **Personen**, die ihn angeklickt haben. Ein Kunde, der denselben Link dreimal anklickt, zählt als drei Klicks und eine Person.

## Empfänger

![Die Tabelle Empfänger einer Kampagne mit dem Status jeder E-Mail](../../assets/screenshots/email-campaign-recipients.png)

Die Tabelle **Empfänger** listet jeden Kunden der Kampagne auf: den Kunden (ein Link zur Kundenseite), die E-Mail-Adresse, den **Status**, wann die E-Mail zum ersten Mal **Geöffnet** wurde, die Anzahl der **Klicks** und ein **Detail**. Verwenden Sie die Auswahl oben rechts, um nur einen Status anzuzeigen.

| Status | Bedeutung |
| :--- | :--- |
| **Wartet** | Die E-Mail ist noch nicht hinausgegangen. |
| **Gesendet** | Die E-Mail ist hinausgegangen; mehr ist noch nicht bekannt. |
| **Zugestellt** | Der Mailserver des Kunden hat sie angenommen. |
| **Geöffnet** | Der Kunde hat sie geöffnet. |
| **Geklickt** | Der Kunde hat einen Link angeklickt. |
| **Vorübergehend unzustellbar** | Der Mailserver konnte sie vorerst nicht annehmen, zum Beispiel wegen eines vollen Postfachs. Sie kann noch zugestellt werden. |
| **Unzustellbar** | Der Mailserver hat sie endgültig abgelehnt. Die Spalte **Detail** nennt seinen Grund. |
| **Als Spam markiert** | Der Kunde hat die E-Mail als Spam gemeldet. |
| **Abgemeldet** | Der Kunde hat sich abgemeldet. |
| **Fehlgeschlagen** | Die E-Mail konnte nicht gesendet werden. Die Spalte **Detail** sagt, warum. |
| **Übersprungen** | Der Kunde stand auf der Liste, hat die E-Mail aber nicht erhalten. Die Spalte **Detail** nennt den Grund; siehe [Prüfen, wer sie erhält](/de/email-campaigns/create-and-send-a-campaign.md#prüfen-wer-sie-erhält). |

## Was tun bei Bounces

Eine Adresse, die **unzustellbar** war, wird bei Ihren nächsten Kampagnen ausgelassen, damit Ihre E-Mails weiterhin in den Posteingängen der anderen Kunden ankommen: E-Mail-Dienste misstrauen einem Absender, der immer wieder an Adressen schreibt, die nicht existieren.

1. Zeigen Sie in der Tabelle Empfänger den Status **Unzustellbar** an.
2. Lesen Sie das **Detail**: Meist steht dort, dass das Postfach nicht existiert.
3. Öffnen Sie den Kunden und korrigieren Sie die E-Mail-Adresse, oder fragen Sie den Kunden nach der richtigen.

Ein Kunde, der **eine E-Mail als Spam markiert** hat, wird bei den nächsten Kampagnen ebenfalls ausgelassen.
