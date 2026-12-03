<!-- i18n source=email-campaigns/email-preferences.md sha=b9474d4c74b6 -->
# E-Mail-Einstellungen und Abmeldung

Ein Kunde wählt, welche E-Mails er erhält, jeweils für eine Art. Sie sehen und ändern die Auswahl auf der Kundenseite; der Kunde ändert sie über den Abmeldelink jeder Kampagnen-E-Mail.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-email-preferences/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-email-preferences/final.mp4">Download the video</a>.</video>

## Die Arten von E-Mails

| Art | Was sie umfasst |
| :--- | :--- |
| Die Arten Ihrer Kampagnen | *Auction announcements*, *Catalogue online*, *Results*, *News and offers* und jede Art, die Sie hinzufügen. Jede Kampagne hat eine. |
| **Operational notices** | Die E-Mails, die das System von selbst aus seinen Standardvorlagen sendet: Benachrichtigungen über Überbietungen, Zahlungserinnerungen, Sendungsverfolgung, die Antwort auf eine Kreditanfrage oder auf eine Frage zu einem Los. |
| **Bid confirmations** | Die Bestätigung, die gesendet wird, wenn der Kunde ein Gebot abgibt. |

Rechnungen, Abrechnungen und die E-Mails, die den Zugang zum Konto ermöglichen (Registrierung, E-Mail-Bestätigung, Passwort, Anmeldung), haben keine Art. Sie werden immer gesendet, es sei denn, der Kunde hat alle E-Mails blockiert. Dasselbe gilt für eine E-Mail, die Sie selbst an einen einzelnen Kunden schreiben.

## Auf der Kundenseite

1. Öffnen Sie den Kunden. Suchen Sie im Reiter **Kunde** den Block **E-Mails, die dieser Kunde erhält**.
2. Deaktivieren Sie eine Art, um sie diesem Kunden nicht mehr zu senden. Aktivieren Sie sie, um sie wieder zuzulassen.
3. Aktivieren Sie **Alle E-Mails blockieren**, um diesem Kunden überhaupt keine E-Mail zu senden, außer Passwort-E-Mails.

Jede Änderung wird sofort gespeichert. **Änderungen** listet auf, wer was wann geändert hat und ob die Änderung von einem Mitarbeiter oder über den Abmeldelink kam.

## Was der Kunde sieht

Jede Kampagnen-E-Mail endet mit der Zeile *Unsubscribe or choose which emails you receive*.

1. Der Link öffnet die E-Mail-Einstellungen des Kunden auf Ihrer Website. Eine Anmeldung ist nicht nötig.
2. Die Art der E-Mail, von der der Kunde kam, ist bereits deaktiviert.
3. Der Kunde aktiviert oder deaktiviert, was er möchte, und klickt auf **speichern**.

Manche E-Mail-Programme zeigen neben dem Absender eine eigene Schaltfläche **Unsubscribe**. Ein Klick darauf bestellt die Art dieser E-Mail ab, ohne die Seite zu öffnen.

In einer Kampagnenvorlage setzt das Token `@unsubscribe-url` den Link an die gewünschte Stelle. Ohne das Token wird die Zeile unter dem Text angefügt.

## Was danach geschieht

- Eine Kampagne **überspringt** die Kunden, die ihre Art abbestellt haben. Sie sind unter **Wer sie erhält** und bei den Empfängern mit dem Grund *Von dieser Art E-Mail abgemeldet* aufgeführt.
- Die Kampagne, von der sich der Kunde abgemeldet hat, zählt ihn unter **Abgemeldet**. Siehe [Kampagnenergebnisse](/de/email-campaigns/campaign-results.md).
- Eine automatische E-Mail einer Art, die der Kunde abbestellt hat, wird ihm nicht gesendet.

## Seite prüfen

Auf der Kundenseite öffnet **Abmeldeseite dieses Kunden öffnen** die Seite genau so, wie dieser Kunde sie sieht. Verwenden Sie sie bei einem Demo-Kunden: Was Sie auf der Seite ändern, wird für den Kunden gespeichert.
