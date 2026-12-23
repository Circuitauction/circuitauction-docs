<!-- i18n source=consignment/how-to-add-additional-charges.md sha=b0cfa3ccadca -->
# So fügen Sie zusätzliche Kosten hinzu

Zusätzliche Kosten sind ein Betrag, der über den Zuschlagspreis hinaus berechnet wird: eine Versandgebühr, eine Prüfung, eine Fotogebühr, eine Lagergebühr und so weiter. Die Kostenarten und ihre Standardwerte sind die Begriffe der Liste **Additional charges**.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-additional-charges/final.mp4">Download the video</a>.</video>

Sie fügen die Kosten im Block **zusätzliche Kosten** der Seite hinzu, zu der sie gehören:

| Wo | Berechnet auf |
| :--- | :--- |
| Eine **Einlieferung** | der Einlieferungsabrechnung des Einlieferers |
| Ein **Los** | der Rechnung des Käufers des Loses |
| Ein **Kunde** | der nächsten Rechnung dieses Kunden |

## Kosten hinzufügen

1. Öffnen Sie die Einlieferung, das Los oder den Kunden.
2. Klicken Sie unter **zusätzliche Kosten** auf **zusätzliche Gebühr hinzufügen**.
3. Wählen Sie die Kostenart und prüfen Sie den Betrag.
4. Speichern Sie.

Zusätzliche Kosten werden einmal berechnet. Sobald sie auf einer Rechnung oder einer Abrechnung stehen, zeigt der Block das Dokument, auf dem sie stehen, mit einem Link zum Öffnen.

## Kosten eines Loses oder eines Kunden auf der Rechnung des Käufers

* Eine neue Rechnung übernimmt die offenen Kosten ihres Kunden.
* Ein Los, das auf eine neue Rechnung gesetzt wird, bringt seine offenen Kosten mit.
* Kosten, die später zu einem Los hinzugefügt werden, kommen auf die Rechnung des Loses, solange diese Rechnung noch *Neu* ist.
* Kosten, die später zu einem Kunden hinzugefügt werden oder zu einem Los, dessen Rechnung nicht mehr *Neu* ist, warten im Block mit der Schaltfläche **Rechnung erstellen oder zu offener Rechnung hinzufügen**:
  * bei einem **Kunden** wählen Sie zuerst oben auf der Seite im **Auktionskontext** die Auktion: Die Kosten kommen auf die Rechnung des Kunden für diese Auktion oder auf eine neue;
  * bei einem **Los** kommen die Kosten auf die Rechnung des Käufers des Loses in der Auktion des Loses oder auf eine neue. Das Los muss verkauft sein.

![Kosten eines Kunden, die auf eine Rechnung warten, mit der Schaltfläche Rechnung erstellen oder zu offener Rechnung hinzufügen](../../assets/screenshots/additional-charge-client.png)

Ist **Never add the charges of a client to an invoice automatically** unter **Server Settings → Invoice & Tax** angekreuzt, übernimmt eine neue Rechnung die Kosten des Kunden nicht: Setzen Sie sie einzeln mit **Rechnung erstellen oder zu offener Rechnung hinzufügen** auf eine Rechnung.

Siehe auch [Wie Einlieferungsabrechnungen erstellt werden](/de/consignment/how-consignment-statement-are-created.md).
