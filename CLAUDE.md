# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projekt

Browser-Remake des Arcade-Klassikers Asteroids (1979). Läuft vollständig als statische Datei ohne Build-Schritt, Server oder Abhängigkeiten.

## Ausführen

```
open index.html
```

Oder einfach die Datei im Browser öffnen — kein lokaler Server nötig.

## Architektur

Die gesamte Logik steckt in `index.html` (eingebettetes `<script>`-Tag). Es gibt keine externen Dateien, kein Bundling, keine Abhängigkeiten.

### Spielzustände (`STATE`)

| Wert | Bedeutung |
|------|-----------|
| `START` | Startbildschirm |
| `PLAY`  | Laufendes Spiel |
| `DEAD`  | Kurze Todespause (Partikelanimation, `deathTimer` läuft ab) |
| `OVER`  | Game-Over-Bildschirm |

Der Zustand wird über `state` gesteuert; `update()` und `draw()` verzweigen daran.

### Hauptschleife

`loop()` → `requestAnimationFrame` → ruft `update()` dann `draw()` auf.

- **`update()`** – Physik, Eingabe, Kollisionserkennung, Zustandsübergänge
- **`draw()`** – Canvas-Rendering, HUD, Bildschirmtexte

### Kernentitäten

- **`ship`** – Objekt mit Position, Geschwindigkeit, Winkel, `invincible`-Countdown
- **`bullets[]`** – Array aktiver Geschosse; jedes hat `life`-Countdown
- **`asteroids[]`** – Array mit unregelmäßigen Polygon-Vertices (`verts[]`), werden beim Treffer gesplittet (groß → 2× mittel → 2× klein → weg)
- **`particles[]`** – Kurzlebige Explosionspartikel, werden gefiltert wenn `life <= 0`

### Kollision

Kreisbasiert (`dist()` + Radiusvergleich) — kein Pixel-perfect-Check. Kollisionsradius ist absichtlich etwas kleiner als der visuelle Radius (`* 0.78–0.82`) für faire Spielbarkeit.

### Audio

Web Audio API, lazy initialisiert beim ersten Tastendruck (Browser-Autoplay-Policy). Alle Sounds sind synthetisch via Oszillatoren (`beep()`).

### Persistenz

Highscore wird in `localStorage` unter dem Key `asteroids_hiscore` gespeichert.
