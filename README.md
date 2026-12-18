# Wurstfang 3D

Ein kleines, installierbares 3D-Hundespiel für Desktop und Handy.

- **Besitzer:** Leni (leicht, Wurstmagnet), Ben (mittel, Zeitlupen-Pfiff) oder Mara (schwer, Turbo-Sprint).
- **PC:** WASD oder Pfeiltasten bewegen, Leertaste springt, E aktiviert die Spezialfähigkeit.
- **Handy:** Steuerkreuz oder Wischen bewegen, dazu Sprung- und Fähigkeitsknopf.
- **Parkour:** Mit jedem Level kommen mehr Hindernisse und schnellere Würfe dazu. Umrunden oder über Hürden springen.
- **Hunger:** Jede Wurst hat einen sichtbaren Countdown. Verpasste Würste leeren den Hungerbalken; bei null endet die Runde.
- **Fangen:** Jede gefangene Wurst gibt Punkte, stillt den Hunger und macht den Hund knuffiger.
- **App:** Im Browsermenü installieren. Auf dem iPhone in Safari „Teilen“ → „Zum Home-Bildschirm“ verwenden.
- **Offline:** Nach dem ersten Laden werden Spiel und 3D-Bibliothek lokal zwischengespeichert.

Die Szene und ihre Figuren werden direkt im Browser mit Three.js gerendert. Externe Bild- oder Spieldienste sind nicht erforderlich.

## Lokal starten

`index.html` muss über einen lokalen Webserver geöffnet werden, damit ES-Module, Manifest und Service Worker funktionieren. Zum Beispiel: `python -m http.server 8000` im Projektordner und dann <http://localhost:8000> öffnen.
