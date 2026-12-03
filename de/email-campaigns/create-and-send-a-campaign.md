<!-- i18n source=email-campaigns/create-and-send-a-campaign.md sha=afafd0748f0c -->
# Kampagne erstellen und senden

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-setup/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-campaign-setup/final.mp4">Download the video</a>.</video>

## E-Mail schreiben

Der Text einer Kampagne ist eine E-Mail-Vorlage mit dem Ziel **E-Mail-Kampagne**.

1. Öffnen Sie **E-Mail-Vorlagen** im Hauptmenü.
2. Klicken Sie auf **Neue Vorlage**, geben Sie ihr einen Titel und aktivieren Sie **E-Mail-Kampagnen** unter **Ziel-Bundle**.
3. Schreiben Sie **E-Mail Betreff** und **Nachrichtentext**. Klicken Sie auf ein Token, zum Beispiel `@client-name`, um es einzufügen: Es wird beim Versand der E-Mail für jeden Kunden ersetzt.
4. Wählen Sie oben auf der Seite eine andere Sprache, um die Übersetzung zu schreiben.
5. Klicken Sie auf **speichern**.

Die Vorlagen sind nach Typ aufgelistet. Die Kampagnenvorlagen stehen in der Gruppe **E-Mail-Kampagnen**; klicken Sie auf die Gruppe, um sie zu öffnen.

![Die Seite E-Mail-Vorlagen mit geöffneter Gruppe E-Mail-Kampagnen und einer ausgewählten Kampagnenvorlage](../../assets/screenshots/email-templates-campaign-group.png)

Tipps für den Text:

- Bilder werden mit **Bild einfügen** eingefügt: Sie werden in der E-Mail verlinkt, nicht angehängt.
- Dateien, die an eine Vorlage angehängt sind, werden mit einer Kampagne **nicht** versendet. Verlinken Sie die Datei stattdessen im Text, zum Beispiel das PDF des Katalogs.
- Jeder Link der E-Mail wird gezählt, wenn ein Kunde ihn anklickt. Geben Sie daher allem, was Sie messen möchten, einen eigenen Link.

## Kampagne erstellen

1. Öffnen Sie **Adress-/ Mailinglisten** und klicken Sie auf den Reiter **E-Mail-Kampagnen**.
2. Wählen Sie die Liste in der Auswahl **Liste**.
3. Klicken Sie auf **E-Mail-Kampagne erstellen**. Die Kampagne öffnet sich als **Entwurf** und trägt den Namen der Liste.

## Einrichten

![Ein Kampagnenentwurf: Name, Art der E-Mail, Vorlage, Absender und wer sie erhält](../../assets/screenshots/email-campaign-setup.png)

1. **Name**: für Ihren eigenen Gebrauch, die Kunden sehen ihn nicht.
2. **Art der E-Mail**: *Auction announcements*, *Catalogue online*, *Results* oder *News and offers*.
3. **Vorlage**: die E-Mail, die gesendet wird.
4. **Absendername** und **Antwortadresse**: Lassen Sie die Felder leer, um die Angaben Ihrer Website zu verwenden, oder füllen Sie sie aus, um den Absender nur für diese Kampagne zu ändern.
5. Klicken Sie auf **speichern**.

## Prüfen, wer sie erhält

Der Block **Wer sie erhält** zählt die Kunden der Liste, wie viele die E-Mail erhalten werden und warum die anderen übersprungen werden:

| Grund | Bedeutung |
| :--- | :--- |
| **Keine E-Mail-Adresse** | Der Kunde hat keine E-Mail-Adresse, oder sie ist nicht gültig. |
| **Wünscht keine Werbe-E-Mails** | Beim Kunden ist *Block emails* aktiviert. |
| **Keine erfasste Einwilligung** | Ihre Website schreibt nur Kunden mit einem Einwilligungsdatum an, und dieser Kunde hat keines. |
| **Adresse war bereits unzustellbar** | Eine frühere Kampagne an diese Adresse wurde vom Mailserver abgewiesen. Korrigieren Sie die Adresse auf der Kundenseite. |
| **Von dieser Art E-Mail abgemeldet** | Der Kunde hat diese Art von E-Mail abbestellt. Siehe [E-Mail-Einstellungen und Abmeldung](/de/email-campaigns/email-preferences.md). |
| **Hat eine frühere E-Mail als Spam markiert** | Der Kunde hat eine frühere Kampagne als Spam gemeldet. |
| **Gleiche E-Mail-Adresse wie ein anderer Kunde** | Zwei Kunden teilen sich die Adresse: Die E-Mail wird nur einmal gesendet. |
| **Auf einer Testseite nicht erlaubt** | Sie befinden sich auf einer Demo- oder Testseite, die niemals E-Mails an Kunden sendet. |

