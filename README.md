# Wurstfang 3D

Ein kleines, installierbares 3D-Hundespiel für Desktop und Handy.

- **PC:** Pfeiltasten oder A/D beziehungsweise WASD.
- **Handy:** große Pfeiltasten oder den Hund mit dem Finger über die Wiese steuern.
- **Fangen:** Jede gefangene Wurst gibt Punkte und macht den Hund knuffiger.
- **App:** Im Browsermenü installieren. Auf dem iPhone in Safari „Teilen“ → „Zum Home-Bildschirm“ verwenden.
- **Offline:** Nach dem ersten Laden werden Spiel und 3D-Bibliothek lokal zwischengespeichert.

Die Szene und ihre Figuren werden direkt im Browser mit Three.js gerendert. Externe Bild- oder Spieldienste sind nicht erforderlich.

## Lokal starten

`index.html` muss über einen lokalen Webserver geöffnet werden, damit ES-Module, Manifest und Service Worker funktionieren. Zum Beispiel: `python -m http.server 8000` im Projektordner und dann <http://localhost:8000> öffnen.
