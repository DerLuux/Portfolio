# Portfolio

Quarto-Website für https://lasse-wienroeder.tech. GitHub baut und veröffentlicht sie nach jeder Änderung selbst.

## Neues Projekt

1. `projekte/palomino.qmd` kopieren, umbenennen und den Inhalt ändern.
2. Vorschaubild in `bilder/` ablegen und im Kopf der Datei bei `image` eintragen.

Das Projekt erscheint automatisch in der Übersicht.

## Karte aus QGIS

1. Mit dem Plugin qgis2web als Leaflet- oder OpenLayers-Karte exportieren.
2. Den Export nach `karten/mein-projekt/` kopieren. Darin muss `index.html` liegen.
3. Den iframe-Block aus `projekte/palomino.qmd` übernehmen und den Pfad anpassen.

## Seiten mit R-Code

R läuft nicht auf GitHub. Vor dem Hochladen lokal `quarto render` ausführen und den Ordner `_freeze` mit hochladen.

## Lokale Vorschau

`quarto preview` (dafür muss Quarto installiert sein)
