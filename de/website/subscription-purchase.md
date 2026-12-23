<!-- i18n source=website/subscription-purchase.md sha=a76e1ab99dfc -->
# Abonnement kaufen

**Selektor:** `#subscription-purchase` &nbsp;•&nbsp; *einmal pro Seite*

## Funktion

Zeigt die verfügbaren Abonnement-Pläne als Raster an (nach Preis sortiert), jeweils mit Name, Preis und Beschreibung. Der Bieter wählt einen Plan, bestätigt in einem Zusammenfassungsfenster und gelangt zur Abrechnung, um den Kauf abzuschließen. Nicht angemeldete Besucher werden zuerst zur Anmeldung aufgefordert.

## So fügen Sie es hinzu

```html
<div id="subscription-purchase" class="circuit-user-ui"></div>
```

## Optionen

Keine.

## Im Backoffice

<video class="release-video" controls preload="metadata" playsinline src="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Your browser does not support the video tag. <a href="https://video.circuitauction.com/tutorials/release-3.8-subscription-purchase/final.mp4">Download the video</a>.</video>

* Die Abonnementtypen sind die Lose der Abonnement-Auktion: Öffnen Sie diese Auktion und ihren Reiter **Abonnementtypen**. Jeder Typ hat einen Titel, einen Preis, eine Anzahl Monate (12, wenn das Feld leer ist) und eine Beschreibung.
* Ein Kauf erstellt eine Rechnung für den Kunden mit einer Zeile, dem Abonnement. Der Kunde bezahlt sie auf der Abrechnungsseite.
* Sobald die Rechnung vollständig bezahlt ist, wird sie geschlossen, die Kundenkarte erhält das Abonnement und sein Enddatum, und der Kunde bekommt eine Bestätigungs-E-Mail mit der bezahlten Rechnung. Bei einem laufenden Abonnement werden die Monate angehängt.
* Eine Rückerstattung nimmt das Abonnement nicht zurück.

![Zwei Abonnementtypen mit Preis und Anzahl Monate](../../assets/screenshots/subscription-types.png)

## Siehe auch

- [Magazin-Abonnement](/de/website/subscription-magazine.md) — die Inhalte, die ein Abonnement freischaltet