Die Zählung erfolgt jetzt. Die Liste wird in dem Moment, in dem die Kampagne gesendet wird, erneut gelesen und dann festgeschrieben.

## Vorschau und Test

![Die Vorschau der E-Mail, die Testadresse und der Block zum Senden](../../assets/screenshots/email-campaign-preview-send.png)

1. Wählen Sie unter **Vorschau und Test** die Sprache und klicken Sie auf **Vorschau anzeigen**. Sie sehen die E-Mail so, wie ein Kunde der Liste sie erhält, mit ersetzten Tokens.
2. Geben Sie neben **Test senden an** Ihre eigene Adresse ein, wählen Sie die Sprache und klicken Sie auf **Test senden**. Der Betreff eines Tests beginnt mit *[Test]*.

Lesen Sie den Test in Ihrem E-Mail-Programm und klicken Sie auf seine Links, bevor Sie die Kampagne senden.

## Senden oder planen

- **Jetzt senden**: Die Seite bittet Sie um Bestätigung und nennt die Anzahl der Kunden und den Namen der Liste. Nach Ihrer Bestätigung kann die E-Mail nicht mehr zurückgerufen werden.
- **Planen**: Wählen Sie neben **oder am** Datum und Uhrzeit und klicken Sie dann auf **Planen**. Die Kampagne wartet mit dem Status *Geplant* und geht von selbst hinaus. **Zurück zum Entwurf** hebt die Planung auf.

**Jetzt senden** bleibt deaktiviert, bis die Kampagne eine Vorlage und eine Art der E-Mail hat, Ihre Änderungen gespeichert sind und mindestens ein Kunde die E-Mail erhalten kann.

## Aus der Kundenliste

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-bulk-email-campaign/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-bulk-email-campaign/final.mp4">Download the video</a>.</video>

Eine E-Mail, die aus der Liste **Kunden** mit **Stapelaktionen** und **Massen-E-Mail** an **zehn oder mehr Kunden** gesendet wird, wird als Kampagne versendet.

1. Markieren Sie die Kunden oder wählen Sie die gesamte gefilterte Tabelle aus.
2. Wählen Sie die E-Mail-Vorlage oder schreiben Sie Betreff und Text.
3. Wählen Sie die **Art der E-Mail**. Das Formular verlangt sie ab zehn Kunden.
4. Klicken Sie auf **Per Massen-E-Mail senden**. Die Seite verlinkt auf die Kampagne, in der Sie den Versand verfolgen und die Ergebnisse lesen.

Eine solche E-Mail folgt den Regeln einer Kampagne: Sie überspringt die Kunden, die E-Mails blockiert oder diese Art abbestellt haben, und sie enthält den Abmeldelink. Sie kann keine Anhänge enthalten: Verlinken Sie die Dateien stattdessen im Text. Bei weniger als zehn Kunden wird die E-Mail wie bisher gesendet.

## Während des Versands

Die Kampagnenseite zeigt den Fortschritt und aktualisiert sich von selbst.

- **Pausieren** hält die E-Mails zurück, die noch nicht hinausgegangen sind. **Fortsetzen** macht dort weiter, wo der Versand angehalten wurde.
- **Kampagne stoppen** beendet sie. Die bereits gesendeten E-Mails bleiben gesendet; die übrigen gehen nicht mehr hinaus.

Das System schützt außerdem Ihren Ruf als Absender: Eine Kampagne **pausiert sich selbst**, wenn zu viele ihrer E-Mails unzustellbar sind (mehr als 5 %, sobald 200 gesendet wurden), und meldet dies oben auf der Seite. Prüfen Sie die Liste, bevor Sie fortsetzen. Wenn das tägliche Versandlimit Ihres E-Mail-Dienstes erreicht ist, wartet die Kampagne und läuft von selbst weiter.

Wenn die letzte E-Mail hinausgegangen ist, wechselt der Status zu **Gesendet**. Siehe [Kampagnenergebnisse](/de/email-campaigns/campaign-results.md).
