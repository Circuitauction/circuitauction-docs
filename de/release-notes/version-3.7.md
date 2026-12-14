<!-- i18n source=release-notes/version-3.7.md sha=afccb2dafaf9 -->
# Version 3.7

> **Ask AI:** Wenden Sie sich an Circuit Auction, um diese Funktion freizuschalten. Für die verbrauchten KI-Tokens fallen zusätzliche Kosten an.

Kommende Version. Version 3.7 bringt die FFL-Compliance für Auktionshäuser, die in den Vereinigten Staaten Schusswaffen verkaufen: Schusswaffen-Lose werden nur an einen lizenzierten Händler versendet, der Käufer benennt seinen Händler auf der Website, die Lizenz und die Adresse des Händlers werden geprüft, bevor ein Paket das Haus verlässt, und das Waffenbuch (Bound Book) des Hauses wird aktuell gehalten.

Version 3.7 bringt außerdem **E-Mail-Kampagnen**: eine E-Mail an alle Kunden einer Liste, in der Sprache des jeweiligen Kunden, mit den Ergebnissen pro Kunde: zugestellt, geöffnet, geklickt oder unzustellbar.

Version 3.7 zeigt außerdem den **Zustellstatus der Backoffice-E-Mails**: bei Rechnungen, Abrechnungen und den anderen E-Mails des Systems, ob jede zugestellt, geöffnet oder unzustellbar war, und ein Kunde, dessen Adresse nicht existiert, wird gesperrt.

Mit Version 3.7 können Sie außerdem **die Lose einer Einlieferung** aus einer Tabelle importieren, direkt auf der Einlieferungsseite.

Version 3.7 bringt außerdem **Ask AI**, einen Assistenten in der oberen Leiste: Stellen Sie eine Frage in einfachen Worten zu Ihren Auktionsdaten oder zum Backoffice und erhalten Sie die Antwort mit ihren Quellen, einem Diagramm oder einem Graphen. Ask AI findet außerdem Datensätze, öffnet gefilterte Listen und bereitet Aktionen vor, die Sie bestätigen.

Version 3.7 macht außerdem aus den geführten **Lektionen** einen ganzen Kurs: mehr als 80 Lektionen, nach Themen geordnet, in einem Fenster **Lektionen** der oberen Leiste, auf jeder Website.

Version 3.7 bringt außerdem **E-Rechnungen für Deutschland**: Ab dem 1. Januar 2027 muss eine Rechnung an einen deutschen Geschäftskunden eine E-Rechnung sein, und Circuit Auction stellt jede Rechnung im Format ZUGFeRD aus, einem PDF, das die Rechnung als Daten enthält.

Version 3.7 ändert außerdem die **Kreditkartengebühr**: Die Gebühr steht auf der Rechnung unter der Zwischensumme (der deutsche Steuermodus bleibt, wie er ist), sie kann erst dann hinzugefügt werden, wenn der Käufer tatsächlich auf der Website mit Karte zahlt, und die Rechnung trägt einen QR-Code, der den Käufer zum Bezahlen anmeldet.

## Ask AI

> Wenden Sie sich an Circuit Auction, um Ask AI freizuschalten. Für die verbrauchten KI-Tokens fallen zusätzliche Kosten an.

**Ask AI** in der oberen Leiste beantwortet Fragen zu Ihren eigenen Auktionsdaten und zur Bedienung des Backoffice. Es öffnet sich als Bereich auf der rechten Seite, sodass Ihre Seite sichtbar bleibt. Die vollständige Anleitung finden Sie unter [Ask AI](/ask-ai/README.md), alle Videos unter [Tutorials → Ask AI](/tutorials/ask-ai.md) (auf Englisch).

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-intro/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-intro/final.mp4">Download the video</a>.</video>

### Fragen zu Ihren Daten

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-sale-questions/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-sale-questions/final.mp4">Download the video</a>.</video>

- Fragen Sie in einfachen Worten: „Welche Lose der Auktion Memorabilia wurden am teuersten verkauft?“, „Welche Rechnungen haben einen offenen Betrag?“, „Welche Kunden interessieren sich für China?“.
- Ask AI kennt Ihre Lose, Auktionen und Sessions, Rechnungen und Zahlungen, Kunden mit ihren Geboten und Käufen, Einlieferungen und Abrechnungen, Sendungen, Aufgaben und Prüfungen. Die Zahlen einer Antwort werden beim Fragen aus der Datenbank gelesen.
- Antworten zu mehreren Datensätzen kommen als Tabelle, und jedes Los, jede Rechnung und jeder Kunde darin ist ein Link. **Quellen** unter der Antwort listet die Datensätze, aus denen sie entstanden ist, Lose mit ihrem Foto.
- Fragen zur Bedienung („Wie erstelle ich eine Einlieferungsabrechnung?“) beantwortet Ask AI aus diesem Handbuch, mit einem Link zur Seite.
- Stellen Sie Anschlussfragen in derselben Unterhaltung, ohne alles zu wiederholen. Unterhaltungen bleiben erhalten, **+** beginnt eine neue.
- Der **Auktionskontext** der Seite wird berücksichtigt, und Ask AI sieht nur, was Ihr Benutzerkonto sehen darf.

Siehe [Asking Questions](/ask-ai/asking-questions.md).

### Diagramme und der Beziehungsgraph

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-charts/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-charts/final.mp4">Download the video</a>.</video>

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-relationship-graph/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-relationship-graph/final.mp4">Download the video</a>.</video>

- Eine Antwort mit vergleichbaren Zahlen erhält ein Diagramm, das nur aus den zitierten Datensätzen gezeichnet wird. Fragen Sie mit dem Wort *Diagramm* gezielt danach.
- Fragen nach Verbindungen („Welche Kunden haben auf dieselben Lose geboten wie Thomas Taylor?“) beantwortet ein interaktiver Graph aus Kunden, Losen, Auktionen und Rechnungen. Ziehen Sie einen Punkt, um ihn zu entwirren, klicken Sie darauf, um den Datensatz zu öffnen.

### Finden, öffnen und handeln

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-find-and-open/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-find-and-open/final.mp4">Download the video</a>.</video>

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-actions/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-actions/final.mp4">Download the video</a>.</video>

