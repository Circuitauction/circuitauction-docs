<!-- i18n source=consignment/unsold-lot-returns.md sha=2410323e97ea -->
# Rückgabe unverkaufter Lose

Eine **Rückgaberechnung** ist die Abrechnung über die Lose, die Sie ihrem Einlieferer zurückgeben. Die Rückgaberechnungen sind ein Reiter der Seite **Einlieferungsabrechnungen**, neben den Abrechnungen und den Vermittlerabrechnungen.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-unsold-lot-returns/final.mp4">Download the video</a>.</video>

## Unverkaufte Lose an den Einlieferer zurückgeben

1. Öffnen Sie die Einlieferungsabrechnung des Einlieferers.
2. Markieren Sie die unverkauften Lose, die Sie zurückgeben.
3. Wählen Sie **Aktionen → Rückrechnung erstellen**. Verkaufte Lose können nicht zurückgegeben werden: Ihre Kontrollkästchen sind deaktiviert.

![Die Einlieferungsabrechnung: zwei unverkaufte Lose markiert und das Menü Aktionen geöffnet](../../assets/screenshots/unsold-lot-return-create.png)

Wenn die Rückgabe erstellt wird:

* Jedes zurückgegebene Los erhält den Status **An Einlieferer retourniert**.
* Dieser Status ist gesperrt, solange das Los auf der Rückgaberechnung steht. Die Losseite zeigt anstelle des Statusmenüs ein Schloss mit der Erklärung, und der Status kann nicht geändert werden, auch nicht über die Massenänderung des Status in der Lostabelle.
* Das Los bleibt als unverkauftes Los auf seiner Einlieferungsabrechnung (Seite, PDF und E-Mail), mit seiner Zeile, seinem Platz in den Zählungen und Summen und seiner Provision für unverkaufte Lose. Sein Kontrollkästchen auf der Abrechnung ist deaktiviert.

![Der gesperrte Status auf der Losseite, mit seiner Erklärung](../../assets/screenshots/item-status-returned-locked.png)

Ein Los, das Sie von Hand auf **An Einlieferer retourniert** setzen, ohne Rückgaberechnung, ist nicht gesperrt.

## Ein Los zurücknehmen

Wenn ein Los versehentlich zurückgegeben wurde:

1. Öffnen Sie die Rückgaberechnung (Einlieferungsabrechnungen → **Rückgaberechnungen**).
2. Markieren Sie die Lose, die Sie zurücknehmen.
3. Wählen Sie **Aktionen → Zurücknehmen: nicht an den Einlieferer zurückgegeben** und bestätigen Sie.

![Die Rückgaberechnung: ein Los markiert und das Menü Aktionen geöffnet](../../assets/screenshots/unsold-lot-return-take-back.png)

Die Lose werden von der Rückgaberechnung genommen, der Status des Loses wird auf **Bereit** gesetzt, und der Losverlauf wird auf den Stand vor der Rückgabe zurückgesetzt. Das Los kann später erneut zurückgegeben werden.

Das Zurücknehmen wird abgelehnt, wenn die Rückgaberechnung oder die Einlieferungsabrechnung **Fertig** oder **gesperrt** ist. Eine Rückgaberechnung, auf der keine Lose mehr stehen, bleibt erhalten.

Auf einer Rückgaberechnung bietet das Menü **Aktionen** nur das Zurücknehmen und **Rechnung splitten** an: Zu einer Rückgaberechnung kann keine Gutschrift erstellt werden, und sie kann nicht storniert und neu ausgestellt werden.

Siehe auch [Wie Einlieferungsabrechnungen erstellt werden](/de/consignment/how-consignment-statement-are-created.md) und den [Rundgang durch die Einlieferungsabrechnungen](/de/tutorials/consignment-statements.md).
