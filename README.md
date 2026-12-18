# Just Lentz

Tanz-Übungsseite: Tanz aus der Liste wählen (oder eigenes Video), mit der Kamera mittanzen, Bewegungserkennung (MediaPipe Pose) vergleicht live und gibt Punkte. Die Aufnahme (Vorlage und Tänzer nebeneinander) kann geteilt werden.

- `index.html`: die ganze App
- `tanz-hinzufuegen.html`: für Tanzlehrer. Berechnet einmal pro Tanz die Bewegungen aus dem Originalvideo und speichert sie als kleine Datei.
- `taenze/`: ein JSON pro Tanz (Titel, YouTube-ID, Körperpunkte 10× pro Sekunde) und `liste.json` mit allen Tänzen
- `mp/`: MediaPipe tasks-vision 1.4.0 (Apache-2.0) und das Pose-Modell (pose_landmarker_lite, als Base64-Text)

## Tänze aus der Liste

Die Vorlage-Videos liegen als „nicht gelistete“ YouTube-Videos (Einbetten erlaubt) und werden über youtube-nocookie.com ohne Bedienelemente eingebettet. Weil der Browser das YouTube-Bild nicht auswerten darf, werden die Körperpunkte vorab mit `tanz-hinzufuegen.html` berechnet. Wertung und Strichfigur folgen der Zeit des YouTube-Players. In der Ergebnis-Aufnahme erscheint die Vorlage nur als Strichfigur, die Musik kommt über das Mikrofon.

Neuer Tanz: Datei aus `tanz-hinzufuegen.html` in `taenze/` legen und in `taenze/liste.json` eintragen:

```json
[{"titel": "Discofox Grundschritt", "youtube": "VIDEO_ID", "datei": "discofox-grundschritt.json"}]
```

Eigene Videos und das Kamerabild werden nirgends hochgeladen.