- Fragen Sie nach einem Kunden, einem Los oder einer gefilterten Liste („Filtere die Kundenliste auf die freigegebenen Kunden“): Ask AI bereitet einen kurzen **Plan** vor, Sie klicken auf **Plan ausführen**, die Seite öffnet sich und ein Zeiger zeigt, wo Sie sind.
- Ask AI kann auch Daten ändern: eine Aufgabe anlegen, einen Status ändern, eine E-Mail senden, eine Zahlung erfassen und mehr. Nichts geschieht ohne Sie: Zuerst kommt der Plan, dann hält jeder Schritt, der Daten ändert, an einer eigenen Schaltfläche mit den genauen Werten an. Manche Aktionen lassen sich rückgängig machen.
- Ask AI kennt den Datensatz, den Sie gerade ansehen: Öffnen Sie einen Kunden und fragen Sie dann nach „diesem Kunden“.
- Massenaktionen wie eine Massen-E-Mail werden in Schritte aufgeteilt, die Sie prüfen; die Bestätigung nennt die Vorlage und die Zahl der Kunden.
- Ihr Administrator legt fest, wie weit Ask AI gehen darf, vom reinen Öffnen von Seiten bis zu Massenaktionen, und jede Aktion wird mit Ihrem Namen unter **Aktivitäten** protokolliert.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-bulk-email/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-bulk-email/final.mp4">Download the video</a>.</video>

Siehe [Finding Things and Actions](/ask-ai/actions.md).

### Ähnliche Lose, Vorschläge und KI-Katalogisierung

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-similar-items/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-similar-items/final.mp4">Download the video</a>.</video>

- **Ähnliche finden** im Reiter **AI Tools** eines Loses findet die Lose mit derselben Bedeutung, nicht nur die mit denselben Wörtern.
- Fragen Sie „Welche Lose dieser Auktion sollte ich John Johnson vorschlagen?“: Ask AI berücksichtigt, was der Kunde gekauft, geboten und als Interesse angegeben hat, und antwortet mit Loskarten, die beste Übereinstimmung zuerst.

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ai-item-cataloguing/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ai-item-cataloguing/final.mp4">Download the video</a>.</video>

- **Mit KI erzeugen** im selben Reiter schreibt Titel, Untertitel und Beschreibung eines Loses aus seinen Fotos, mit einem Vorschlag für Kategorie, Schätzpreis und Zustand. Mit **Verfeinern** bitten Sie Feld für Feld um Änderungen; jede Version bleibt erhalten. Am Los ändert sich nichts, bis Sie übernehmen und speichern.

Siehe [Similar Lots and AI Cataloguing](/ask-ai/similar-items.md).

### Der RAG Inspector und Claude

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-inspector/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-inspector/final.mp4">Download the video</a>.</video>

- Administratoren betreuen Ask AI auf der neuen Seite **RAG Inspector**: der Zustand der Dienste, wie viel Ihrer Daten indexiert ist, die verwendeten KI-Modelle, ein Playground, der jeden Schritt einer Antwort zeigt, die letzten Fragen und Aktionen und die Liste der Aktionen, die Ask AI ausführen kann.
Siehe [The RAG Inspector](/ask-ai/inspector.md).

### Claude, ChatGPT und Grok (MCP)

Ihr Backoffice lässt sich über MCP mit **Claude** (claude.ai, Claude Desktop, Claude Code), **ChatGPT** oder **Grok** verbinden. Sie fragen dann die KI-App, die Sie ohnehin nutzen, in einem normalen Chat nach Ihren Auktionsdaten, und sie antwortet aus Ihren Datensätzen, mit Links dorthin.

- Fügen Sie die MCP-Adresse Ihres Backoffice in der App als benutzerdefinierten Connector hinzu und melden Sie sich mit Ihrem eigenen Backoffice-Benutzer an: Die App sieht und tut nur, was Sie dürfen.
- Standardmäßig wird nur gelesen. Die App darf außerdem Aktionen vorbereiten, wenn Sie das auf der Anmeldeseite erlauben, und Aktionen, die Daten ändern, nur ausführen, wenn Circuit Auction das für Ihre Website freigegeben hat und Sie jede einzeln bestätigen.
- Administratoren sehen den MCP-Server und seine Werkzeuge im Reiter **MCP** des RAG Inspector.

Die Schritt-für-Schritt-Anleitung für jede App finden Sie unter [Connecting Claude, ChatGPT or Grok (MCP)](/ask-ai/mcp.md) (auf Englisch).

### Gut zu wissen

- Ask AI wird von Circuit Auction pro Website freigeschaltet; die verbrauchten KI-Tokens werden zusätzlich zu Ihrem Tarif berechnet.
- Drei Berechtigungen steuern es: **Use Ask AI**, **Use the Ask AI agent** (Datensätze finden und Aktionen vorbereiten) und **Administer Ask AI** (der RAG Inspector).
- E-Mail-Adressen, Telefonnummern und Straßenadressen der Kunden sind nie Teil des Textes, den Ask AI durchsucht; eine Adresse zählt nur mit Stadt und Land. Ihr Administrator kann Ask AI erlauben, einen Kunden über seine E-Mail-Adresse zu finden.
- Die Antworten schreibt ein KI-Modell: Prüfen Sie die Quellen, bevor Sie auf Grundlage einer wichtigen Zahl handeln.

## Vorgeschlagene Lose für einen Kunden

Die Kundenseite listet im Reiter **E-Mails** die Lose der gewählten Auktion, die zum Kunden passen, die besten zuerst: **Vorgeschlagene Lose in dieser Auktion**.

- Jedes Los sagt, warum es vorgeschlagen wird: ähnlich einem Los, das der Kunde gewonnen oder auf das er geboten hat, auf seiner Merkliste oder in einer Kategorie, in der er kauft.
- **Zur E-Mail hinzufügen** fügt den Link des Loses auf Ihrer Website in die E-Mail darunter ein, bereit zum Senden.
- Mit Ask AI werden auch Lose gefunden, die dasselbe bedeuten wie die früheren Lose des Kunden, selbst in einer anderen Kategorie (Kennzeichen **AI**).
- Jede Nacht erhält ein Kunde der Stufe A oder B mit mindestens 3 passenden Losen in einer kommenden Auktion eine Aufgabe **CRM: lot matches**, die auf diese Vorschläge verweist.

Siehe [Suggested Lots](/client/suggested-lots.md) (auf Englisch).

## Lektionen

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ask-ai-training/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ask-ai-training/final.mp4">Download the video</a>.</video>

Die geführten Lektionen sind jetzt ein Kurs aus mehr als 80 Lektionen, eine für jede Seite des Backoffice, auf Deutsch und Englisch.

