# Tanzspiegel

Tanz-Übungsseite: Vorlage-Video laden, mit der Kamera mittanzen, Bewegungserkennung (MediaPipe Pose) vergleicht live und gibt Punkte. Die Aufnahme (Vorlage und Tänzer nebeneinander) kann geteilt werden.

Alles läuft im Browser, Videos werden nirgends hochgeladen.

- `index.html`: die ganze App
- `mp/`: MediaPipe tasks-vision 1.4.0 (Apache-2.0) und das Pose-Modell (pose_landmarker_lite, als Base64-Text)
