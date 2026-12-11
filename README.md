# Blame Game

Produktion ist down. Niemand weiß, wer schuld ist. Das Postmortem-Meeting eskaliert, und das letzte überlebende Team darf den Bericht schreiben.

Rundenbasiertes Artillerie-Spiel mit IT-Humor, komplett in **einer HTML-Datei**: offline, ohne Installation, ohne Abhängigkeiten.

## Spielen
- Online: https://damaurer.github.io/Blame-Game/ (GitHub Pages)
- Offline: `blame-game.html` herunterladen und per Doppelklick im Browser öffnen (Chrome, Edge, Firefox).

## Modi
- `start --quick`: 3 gegen 3 gegen die KI, kleine Map, passt in einen Build
- `start --vs-ai`: du gegen 1–3 KI-Teams (Praktikant, Senior, Staff Engineer)
- `start --hotseat`: 2–4 Spieler an einem Rechner

## Steuerung
| Taste | Aktion |
|---|---|
| ←/→ | laufen |
| Enter / Backspace | Sprung / Rückwärtssalto |
| ↑/↓ | zielen |
| Leertaste | feuern (halten = Kraft aufladen) |
| Tab / Rechtsklick | Waffenmenü |
| 1–5 | Zündzeit |
| Maus | Kamera ziehen, Ziel wählen |
| P | Pause (Q = Hauptmenü) |
| Esc | Boss-Taste |

URL-Optionen zum Testen: `blame-game.html#seed=123&teams=backend,qa&size=4&ai=qa:staff&play`

Version und Changelog stehen als Kommentar oben in der Datei.