- Ein neuer Link **Lektionen** in der oberen Leiste (der Doktorhut) öffnet ein Fenster mit den Lektionen nach Themen: Erste Schritte, Kunden & CRM, Auktionen & Lose, Gebote, Einlieferungen & Abrechnungen, Rechnungen & Zahlungen, Versand, FFL, Berichte & Buchhaltung, Nachrichten, Aufgaben & Support.
- Ein **Suchfeld** oben filtert die Liste beim Tippen; die Eingabetaste startet die erste passende Lektion.
- Eine Lektion führt über die echte Seite: Ein Zeiger zeigt jedes Bedienelement und erklärt es. Wo ein Klick nötig ist, klicken Sie auf das hervorgehobene Element, sonst geht es mit **Weiter** voran. Schließen Sie den Zeiger, um jederzeit aufzuhören.
- Eine Lektion zu einem Datensatz sagt, was Sie zuerst öffnen müssen („Öffnen Sie zuerst eine Rechnung“), und die Lektionen zu einer neuen Funktion zeigen deren Version („Neu in 3.5“).
- Die Lektionen gibt es auf **jeder Website**, mit oder ohne Ask AI, ohne zusätzliche Kosten.

Siehe [Guided Lessons](/ask-ai/training.md).

## FFL (Schusswaffen)

Die FFL-Funktion ist ein optionales Modul, das pro Website eingeschaltet wird. Die vollständige Anleitung finden Sie unter [FFL (Firearms)](/ffl/README.md).

Eine Schusswaffe, von ihrer Ankunft im Auktionshaus bis zum Paket, das an den Händler abgeht:

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ffl-full-flow/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ffl-full-flow/final.mp4">Download the video</a>.</video>

### Händlerlizenzen beim Kunden

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ffl-client-licences/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ffl-client-licences/final.mp4">Download the video</a>.</video>

Ein neuer Reiter **FFL** auf der Kundenseite listet die Händlerlizenzen auf, die der Kunde verwenden darf, jede mit ihrem Status: *Gültig*, *Zu prüfen*, *Address not checked*, *Abgelaufen* oder *Inactive*.

- Eine Lizenz wird einmal erfasst und kann mit mehreren Kunden verknüpft werden.
- **Check now** schlägt die Lizenz in EZ nach, dem Waffenbuch-System des Hauses, und aktualisiert den Lizenzinhaber, die Adresse und das Ablaufdatum.
- Verwendete Lizenzen werden jeden Tag erneut nachgeschlagen; eine Lizenz, die nicht mehr gültig ist, wird *Inactive*, und die Pakete an diesen Händler werden markiert.

Siehe [Dealer Licences](/ffl/dealer-licences.md).

### FFL-Feld und Schusswaffen-Lose auf der Rechnung

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ffl-invoice-dealer/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ffl-invoice-dealer/final.mp4">Download the video</a>.</video>

- Ein Los, bei dessen **Art** das Häkchen **FFL erforderlich** gesetzt ist, ist ein Schusswaffen-Los. Es trägt ein Symbol in der Losspalte der Rechnung.
- Die Rechnung zeigt ein FFL-Feld: den Händler des Käufers, dessen Status und was noch fehlt.
- Eine Rechnung mit Schusswaffen-Losen wird nur mit einer gültigen Lizenz oder bei einer Abholung freigegeben. Eine gemischte Rechnung wird **Partially Released**: Ihre anderen Lose dürfen versendet werden, während die Schusswaffen-Lose auf den Händler warten.
- Die Rechnung listet ihre Lose nach Ziel auf: an den FFL-Händler, an den Käufer, abgeholt und noch nicht versendet.

