# Wurstfang 3D — Hundepark-Parkour

Ein installierbares 3D-Laufspiel für PC und Handy. Die Kamera folgt dem Hund von hinten, während sein Mensch hinter ihm herläuft.

- **Hunderassen:** Golden Retriever, Corgi, Husky, Dalmatiner und Shiba Inu mit eigenen Farben und Körperformen.
- **Schwierigkeiten:** Entspannt, Normal und Pfoten-Profi verändern Lauftempo, Wurfgeschwindigkeit, Hunger und Hindernisdichte.
- **Hundeparks:** Wiesenpark, Waldpfoten, Strandrunde und Herbstgarten wechseln im Lauf durch unterschiedliche Farben und Dekorationen.
- **Endloser Parkour:** Der Hund läuft automatisch weiter. Mit jedem Level werden die Hindernisse dichter und das Tempo steigt.
- **Würste:** Fang jede Wurst vor ihrem Countdown. Verpasste Würste senken den Hunger, gefangene Würste stillen ihn und machen den Hund knuffiger.
- **Besitzer:** Leni (Wurstmagnet), Ben (Zeitlupen-Pfiff) oder Mara (Turbo-Sprint) bringen eigene Fähigkeiten mit.
- **PC:** WASD oder Pfeiltasten zum Laufen, Leertaste zum Springen, E für die Fähigkeit.
- **Handy:** Steuerkreuz halten oder über das Spielfeld ziehen; Sprung und Fähigkeit haben eigene Tasten.
- **App und Offline:** Im Browsermenü installieren. Nach dem ersten Laden werden Spiel und Three.js lokal zwischengespeichert.

Die Szene wird direkt im Browser mit Three.js gerendert. Externe Bild- oder Spieldienste sind nicht erforderlich.

## Lokal starten

`index.html` muss über einen lokalen Webserver geöffnet werden, damit ES-Module, Manifest und Service Worker funktionieren. Zum Beispiel `python -m http.server 8000` im Projektordner starten und dann <http://localhost:8000> öffnen.
