<!-- i18n source=email-campaigns/automatic-campaign.md sha=0198fb00a648 -->
# Automatische Kampagne für eine Auktion

Eine automatische Kampagne sendet jedem Kunden die Lose einer Auktion, die zu ihm passen. Sie wählen die Auktion und die Kunden; das System wählt die Lose. Es bereitet nur einen **Entwurf** vor: Sie prüfen ihn und senden ihn selbst.

<video class="release-video" controls preload="metadata" playsinline src="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-automatic-campaign/final.mp4">Your browser does not support the video tag. <a href="https://circuit-kubernetes.s3.eu-central-1.amazonaws.com/openmontage/tutorials/email-campaigns-automatic-campaign/final.mp4">Download the video</a>.</video>

## Bevor Sie beginnen

Schreiben Sie dafür eine Kampagnenvorlage. Siehe [E-Mail schreiben](/de/email-campaigns/create-and-send-a-campaign.md#e-mail-schreiben). Setzen Sie das Token `@recommended-items` an die Stelle, an der die Lose stehen sollen; ohne das Token erscheinen sie unter dem Text.

## Entwurf erstellen

1. Öffnen Sie **Adress-/ Mailinglisten** und klicken Sie auf den Reiter **Automatische Kampagne**.
2. Wählen Sie die **Auktion**.
3. Wählen Sie die **Kunden**: *Alle freigegebenen Kunden* oder eine Ihrer Listen.
4. Wählen Sie die **Vorlage** und die **Art der E-Mail**.
5. Legen Sie **Lose pro E-Mail** fest, von 1 bis 6. Der Standardwert ist 3.
6. Aktivieren Sie **Auch Kunden anschreiben, die nie gekauft oder geboten haben**, wenn diese von der Auktion erfahren sollen. Sie erhalten die Highlights der Auktion: die Lose, die Sie mit **Featured item** markiert haben. Ist das Kästchen nicht aktiviert, werden sie ausgelassen.
7. Klicken Sie auf **Kampagnenentwurf erstellen**. Es wird nichts gesendet.

![Der Tab Automatische Kampagne: die Auktion mit ihren Zahlen, wer sie erhält und wie die Lose gewählt werden](../../assets/screenshots/email-campaign-automatic.png)

Die Kampagne öffnet sich mit dem Status *Lose werden gewählt*. Nach einem Moment wird sie zum **Entwurf**, und eine Zeile oben nennt, wie viele Kunden eigene Lose erhalten haben.

## Was das Formular Ihnen mitteilt

Wenn Sie die Auktion wählen, zeigt das Formular, wie viele Lose sie hat, wie viele eine Kategorie haben und wie viele mit **Featured item** markiert sind.

- **Kein Los ist mit Featured item markiert:** Kunden, die nie gekauft oder geboten haben, kann nichts gezeigt werden; sie werden daher ausgelassen, auch wenn das Kästchen aktiviert ist. Markieren Sie zuerst einige Lose mit **Featured item**, wenn Sie diese Kunden anschreiben möchten.
- **Kunden ohne Historie** erhalten keine eigenen Lose. Sie alle erhalten dieselben hervorgehobenen Lose, und jeder von ihnen zählt als eine Einheit Ihres Tarifs. Der Entwurf nennt ihre Anzahl.
- **Kein Los hat eine Kategorie:** Für keinen Kunden kann ein Los gewählt werden.

## Wie die Lose gewählt werden

Ein Los passt zu einem Kunden, wenn:

- es in einer Kategorie liegt, in der der Kunde gekauft oder geboten hat, und
- sein Preis nahe an dem liegt, was der Kunde in dieser Kategorie üblicherweise zahlt oder bietet.

Ein Kauf zählt doppelt so viel wie ein Gebot, das nicht gewonnen hat, und jüngere Aktivität zählt mehr als ältere: Was vor einem Jahr geschah, zählt zur Hälfte. Ein Los in einer Kategorie, mit der der Kunde nie zu tun hatte, wird nicht vorgeschlagen.

## E-Mails prüfen

Der Block **Kunden und ihre E-Mail** listet jeden Kunden des Entwurfs mit den für ihn gewählten Losen auf.

1. Suchen Sie einen Kunden nach Namen, wenn die Liste lang ist.
2. Klicken Sie in einer Zeile auf **E-Mail anzeigen**. Die Vorschau darunter zeigt die E-Mail dieses Kunden in seiner Sprache.
3. **Vorschau anzeigen** zeigt wieder das Beispiel der gesamten Kampagne.

Ein Kunde mit dem Vermerk *Highlights der Auktion (keine Historie)* erhält die mit **Featured item** markierten Lose, das teuerste zuerst.

## Senden

Der Entwurf ist eine Kampagne wie jede andere: Vorschau, Test, **Jetzt senden** oder **Planen**. Siehe [Kampagne erstellen und senden](/de/email-campaigns/create-and-send-a-campaign.md#senden-oder-planen). Für die Empfänger gelten dieselben Regeln.
