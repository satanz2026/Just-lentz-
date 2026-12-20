# Just Lentz

Tanz-Übungsseite: Tanz aus der Liste wählen (oder eigenes Video), mit der Kamera mittanzen, Bewegungserkennung (MediaPipe Pose) vergleicht live und gibt Punkte. Die Aufnahme (Vorlage und Tänzer nebeneinander) kann geteilt werden.

- `index.html`: die ganze App
- `tanz-hinzufuegen.html`: für Tanzlehrer. Berechnet einmal pro Tanz die Bewegungen aus dem Originalvideo und speichert sie als kleine Datei.
- `taenze/`: ein JSON pro Tanz (Titel, YouTube-ID, Körperpunkte 10× pro Sekunde) und `liste.json` mit allen Tänzen
- `mp/`: MediaPipe tasks-vision 1.4.0 (Apache-2.0) und das Pose-Modell (pose_landmarker_lite, als Base64-Text)

## Tänze aus der Liste

Die Vorlage-Videos liegen als „nicht gelistete“ YouTube-Videos (Einbetten erlaubt) und werden über youtube-nocookie.com ohne Bedienelemente eingebettet. Weil der Browser das YouTube-Bild nicht auswerten darf, werden die Körperpunkte vorab mit `tanz-hinzufuegen.html` berechnet. Wertung und Strichfigur folgen der Zeit des YouTube-Players. In der Ergebnis-Aufnahme erscheint die Vorlage nur als Strichfigur, die Musik kommt über das Mikrofon.

Kategorien: `Kindertanz`, `Hip Hop`, `Linedance`, `Paartanz` (andere landen unter „Weitere Tänze“).

Neuer Tanz: Datei aus `tanz-hinzufuegen.html` in `taenze/` legen und in `taenze/liste.json` eintragen:

```json
[{"kategorie": "Paartanz", "titel": "Discofox Grundschritt", "youtube": "VIDEO_ID", "datei": "paartanz-discofox-grundschritt.json"}]
```

Eigene Videos und das Kamerabild werden nirgends hochgeladen.

## Bewertung

Tänzer und Vorlage werden in Zeitfächer von 0,1 s gemittelt (glättet das Zittern der Erkennung). Pro Sekunde sucht die App einen gemeinsamen Zeitversatz (0,3 s zu früh bis 0,8 s zu spät), bei dem die ganze Sekunde am besten passt. Gewertet werden Haltung der Körperteile (bis 15° Abweichung volle Punkte, ab 50° keine; was sich in der Vorlage gerade bewegt, zählt mehr), gleiche Bewegung in Richtung und Stärke, und Hüpfen, wo die Vorlage ruhig ist. Der Baustein `SC` in `index.html` ist ohne Bildschirm testbar.
