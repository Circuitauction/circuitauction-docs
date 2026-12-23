<!-- i18n source=consignment/consignor-contract.md sha=baa5667efa93 -->
# Einlieferervertrag

Der Einlieferervertrag ist das Aufnahmeformular, das Sie zusammen mit dem Einlieferer am Schalter ausfüllen: Es registriert den Einlieferer, wenn er neu ist, legt die Einlieferung und ihre Lose an und bewahrt den unterschriebenen Vertrag als PDF auf. Öffnen Sie es im Hauptmenü: **Einlieferungen → Einlieferervertrag**.

Auf der Seite eines Kunden enthält das Menü **Einlieferung anlegen** den Eintrag **Einlieferervertrag erstellen**: Das Formular öffnet sich für diesen Kunden.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-consignor-contract/final.mp4">Download the video</a>.</video>

## Den Vertrag ausfüllen

1. **E-Mail-Adresse, Kundennummer oder Name.** Geben Sie die E-Mail-Adresse des Einlieferers, seine Kundennummer oder einen Teil seines Namens oder seiner E-Mail-Adresse ein und wählen Sie ihn aus der Liste. **Prüfen** schlägt ihn nach. Ein registrierter Kunde wird mit Name, Kundennummer und Adresse angezeigt; ein neuer Einlieferer braucht eine E-Mail-Adresse, und Sie geben seinen Namen und seine Adresse ein (und bei einem Händler die US Sales Tax ID).
2. **Einlieferung.** Wählen Sie die Auktion (Auktionen im Status *Neu*), den Provisionssatz und gegebenenfalls besondere Anweisungen. Die Provision ist aus Ihren Standardeinstellungen für Provisionen vorausgefüllt.
3. **Artikel.** Eine Zeile pro Artikel: Titel, Beschreibung und Mindestpreis. **Artikel gesamt** ist optional: Das Feld öffnet entsprechend viele Zeilen und prüft, ob Sie alle ausgefüllt haben.
4. **Dokumente.** Laden Sie Dateien hoch oder nehmen Sie mit der Kamera eines Tablets oder Telefons ein Foto auf.
5. **Bedingungen und Unterschrift.** Der Einlieferer liest die Bedingungen Ihres Auktionshauses und unterschreibt im Feld, mit dem Finger, einem Stift oder der Maus. **Löschen** leert das Feld.
6. **PDF-Vorschau** zeigt den Vertrag so, wie er gedruckt wird, ohne etwas anzulegen. **Absenden** nimmt den Vertrag auf.

![Einen registrierten Einlieferer über einen Teil seines Namens finden](../../assets/screenshots/consignor-contract-client.png)

![Das Unterschriftsfeld des Vertrags](../../assets/screenshots/consignor-contract-signature.png)

## Auf einer Website für Schusswaffen

Der Schritt **Artikel** hat zwei Tabellen.

**Schusswaffen**: Hersteller, Modell, Seriennummer, Kaliber, Art und Mindestpreis.

* **Hersteller** und **Kaliber** werden aus Ihren Listen gewählt: Die Liste öffnet sich, wenn Sie in das Feld klicken, und wird beim Tippen kürzer. Steht der Wert nicht in der Liste, wählen Sie **Andere…** am Ende der Liste und geben Sie ihn ein; er wird in Titel und Beschreibung des Loses übernommen, und ein Administrator kann ihn später in die Liste aufnehmen.
* **Art** ist ein Pflichtfeld: Sie wählen einen der Waffentypen des Waffenbuchs. Bei **Other** wird nach einer Beschreibung gefragt.
* **Schusswaffen gesamt** ist optional, wie **Artikel gesamt**.

**Weitere Artikel**: was Sie außer Schusswaffen annehmen. Jede Zeile ist **Optik**, **Messer**, **Munition** oder **Zubehör**, mit einer Menge (leer bedeutet 1), einer Beschreibung (bei Zubehör erforderlich) und einem Mindestpreis.

![Die zwei Tabellen einer Website für Schusswaffen: ein Gewehr und unter Weitere Artikel zwei Zielfernrohre](../../assets/screenshots/consignor-contract-items.png)

Ein Vertrag kann Schusswaffen, weitere Artikel oder beides enthalten, zusammen bis zu 200 Zeilen.

## Was beim Absenden angelegt wird

* Der Kunde, wenn der Einlieferer neu ist, mit seiner Adresse als Standardadresse.
* Die Einlieferung in der gewählten Auktion, mit dem Provisionssatz, den besonderen Anweisungen und den hochgeladenen Dokumenten.
* Der unterschriebene Vertrag als PDF, das sofort zu den Dokumenten der Einlieferung hinzugefügt wird, sodass Sie es aushändigen können.
* Die Lose, die kurz danach im Hintergrund angelegt werden. Den Fortschritt sehen Sie in den Benachrichtigungen.

Siehe auch [Einlieferung anlegen](/de/consignment/how-to-create-a-consignment.md) und [Ablauf einer Einlieferung](/de/consignment/consignment-workflow.md).