Siehe [Invoices and the Buyer's Dealer](/ffl/invoices-and-buyer-request.md).

### Der Käufer benennt seinen Händler auf der Website

- Wenn eine Rechnung einen Händler benötigt, erhält der Käufer eine E-Mail mit einem Link, der mit einem Klick in sein Konto führt, eine Aufgabe **FFL erforderlich** wird angelegt und die Rechnung erhält das Kennzeichen **FFL requested**. Erinnerungen folgen, und die E-Mails werden auf der Rechnung unter **E-Mails und Dokumente** aufgelistet.
- Unter **My Account** kann der Käufer im neuen Abschnitt **FFL dealer** einen Händler über dessen FFL-Nummer hinzufügen, eine Kopie der Lizenz anhängen und für jede Rechnung einen Händler oder **pickup at the auction house** (Abholung im Auktionshaus) wählen.
- Der Käufer gibt nur die FFL-Nummer ein: Der Lizenzinhaber, die Adresse und das Ablaufdatum werden geladen und schreibgeschützt angezeigt.

### FFL-Sendungen

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ffl-shipments-ffl-view/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ffl-shipments-ffl-view/final.mp4">Download the video</a>.</video>

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ffl-morning-validation/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ffl-morning-validation/final.mp4">Download the video</a>.</video>

- Schusswaffen-Lose kommen in eine **FFL-Sendung**, die an den Händler und nie an den Käufer adressiert ist. Die anderen Lose der Rechnung, einschließlich Munition, kommen in eine normale Sendung an den Käufer.
- Beide Sendungen werden mit der Rechnung angelegt, und das FFL-Feld kann die fehlenden anlegen.
- Eine Sendung, die weder eine FFL-Sendung noch eine Abholung ist, lehnt Schusswaffen-Lose ab.
- Eine Los-Art mit dem Häkchen **USPS only** (standardmäßig Pistol und Revolver) schränkt die angebotenen Versanddienstleister ein.
- **Morning address validation** (morgendliche Adressprüfung): Eine FFL-Sendung, die heute oder morgen fällig ist, kann kein Etikett erhalten und das Haus nicht verlassen, bevor die Prüfung der Lizenz und der Adresse des Händlers an diesem Morgen bestanden ist. **Validate now** und **Use the new address** decken die Ausnahmen ab.
- **Dealer packing slip** (Packzettel für den Händler): eine Seite pro FFL-Sendung, mit Seriennummern und ohne Preise; mehrere auf einmal von der Seite Sendungen aus.
- Die Seite **Sendungen** hat eine Ansicht **FFL only** mit Zählern pro Phase, Filtern nach Phase und Leerlauf sowie den Aktionen jeder Zeile.
- Die Übersichtsleiste einer FFL-Sendung auf dem Reiter **Shipping & Packing** zeigt den Händler, die Lizenz, die Adressprüfung und den Stand im Waffenbuch.

Siehe [FFL Shipments](/ffl/ffl-shipments.md).

### Das Waffenbuch

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/ffl-bound-book/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/ffl-bound-book/final.mp4">Download the video</a>.</video>

- Schusswaffen-Lose werden von der Einlieferung aus in das Waffenbuch eingetragen (**Log in bound book**) oder automatisch, wenn die Einlieferung als erhalten markiert wird.
- Die Schusswaffen-Lose einer Einlieferung können vorher aus einer Tabelle geladen werden: siehe [Lose auf der Einlieferungsseite importieren](#lose-auf-der-einlieferungsseite-importieren).
- Sie werden ausgetragen, wenn der Versanddienstleister das Paket scannt, oder bei einer Abholung mit der Referenz des Formulars 4473.
- Jedes Los zeigt seinen Bestandsstatus; die Losliste hat eine neue Spalte und einen neuen Filter **Inventory (FFL)**.
- Eine neue Seite **FFL bound book** listet jede Zeile auf und was Aufmerksamkeit braucht: fehlgeschlagene Zeilen, Zeilen, die seit mehr als einem Tag ausstehen, Lose, die das Haus verlassen haben, aber noch im Buch stehen, nicht eingetragene Lose und Pakete mit Etikett, die der Versanddienstleister nie gescannt hat.

Siehe [The Bound Book](/ffl/bound-book.md).

### Einstellungen

Ein neuer Reiter **FFL** in den Server Settings enthält die Verbindung zu EZ (aus, Probelauf, live oder Demo), die Uhrzeiten der täglichen Prüfungen, die E-Mails der Händleranfrage an den Käufer und die eigene Lizenz des Hauses. Siehe [FFL Settings](/ffl/ffl-settings.md).

## Lose auf der Einlieferungsseite importieren

Die Einlieferungsseite hat einen neuen Reiter **Import items**: Laden Sie die Lose dieser Einlieferung aus einem Google Sheet oder einer CSV-Datei, so wie es **Item Import** der Auktion für eine ganze Auktion tut.

- Die Tabelle braucht **keine Spalte für Einlieferung oder Einlieferer**: Jede Zeile wird ein Los der Einlieferung, auf der Sie sich befinden, in deren Auktion. Der Import legt nie eine Einlieferung oder einen Kunden an.
- Jede Einlieferung hat **ihren eigenen Import und ihre eigene Ergebnistabelle**. Mehrere Einlieferungen einer Auktion können jeweils aus ihrer eigenen Tabelle geladen werden, und die Zeilen-IDs einer Tabelle müssen nur innerhalb dieser Einlieferung eindeutig sein.
- Dieselben Aktionen wie bei der Auktion: **Importelemente in die Warteschlange stellen** (nur neue Zeilen), **Fehlgeschlagene Importlose in die Warteschlange stellen**, **Queue update All items data** und **Ergebnisse laden** mit dem Grund jeder fehlgeschlagenen Zeile.
- Eine Einlieferung, die noch keine Auktion hat, kann geladen werden; ihre Lose werden ohne Auktion angelegt.

Siehe [Items of a Consignment](/data-migration/items-consignment.md).

## E-Rechnungen für Deutschland (ZUGFeRD)

Ab dem 1. Januar 2027 verlangt das deutsche Recht für jede Rechnung an einen deutschen Geschäftskunden eine **E-Rechnung**: Ein einfaches PDF ist für diese Kunden keine gültige Rechnung mehr. Die E-Rechnungs-Funktion ist ein optionales Modul, das pro Website eingeschaltet wird. Die vollständige Anleitung finden Sie unter [E-Rechnungen (ZUGFeRD)](/de/e-invoices/README.md).

### Jede Rechnung wird als ZUGFeRD-PDF ausgestellt

- Wenn eine Rechnung oder eine Gutschrift den Status **Fertig** erhält, wird ihre E-Rechnung ausgestellt: das übliche PDF, das die Rechnung als Daten in sich trägt (ZUGFeRD 2.5 / Factur-X, Profil EN 16931).
- Jeder Käufer erhält eine, ob geschäftlich oder privat, in Deutschland oder im Ausland. Das PDF lässt sich öffnen und drucken wie jedes andere.
- Die Zahlen der E-Rechnung sind die Zahlen, die auf der Rechnung gedruckt sind. An der Berechnung einer Rechnung ändert sich nichts.
- Jede E-Rechnung wird bei der Ausstellung gegen die offiziellen Regeln geprüft und bleibt von da an unverändert.

### Das Feld der E-Rechnung und ihr Status

- Die Seite einer Rechnung, einer Gutschrift und einer Einlieferungsabrechnung zeigt die E-Rechnung mit ihrem Status, dem **PDF**, dem **XML** und dem Ergebnis der Prüfung.
- **Gültig**: Das ist, was der Kunde erhält. **Blocked**: Die Prüfung ist bei einem deutschen Geschäftskunden fehlgeschlagen, und die Rechnung kann erst nach der Korrektur per E-Mail versendet werden. **Invalid**: Die Prüfung ist bei einem anderen Kunden fehlgeschlagen; die Rechnung wird markiert und kann weiterhin als normales PDF versendet werden.
- Beim Versand einer Rechnung per E-Mail wird das ZUGFeRD-PDF von selbst angehängt.
- Eine Rechnung kann wieder geöffnet werden, bis ihre E-Rechnung das Haus verlassen hat. Danach wird sie mit **Stornieren und neu ausstellen** korrigiert, nie geändert.

Siehe [Ausstellen und Versenden](/de/e-invoices/issuing-and-sending.md).

### Einlieferungsabrechnungen

- Auch die Abrechnung eines geschäftlichen Einlieferers wird als E-Rechnung ausgestellt: **ein Dokument, unter der Nummer der Abrechnung**, mit den verkauften Losen als Positionen und der Provision und den Gebühren als Abzügen.
- Die Abrechnung sieht aus wie bisher, und am Export in die Buchhaltung ändert sich nichts.
- Ein privater Einlieferer erhält die Abrechnung wie bisher als PDF.

Siehe [Einlieferungsabrechnungen](/de/e-invoices/issuing-and-sending.md#einlieferungsabrechnungen).

### Neue Felder beim Kunden

Neben **USt-IdNr.** hat ein Kunde jetzt eine **Tax number** (die deutsche Steuernummer), einen **E-invoice customer type** (Automatisch, Private oder Geschäftlich) und eine **Invoice e-mail**. Ein deutscher Geschäftskunde braucht eine E-Mail-Adresse und eine USt-IdNr. oder eine Steuernummer.

Siehe [Kundendaten für E-Rechnungen](/de/e-invoices/client-data.md).

### Der Reiter E-Invoices

- Ein neuer Reiter **E-Invoices** auf der Seite **Buchhaltung exportieren** listet jede E-Rechnung auf, mit Filtern nach Nummer, Art, Status, Ausstellungsdatum und Auktion sowie einer Zählung pro Status, die auf einen Blick zeigt, was Aufmerksamkeit braucht.
- **Export ZIP** erstellt eine Datei mit dem PDF und dem XML der E-Rechnungen einer Auktion oder eines Zeitraums, für das Archiv und den Steuerberater.
- Ein Archivsystem kann die E-Rechnungen selbstständig abrufen.

Siehe [Der Reiter E-Rechnungen](/de/e-invoices/e-invoices-tab.md).

### Einstellungen

Ein neuer Reiter **E-Invoice** in den Server Settings enthält den rechtlichen Namen, die Adresse, die USt-IdNr. und die Bankverbindung des Auktionshauses, die Zahlungsbedingungen und das Leistungsdatum. Siehe [Einstellungen für E-Rechnungen](/de/e-invoices/e-invoice-settings.md).

### Gut zu wissen

- Die E-Rechnungs-Funktion wird pro Website von Circuit Auction eingeschaltet.
- Rechnungen, die vor dem Einschalten fertiggestellt wurden, haben keine E-Rechnung.
- Proforma-Rechnungen, Zahlungserinnerungen und Kontoauszüge sind keine Rechnungen und bleiben, wie sie sind.
- Die „korrigierte Rechnung“ des Standards ist nicht Teil dieser Version: Eine falsche Rechnung wird wie heute storniert und neu ausgestellt.

## Kreditkartengebühr und der QR-Code zur Zahlung

Die vollständige Anleitung steht unter [Credit Card Fee](/accounting/credit-card-fee.md).

### Die Gebühr unter der Zwischensumme

![Die Summen einer Rechnung mit der Zeile Kreditkartengebühr unter der Zwischensumme](../../assets/screenshots/cc-fee-invoice-under-subtotal.png)

- Die **Kreditkartengebühr** wird als eigene Zeile direkt unter der Zwischensumme gedruckt, und sie ist Teil der Gesamtsumme.
- MwSt. oder Sales Tax auf die Gebühr richtet sich nach der Einstellung der Zusatzkosten **Kreditkartengebühr** (mit oder ohne MwSt. / Sales Tax), wie bei allen Zusatzkosten.
- Eine vor dieser Version abgeschlossene Rechnung behält ihre Beträge; erneut gedruckt zeigt sie die Gebühr unter der Zwischensumme.
- Der deutsche Steuermodus bleibt unverändert: Die Gebühr steht weiterhin über der Zwischensumme, mit der Zeile **Total include fee**.

### Die Gebühr beim Bezahlen mit Karte

![Der Reiter Credit Card - payments mit den zwei neuen Einstellungen](../../assets/screenshots/cc-fee-settings.png)

- Eine neue Einstellung, **Add CC fee dynamically** (Server Settings, **Credit Card - payments**, standardmäßig aus): Rechnungen werden ohne die Gebühr abgeschlossen, und die Gebühr wird hinzugefügt, wenn der Käufer auf der Website mit Karte zahlt.
- **Eine Gebühr pro Kartenzahlung**, auf den gezahlten Betrag: Wer einen Teil mit Karte und den Rest per Scheck zahlt, zahlt die Gebühr nur auf den Kartenteil.
- Die Kasse der Website zeigt den Betrag, die Gebühr und den abgebuchten Gesamtbetrag, bevor der Käufer bestätigt.
- Eine abgelehnte Karte lässt die Rechnung, wie sie war. Wird eine Kartenzahlung erstattet, wird ihre Gebühr von der Rechnung genommen.
- Keine Gebühr bei PayPal, bei von Mitarbeitern erfassten Zahlungen oder auf einer Rechnung, die bereits eine von Hand hinzugefügte Gebühr trägt.

### Der Zahlungsabschnitt der Rechnung

![Der Zahlungsabschnitt einer Rechnung mit dem QR-Code und den beiden Summen](../../assets/screenshots/cc-fee-invoice-payment-section.png)

- Eine neue Einstellung, **Print the payment QR code on the invoice** (Server Settings, **Credit Card - payments**, standardmäßig aus): Die Standard-Rechnungsvorlage druckt auf einer Rechnung mit offenem Betrag einen **QR-Code**. Er meldet den Käufer auf der Website an und öffnet die Abrechnungsseite.
- Der Code ist **7 Tage gültig**, und die Rechnung sagt das neben dem Code. Danach meldet sich der Käufer wie gewohnt an.
- Ist **Add CC fee dynamically** eingeschaltet, druckt die Rechnung außerdem die beiden Summen: **Scheck / Überweisung (ohne Gebühr)** und **Kreditkarte (3 % Gebühr)**.
- Der Ein-Klick-Link der E-Mail zur FFL-Händleranfrage ist jetzt ebenfalls 7 Tage gültig.

### Die Überweisungsgebühr und die bevorzugte Zahlungsart

- Ein neuer Typ von Zusatzkosten, **Wire fee**, und eine neue Einstellung, **Add wire fee dynamically** (Server Settings, **Credit Card - payments**, standardmäßig aus). Die Gebühr ist der Standardwert der Zusatzkosten: ein Betrag wie `25` oder ein Prozentsatz wie `1%`.
- Die Gebühr wird einmal zur Rechnung hinzugefügt, wenn der Käufer auf der Website **Per Überweisung zahlen** wählt und bestätigt. Die Rechnung druckt einen **zweiten QR-Code**, der diese Bestätigung öffnet; das Scannen allein ändert nichts.
- Ein Kunde hat ein neues Feld, **Bevorzugte Zahlungsart** (Kreditkarte, Überweisung, Scheck oder bar): Die Rechnungen eines Kunden, der die Karte bevorzugt, werden mit der prozentualen Kreditkartengebühr abgeschlossen, die eines Kunden, der die Überweisung bevorzugt, mit der Überweisungsgebühr.
- Auf der Website kann der Käufer **Ich zahle per Scheck oder bar** antworten: Die Gebühren werden von der Rechnung genommen und die Kartenzahlung wird für sie ausgeblendet. Der Käufer kann wieder zur Karte oder zur Überweisung wechseln.
- Eine bei der Zahlung hinzugefügte Gebühr (Karte oder Überweisung) ist jetzt ein fester Zusatzkostenposten der Rechnung: Steuern und Buchhaltungsexporte behandeln sie wie jeden anderen Posten, und sie wird unter der Zwischensumme gedruckt.

### Hinweisfelder und Zahlungs-Tokens

- Vier neue Texte für die Rechnung, je Sprache (Server Settings, **Invoice PDF**): **General payment notice**, **No fee instruction**, **Sales tax policy**, **Shipping information**. Jeder wird auf der Standardrechnung in einem Feld im Design des Zahlungsabschnitts gedruckt, mit einem Symbol.
- Eine neue Einstellung, **Display notices on top of invoice PDF**: Der Zahlungsabschnitt und die Hinweisfelder werden vor den Losen und den Summen gedruckt.
- Neue Tokens für die Rechnungs-E-Mail: `@total-due`, `@total-due-card`, `@total-due-wire`, `@payment-url`, `@payment-url-wire`, `!payment-button` und die vier Hinweise (`!payment-notice`, `!no-fee-instruction`, `!sales-tax-policy`, `!shipping-information`).
- Die Standardvorlage der **Invoice**-E-Mail einer neuen Website nennt jetzt den offenen Betrag und enthält die Schaltfläche **Pay Securely Online** sowie die Hinweise; es gibt sie in sechs Sprachen. Bestehende Websites behalten ihre Vorlage.

### Gut zu wissen

- Der Zahlungsabschnitt gehört zur Standard-Rechnungsvorlage. Eine Website mit eigener Rechnungsvorlage erhält ihn nicht.
- Websites, die die Einstellung ausgeschaltet lassen, fügen die Gebühr weiterhin von Hand hinzu; für sie ändert sich nur die Stelle der Gebührenzeile.

## US-Sales-Tax nach County

- Eine neue Einstellung, **List of counties to include** (Server Settings, **Invoice & Tax**), neben **List of states to include**: Sie begrenzt die Sales Tax eines Bundesstaats auf die aufgeführten Countys, geschrieben `STATE:County`, zum Beispiel `CA:Los Angeles`.
- Ein Bundesstaat mit einem County in der Liste wird nur in diesem County besteuert: Ein Käufer desselben Bundesstaats in einem anderen County zahlt keine Sales Tax. Das ist für ein Auktionshaus gedacht, dessen Umsatz unter der Schwelle für die Steuerpflicht im ganzen Bundesstaat liegt und das nur die Steuer seines eigenen Countys erhebt.
- Ein Bundesstaat ohne County in der Liste wird wie bisher überall besteuert. Bleibt die Einstellung leer, werden weiterhin ganze Bundesstaaten besteuert.
- Das County der Käuferadresse kommt vom selben Dienst, der den Steuersatz liefert. Lässt sich das County nicht ermitteln, zeigt die Rechnung einen Steuerfehler, statt die Steuer wegzulassen.
- Die Einstellung gilt für Rechnungen, die ab dann berechnet werden.

## E-Mail-Kampagnen

Beginnen Sie mit der [Übersicht der E-Mail-Kampagnen](/de/email-campaigns/README.md): woraus eine Kampagne besteht, der übliche Ablauf und die Begriffe, die auf den Seiten verwendet werden.

### Adress-/ Mailinglisten: eine Seite, drei Reiter

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/email-campaigns-mailing-lists/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/email-campaigns-mailing-lists/final.mp4">Download the video</a>.</video>

![Der Reiter Kundenliste: die Listenauswahl und die Kunden der Liste mit ihrer E-Mail-Adresse](../../assets/screenshots/mailing-lists-client-list.png)

Die Seite **Adressexport** heißt jetzt **Adress-/ Mailinglisten** und hat drei Reiter:

- **Exporte**: wie bisher eine Liste mit Filtern erstellen und jede Liste sehen, die erstellt wurde.
- **Kundenliste**: die Kunden einer Liste, mit ihrer E-Mail-Adresse neben der Postadresse. Klicken Sie unter **Export History** auf den Titel einer Liste, um sie hier zu öffnen, oder wählen Sie sie in der Auswahl **Liste**. Kunden werden auf diesem Reiter von Hand hinzugefügt und entfernt.
- **E-Mail-Kampagnen**: die Kampagnen, die an eine Liste gesendet wurden, und die Schaltfläche **E-Mail-Kampagne erstellen**.

Siehe [Kundenlisten](/de/email-campaigns/mailing-lists.md).

### Kampagnenvorlagen

![Die Seite E-Mail-Vorlagen mit der geöffneten Gruppe E-Mail-Kampagnen und einer ausgewählten Kampagnenvorlage](../../assets/screenshots/email-templates-campaign-group.png)

Die E-Mail einer Kampagne wird auf der Seite **E-Mail-Vorlagen** geschrieben, als Vorlage mit dem neuen Ziel **E-Mail-Kampagnen**. Sie hat einen Betreff und einen Text pro Sprache sowie Tokens wie den Kundennamen, die für jeden Kunden ersetzt werden. Die Kampagnenvorlagen haben ihre eigene Gruppe in der Liste der Vorlagen.

Siehe [E-Mail schreiben](/de/email-campaigns/create-and-send-a-campaign.md#e-mail-schreiben).

### Eine Kampagne erstellen und prüfen, wer sie erhält

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/email-campaigns-campaign-setup/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/email-campaigns-campaign-setup/final.mp4">Download the video</a>.</video>

![Ein Kampagnenentwurf: Name, Art der E-Mail, Vorlage, Absender und wer sie erhält](../../assets/screenshots/email-campaign-setup.png)

Eine Kampagne ist eine Vorlage, die an eine Liste gesendet wird. Eine neue Kampagne ist ein **Entwurf**, bis sie gesendet wird:

- Geben Sie ihr einen Namen, eine **Art der E-Mail** (*Auction announcements*, *Catalogue online*, *Results* oder *News and offers*) und eine Vorlage. Der Absendername und die Antwortadresse können für eine einzelne Kampagne geändert werden.
- **Wer sie erhält** zählt die Kunden der Liste, wie viele die E-Mail bekommen werden und warum die anderen übersprungen werden: keine E-Mail-Adresse, *Block emails* beim Kunden angehakt, eine Adresse, die zuvor unzustellbar war, zwei Kunden mit derselben Adresse und so weiter.
- Die E-Mail geht an die erste E-Mail-Adresse des Kunden, nie an die zweite.

Siehe [Kampagne erstellen und senden](/de/email-campaigns/create-and-send-a-campaign.md) und [Prüfen, wer sie erhält](/de/email-campaigns/create-and-send-a-campaign.md#prüfen-wer-sie-erhält).

### Vorschau, Test, Senden oder Planen

![Die Vorschau der E-Mail, die Testadresse und der Block zum Senden](../../assets/screenshots/email-campaign-preview-send.png)

- **Vorschau anzeigen** zeigt die E-Mail so, wie ein Kunde der Liste sie erhält, in der Sprache, die Sie wählen.
- **Test senden** sendet sie an Ihre eigene Adresse; der Betreff beginnt mit *[Test]*.
- **Jetzt senden** bittet Sie um Bestätigung, mit der Anzahl der Kunden und dem Namen der Liste. **Planen** sendet die Kampagne von selbst an dem Datum und zu der Uhrzeit, die Sie wählen.
- Während eine Kampagne gesendet wird, zeigt die Seite den Fortschritt. **Pausieren**, **Fortsetzen** und **Kampagne stoppen** wirken auf die E-Mails, die noch nicht hinausgegangen sind.
- Eine Kampagne pausiert sich selbst, wenn zu viele ihrer E-Mails unzustellbar sind, um den Ruf Ihrer Absenderadresse zu schützen.

Siehe [Vorschau und Test](/de/email-campaigns/create-and-send-a-campaign.md#vorschau-und-test), [Senden oder planen](/de/email-campaigns/create-and-send-a-campaign.md#senden-oder-planen) und [Während des Versands](/de/email-campaigns/create-and-send-a-campaign.md#während-des-versands).

### Kampagnenergebnisse

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/email-campaigns-campaign-results/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/email-campaigns-campaign-results/final.mp4">Download the video</a>.</video>

![Die Seite einer gesendeten Kampagne: die Zahlen, die Öffnungen und Klicks im Zeitverlauf und die angeklickten Links](../../assets/screenshots/email-campaign-results.png)

Die Seite einer gesendeten Kampagne zeigt, was mit ihr geschehen ist:

- Die Zahlen: Empfänger, zugestellt, geöffnet, geklickt, unzustellbar, abgemeldet und Spam-Beschwerden, jeweils mit ihrem Prozentsatz.
- **Öffnungen und Klicks im Zeitverlauf**, Stunde für Stunde über die ersten zwei Tage.
- **Angeklickte Links**: jeder Link der E-Mail mit seinen Klicks und der Anzahl der Personen, die ihn angeklickt haben.
- **Empfänger**: jeder Kunde der Kampagne mit dem Status seiner E-Mail, dem Zeitpunkt der Öffnung, der Anzahl der Klicks und, bei einer unzustellbaren E-Mail oder einem übersprungenen Kunden, dem Grund.

Eine Adresse, die unzustellbar war, und ein Kunde, der eine E-Mail als Spam markiert hat, werden bei den nächsten Kampagnen ausgelassen.

Siehe [Kampagnenergebnisse](/de/email-campaigns/campaign-results.md) und [Was tun bei Bounces](/de/email-campaigns/campaign-results.md#was-tun-bei-bounces).

### Einheiten pro Monat

![Der Reiter E-Mail-Kampagnen: die Einheiten des Monats, die Listenauswahl und die Kampagnen der Liste](../../assets/screenshots/email-campaigns-tab.png)

E-Mail-Kampagnen werden in **Einheiten** gezählt. Eine Einheit ist ein Kunde, der in einem Kalendermonat 1 bis 10 Kampagnen-E-Mails erhalten hat; 11 bis 20 E-Mails an denselben Kunden sind 2 Einheiten und so weiter. Test-E-Mails werden nicht gezählt, ebenso wenig Rechnungen, Abrechnungen und die anderen E-Mails des Systems.

- **Einheiten in diesem Monat**, oben auf dem Reiter **E-Mail-Kampagnen**, zeigt die verbrauchten Einheiten, die in Ihrem Tarif enthaltenen Einheiten, die zusätzlichen Einheiten, wie viele bis zum Versandstopp übrig sind, die angeschriebenen Kunden und die gesendeten E-Mails. Ein kurzer Text unter den Zahlen erklärt die Einheit.
- Jedes Konto enthält **300 Einheiten pro Monat**. Ein kostenpflichtiger Tarif enthält mehr und lässt Sie darüber hinausgehen: Einheiten über dem Tarif sind **zusätzliche Einheiten**, die mit der Rechnung des Folgemonats abgerechnet werden.
- Unter den Zahlen sehen Sie Ihren **Tarif** und seinen Preis, die für den Monat beim aktuellen Tempo **hochgerechneten** Einheiten, die bisherigen Kosten der zusätzlichen Einheiten mit der **geschätzten Rechnung** und den **nächsten Tarif**. Wenn der nächste Tarif weniger kosten würde als Ihr Tarif mit seinen zusätzlichen Einheiten, weist die Seite darauf hin.
- Sie erhalten eine E-Mail, wenn Ihr Tarif aufgebraucht ist, wenn der Versand am Limit stoppt und wenn der nächste Tarif weniger kosten würde.
- Ein Entwurf zeigt, wie viele Einheiten er hinzufügt, bevor Sie ihn senden, und weist Sie darauf hin, wenn Sie mit dem Versand Ihren Tarif überschreiten.
- Eine Kampagne, die mehr Einheiten hinzufügt, als übrig sind, kann jetzt nicht gesendet werden: Planen Sie sie für den nächsten Monat, senden Sie sie an eine kleinere Liste oder bitten Sie Circuit Auction um einen größeren Tarif.
- Eine Kampagne, die gerade gesendet wird, wenn das Limit erreicht ist, pausiert sich selbst und kann im nächsten Monat oder mit einem größeren Tarif fortgesetzt werden.

### E-Mail-Einstellungen und Abmeldung

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/email-campaigns-email-preferences/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/email-campaigns-email-preferences/final.mp4">Download the video</a>.</video>

Ein Kunde wählt jetzt Art für Art, welche E-Mails er erhält, statt über ein einziges Häkchen *Block emails*.

- **Arten von E-Mails.** Die Arten, die eine Kampagne haben kann (*Auction announcements*, *Catalogue online*, *Results*, *News and offers* und jede Art, die Sie hinzufügen), sowie zwei für die E-Mails, die das System von selbst sendet: **Operational notices** (die E-Mails der Standardvorlagen: Überbietungshinweise, Zahlungserinnerungen, Sendungsverfolgung und so weiter) und **Bid confirmations**.
- **Auf der Kundenseite** listet der Block **E-Mails, die dieser Kunde erhält** die Arten mit je einem Häkchen auf, dazu **Alle E-Mails blockieren**. Eine Änderung wird sofort gespeichert, und **Änderungen** zeigt, wer was wann geändert hat.
- **Abmeldelink.** Jede Kampagnen-E-Mail endet mit einem Link, der die E-Mail-Einstellungen des Kunden auf Ihrer Website öffnet, ohne Anmeldung. Der Kunde entfernt die Häkchen bei dem, was er nicht möchte, und klickt auf **Speichern**. E-Mail-Programme, die eine eigene Schaltfläche *Unsubscribe* anzeigen, beenden die Art dieser E-Mail mit einem Klick.
- Ein Kunde, der eine Art abbestellt hat, wird von den Kampagnen dieser Art übersprungen, mit dem Grund *Von dieser Art E-Mail abgemeldet*, und bei der Kampagne, aus der er geklickt hat, als abgemeldet gezählt.
- Rechnungen, Abrechnungen und die E-Mails, die Zugang zum Konto geben (Registrierung, Passwort, Anmeldung), werden immer gesendet, es sei denn, der Kunde hat alle E-Mails blockiert.
- **Abmeldeseite dieses Kunden öffnen**, auf der Kundenseite, zeigt die Seite, die der Kunde sieht. Verwenden Sie dies bei einem Demo-Kunden, um Ihre Website zu prüfen.

Siehe [E-Mail-Einstellungen und Abmeldung](/de/email-campaigns/email-preferences.md).

### Massen-E-Mail der Kundenliste als Kampagne

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/email-campaigns-bulk-email-campaign/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/email-campaigns-bulk-email-campaign/final.mp4">Download the video</a>.</video>

Eine E-Mail, die über die Stapelaktionen der Liste **Kunden** an **zehn oder mehr Kunden** gesendet wird, geht jetzt als E-Mail-Kampagne hinaus: Sie zählt in Ihren Einheiten, trägt den Abmeldelink, überspringt die Kunden, die diese Art der E-Mail nicht möchten, und zeigt ihre Ergebnisse.

- Das Formular fragt nach der **Art der E-Mail** und verlinkt auf die Kampagne, sobald sie gesendet ist.
- Eine Kampagne kann keine Anhänge tragen: Entfernen Sie sie und verlinken Sie die Dateien im Text.
- Weniger als zehn Kunden und die Ausdrucke funktionieren wie bisher.

Siehe [Aus der Kundenliste](/de/email-campaigns/create-and-send-a-campaign.md#aus-der-kundenliste).

### Automatische Kampagne für eine Auktion

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/email-campaigns-automatic-campaign/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/email-campaigns-automatic-campaign/final.mp4">Download the video</a>.</video>

Ein neuer Reiter **Automatische Kampagne** unter **Adress-/ Mailinglisten** bereitet eine Kampagne vor, in der jeder Kunde die Lose einer Auktion erhält, die zu ihm passen.

- Wählen Sie die Auktion, die Kunden (alle genehmigten Kunden oder eine Ihrer Listen), eine Kampagnenvorlage, die Art der E-Mail und die Anzahl der Lose pro E-Mail.
- Ein Los passt zu einem Kunden, wenn es in einer Kategorie liegt, in der er gekauft oder geboten hat, und sein Preis nahe an dem liegt, was er dort üblicherweise zahlt. Ein Kauf zählt doppelt so viel wie ein Gebot ohne Zuschlag, und jüngere Aktivität zählt mehr als ältere.
- Kunden, die nie gekauft oder geboten haben, können ausgelassen werden oder die Höhepunkte der Auktion erhalten: die Lose mit dem Tag **Featured item**. Das Formular weist Sie darauf hin, wenn die Auktion kein solches Los hat; diese Kunden werden dann ausgelassen.
- Der Reiter erstellt nur einen **Entwurf**. Auf dessen Seite sehen Sie jeden Kunden mit den für ihn ausgewählten Losen, **E-Mail anzeigen** zeigt die E-Mail dieses Kunden, und Sie senden oder planen sie mit den üblichen Schaltflächen.
- In der Vorlage markiert das Token `@recommended-items`, wo die Lose stehen.

Siehe [Automatische Kampagne für eine Auktion](/de/email-campaigns/automatic-campaign.md).

### Gut zu wissen

- Kampagnen werden über einen eigenen E-Mail-Dienst gesendet. Rechnungen, Abrechnungen und die anderen E-Mails des Systems werden wie bisher gesendet.
- **Demo- und Testseiten senden nie E-Mails an Ihre Kunden.** Auf einer solchen Seite erreicht eine Kampagne nur die Adressen Ihres eigenen Teams.
- E-Mail-Kampagnen werden pro Website von Circuit Auction eingeschaltet; Circuit Auction richtet auch die Absenderadresse Ihrer Domain ein.

## Zustellstatus der Backoffice-E-Mails

Die E-Mails, die das Backoffice selbst versendet (Rechnungen, Einlieferungsabrechnungen, Gebotsbestätigungen, Benachrichtigungen und Berichte), können jetzt über denselben E-Mail-Dienst wie die E-Mail-Kampagnen laufen und melden, was mit ihnen geschehen ist. Circuit Auction schaltet dies für Ihre Seite frei.

- **Zustellstatus** in den Nachrichten-Listen (die Seite **Nachrichten**, der Tab **Nachrichten** eines Kunden und die Einlieferungsseite): *Gesendet*, *Zugestellt*, *Verzögert*, *Weicher Bounce*, *Geöffnet*, *Unzustellbar* oder *Beschwerde*. Klicken Sie auf den Status, um zu sehen, was mit der E-Mail geschehen ist und wann.
- Eine neue Seite, **E-Mail-Zustellung**, neben **Nachrichten**: Sie listet die E-Mails, die unzustellbar waren oder eine Beschwerde ausgelöst haben, mit den Schnellfiltern **Unzustellbar**, **Geöffnet**, **Zugestellt** und **Alle**.
- Wenn eine E-Mail endgültig unzustellbar ist, weil die Adresse nicht existiert, wird der Kunde auf **Alle E-Mails blockieren** gesetzt, erhält das Tag **Bounced email** und eine Notiz, die nennt, welche Adresse wann unzustellbar war. Korrigieren Sie die Adresse, entfernen Sie dann selbst das Häkchen bei **Alle E-Mails blockieren** und das Tag. Ein vorübergehendes Problem, etwa ein volles Postfach, sperrt den Kunden nicht.
- Es werden nur Öffnungen erfasst, nie Klicks, und die Kopie an Ihre Adresse von **BCC all sent emails** zählt nicht als Öffnung. Antworten gehen weiterhin an die Person, die die E-Mail gesendet hat.
- Diese E-Mails werden pro Monat wie Kampagnen gezählt (ein Kunde, der in einem Monat 1 bis 10 davon erhalten hat, ist eine Einheit), in einem eigenen Zähler mit einem monatlichen Tarif. Es gibt kein hartes Limit: Eine E-Mail wird nie wegen ihres Volumens zurückgehalten, und zusätzliche Einheiten werden abgerechnet.

Siehe [Zustellung der Backoffice-E-Mails](/de/email-campaigns/email-delivery.md).
