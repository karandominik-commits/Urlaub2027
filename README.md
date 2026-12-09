# Reiseplanung Thailand und Indonesien 2027

Statische Website, kein Build-Schritt nötig. Chart.js wird per CDN geladen. Alle Dateien liegen flach im Wurzelverzeichnis.

## Hochladen

1. Im Repository „Add file“ und dann „Upload files“ wählen.
2. Die geänderten Dateien hineinziehen, gleichnamige Dateien werden überschrieben. Keine ZIP-Datei hochladen, GitHub entpackt sie nicht.
3. „Commit directly to the main branch“ wählen und „Commit changes“ klicken.
4. Nach ein bis zwei Minuten ist die neue Fassung unter `https://karandominik-commits.github.io/Urlaub2027/` sichtbar.

Ist die Seite nicht erreichbar, unter Settings, Pages die Quelle auf Branch `main` und Ordner `/ (root)` stellen.

## Bilder ergänzen

Die Unterkunftsseite erwartet je ein Foto, ebenfalls im Wurzelverzeichnis:

- `luna-nai-yang.jpg`
- `bk-seaside-thai-mueang.jpg`
- `lodge-phang-nga.jpg`
- `baan-tubkaek-krabi.jpg`
- `laleuca-koh-yao-yai.jpg`
- `sands-khao-lak.jpg`
- `longtail-koh-phangan.jpg`
- `sandy-bay-koh-phangan.jpg`
- `strand-samui.jpg`
- `sempiak-lombok.jpg`
- `mowies-gili-air.jpg`
- `sanghyang-lembongan.jpg`
- `pondok-baruna-lembongan.jpg`

Fehlt eine Datei, zeigt die Seite automatisch `placeholder.svg`. Am besten eigene Fotos oder solche aus den Buchungsbestätigungen verwenden, Querformat, etwa 1200 mal 800 Pixel. Bilder von Hotelseiten direkt zu verlinken ist keine gute Idee, die Links brechen und die Rechte liegen beim Hotel.

## Datenschutz

Das Repository ist öffentlich, und GitHub Pages ist im kostenlosen Tarif ebenfalls immer öffentlich. Jeder mit dem Link kann die Seite sehen. Sie enthält deshalb bewusst keine Buchungsnummern, PINs, Geburtsdaten, Adressen, Telefonnummern oder Zahlungsdaten.

Die HTML-Dateien tragen ein `noindex`-Tag. Das hält seriöse Suchmaschinen fern, ist aber keine Zugangssperre.

Soll die Seite wirklich nicht öffentlich sein, gibt es zwei Wege: ein privates Repository mit GitHub Pages, was ein kostenpflichtiges Konto voraussetzt, oder ein Hoster wie Netlify oder Cloudflare Pages, wo sich ein Passwortschutz einrichten lässt.

## Aktualisieren

Alle Zahlen stehen direkt im HTML. Beim Ändern beachten:

- Die Gesamtsumme steht auf `index.html` und `kosten.html`.
- Das Tortendiagramm in `kosten.html` hat die Werte an zwei Stellen, in der Legende und im `data`-Array des Skripts. Den Prozentwert im Tooltip rechnet das Skript selbst aus.
- Die Zahl der gebuchten und offenen Nächte steht auf `index.html`, `unterkuenfte.html` und `kosten.html`.
