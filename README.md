# Blame Game

> **Produktion ist down. Niemand weiß, wer schuld ist.**
> Das Postmortem-Meeting eskaliert, und die Teams tragen den Konflikt mit Gewalt im ganzen Firmengebäude aus.
> Das letzte überlebende Team darf den Postmortem-Bericht schreiben und die Schuld offiziell den anderen zuschieben.

Blame Game ist ein rundenbasiertes Artillerie-Spiel mit trockenem Entwickler-Humor: Git, Jira, Deployments, Meetings, Legacy-Code und KI-Hype.
Das ganze Spiel steckt in **einer einzigen HTML-Datei**. Es läuft offline, ohne Installation und ohne externe Abhängigkeiten.
Grafik, Sound und Musik werden komplett per Code erzeugt.

![Hauptmenü](docs/screenshots/01-hauptmenue.png)

## Spielen

- **Online:** https://damaurer.github.io/Blame-Game/ (GitHub Pages)
- **Offline:** `blame-game.html` herunterladen und per Doppelklick im Browser öffnen (aktuelles Chrome, Edge oder Firefox).
- **Handy & Tablet:** läuft im mobilen Browser mit Touch-Steuerung, im Hoch- und im Querformat. Menüs und Anzeigen passen sich dem Bildschirm an. Tipp: Seite zum Startbildschirm hinzufügen, dann startet sie ohne Browserleiste.

## Spielmodi

| Befehl im Menü | Modus |
|---|---|
| `start --quick` | **Schnelles Match:** 3 gegen 3 gegen die KI, kleine Map, 30-Sekunden-Züge. Dauert etwa 5–8 Minuten und passt in einen Build. |
| `start --vs-ai` | **Gegen KI:** du gegen 1 bis 3 KI-Teams. |
| `start --hotseat` | **Hotseat:** 2 bis 4 Spieler an einem Rechner. |
| `start --training` | **Schießstand:** alle Waffen unbegrenzt, keine Zugzeit. Test-Dummies stehen immer wieder auf. Ideal zum Ausprobieren. |
| `start --race` | **LAN-Kabel-Rennen:** mit dem LAN-Kabel durch 7 Checkpoints in einer Höhle, auf Zeit. Ein Sturz setzt dich zum letzten Checkpoint zurück (+5 s). Die Bestzeit pro Seed wird gespeichert. |
| `start --bodycount` | **Body Count:** ein Dev mit 200 Nerven gegen immer größere Ticket-Wellen. Die KI wird pro Welle besser, jede geschaffte Welle gibt +25 Nerven. |
| `missions` | **Missionen:** 8 Aufgaben mit Sonderzielen, die nacheinander freigeschaltet werden. Belohnung: Story Points. |
| `shop` | **Shop:** Hüte, Grabsteine und Stimmen für deine Devs, bezahlt mit Story Points. |
| `teams --rename` | Teams umbenennen. Die Namen werden gespeichert. |
| `config` | Lautstärke, Musik, Screenshake, Partikel, Hilfe-Box, Teamgröße und der Schema-Editor |
| `stats` | Wer hat wie oft die Schuld erfolgreich abgewälzt? |

Im Match-Setup stellst du für jedes Team ein, ob ein Mensch oder die KI spielt. Dazu kommen Teamgröße (3–5), der Weltgenerator und das Spielschema.

### Schema-Editor

`schema --edit` legt die Spielregeln fest: Zugzeit, Rückzugszeit, Start-Nerven, Deadline-Runde und -Flut, Kistenrate, Minen, Server-Racks, Klimaanlage, Fallschaden, Munitionsmodus (Standard, ∞ für alle, nur aus Kisten) und die Startmunition jeder einzelnen Waffe. Es gibt die Presets **Einsteiger**, **Standard** und **Profi**. Jede Änderung landet automatisch im Preset **Eigenes**, das gespeichert bleibt.

![Schema-Editor](docs/screenshots/21-schema-editor.png)

![Match-Setup](docs/screenshots/02-match-setup.png)

## Regeln

- **Nerven** statt Lebenspunkte. Jeder Dev startet mit 100 (im Schema einstellbar).
- **Daily Standup:** Jeder Zug dauert 45 Sekunden (einstellbar). Nach dem Schuss bleiben 3 Sekunden Rückzug.
- Wer im eigenen Zug Schaden nimmt, beendet ihn sofort.
- **/dev/null** liegt unten im Level. Wer hineinfällt, ist sofort raus.
- **Klimaanlage:** Der Wind wechselt jeden Zug und wirkt auf Raketen, Bomben, Feuer und Rauch.
- **Deadline:** Nach X Runden fallen alle Nerven auf 1, und /dev/null steigt jede Runde schneller.
- **Jira-Tickets** fallen am Fallschirm vom Himmel: Waffenkiste, Kaffeepause (+25 Nerven) und Utility-Kiste.
- **Legacy-Code** (Minen) liegt im Terrain und hat einen kurzen Zünder. Manchmal ist er deprecated und tut gar nichts.
- **Server-Racks** explodieren bei Schaden und fangen Feuer.
- Das Terrain ist komplett zerstörbar und pixelgenau.

![Zielen und Aufladen](docs/screenshots/03-zielen-aufladen.png)
![Git Push im Flug](docs/screenshots/04-git-push-flug.png)
![Explosion mit Krater](docs/screenshots/05-explosion-krater.png)

## Steuerung

| Taste | Aktion |
|---|---|
| ← / → | laufen |
| Enter | Sprung |
| Backspace | Rückwärtssalto |
| ↑ / ↓ | zielen (Workaround: Träger drehen, LAN-Kabel: Länge, Kaffee-Boost: Schub) |
| Leertaste | feuern. Halten lädt die Kraft auf, loslassen feuert. |
| 1–5 | Zündzeit für Granaten |
| Tab oder Rechtsklick | Waffenmenü |
| Maus | Kamera ziehen, Mausrand scrollt, Klick wählt das Ziel |
| C | Kamera zurück zum aktiven Dev |
| P | Pause (Q = zurück ins Hauptmenü) |
| H | Hilfe-Box ein/aus |
| Shift+R | neue Map |
| **Esc** | **Boss-Taste:** zeigt sofort eine unauffällige IDE mit laufendem Build-Log. Erneut Esc kehrt zurück. |

![Boss-Taste](docs/screenshots/13-boss-taste.png)

### Touch (Handy & Tablet)

| Geste / Knopf | Aktion |
|---|---|
| Steuerkreuz links | ◀ ▶ laufen, ▲ ▼ zielen (Finger kann zwischen den Tasten gleiten) |
| FEUER | halten lädt auf (gelber Ring), loslassen feuert |
| SPRUNG / SALTO | Sprung / Rückwärtssalto |
| WAFFEN | Waffenmenü, dann Waffe antippen (ihre Beschreibung erscheint kurz danach) |
| Zünder-Knopf (z. B. „3s“) | Zündzeit 1–5 s durchschalten |
| Ziel-Waffen | Ziel antippen setzt die Markierung, BESTÄTIGEN feuert |
| Zwei Finger auf/zu | rein- und rauszoomen, bis zur ganzen Karte |
| Wischen mit einem Finger | Kamera verschieben |
| ◎ | zurück zum aktiven Dev, mit normalem Zoom |
| II / IDE | Pause / Boss-Taste |
| Menüs | Zeile antippen, Wischen scrollt; ‹ und › ändern den Wert. Seed und Teamnamen über die Bildschirmtastatur. |

Zu Beginn jedes Zugs zoomt die Kamera auf den Dev, der dran ist. Solange etwas fliegt, geht sie weiter raus. Ein selbst gewählter Zoom gilt bis zum nächsten Zug.

Beim ersten Tippen schaltet das Spiel in den Vollbildmodus, sofern der Browser das erlaubt (auf dem iPhone nicht möglich); im Hauptmenü gibt es dafür auch einen Knopf. Der Ton startet beim ersten Tippen.

![Touch-Steuerung](docs/screenshots/14-touch-steuerung.png)

<img src="docs/screenshots/25-handy-menue.png" width="260" alt="Hauptmenü im Hochformat"> <img src="docs/screenshots/26-handy-hochformat.png" width="260" alt="Spiel im Hochformat">

## Waffen & Werkzeuge (IT-Edition)

![Waffenmenü](docs/screenshots/06-waffenmenue.png)

| Name | Typ | Verhalten |
|---|---|---|
| Git Push | Rakete | Rakete, vom Wind beeinflusst, Aufladung per Leertaste |
| Merge-Granate | Granate | Zünder 1–5 s, springt ab |
| Fork Bomb | Streubombe | Zerplatzt in 5 Mini-Prozesse |
| rm -rf / | Mega-Granate | Riesige Explosion, ein Chor singt „sudo“ |
| Flamewar | Brandsatz | Brandflasche: Feuer brennt mehrere Sekunden und verteilt sich |
| Hotfix | Doppelschuss | 2 Schüsse pro Zug, trifft sofort |
| Force Push | Schläger | Starker Rückstoß, kein Explosionsschaden |
| Refactoring | Selbstopfer | Der eigene Dev opfert sich in Zielrichtung |
| Rubber Duck | Laufbombe | Läuft selbstständig los, explodiert per Klick oder Leertaste |
| Breaking Change | Sprengladung | Wird abgelegt, große Explosion nach 5 s |
| Management-Entscheidung | Bombenteppich | Ziel per Mausklick, 5 Bomben von oben |
| Legacy-Monolith | Fallgewicht | Ziel per Mausklick, fällt mehrfach durchs Terrain |
| Reorg | Erdbeben | Alle rutschen, das Terrain wackelt |
| Legacy-Code | Mine | Wird platziert und nach 2 s scharf geschaltet |
| Deep Dive | Bohrer | Gräbt senkrecht nach unten |
| Grep | Schneidbrenner | Gräbt waagerecht einen Tunnel |
| Workaround | Bauträger | Brücke per Klick platzieren, mit ↑/↓ drehen |
| LAN-Kabel | Greifseil | Schwingen und abseilen, verbraucht den Zug nicht |
| Kaffee-Boost | Raketenrucksack | Begrenzter Treibstoff, verbraucht den Zug nicht |
| Homeoffice | Teleport | Zielpunkt per Klick |
| Bin im Meeting | Zug aussetzen | – |
| Kündigung | Aufgeben | Weiße Fahne: „Neue Herausforderung gesucht“ |
| Auto-Deploy | Lenkrakete | Ziel anklicken, die Rakete steigt auf und steuert selbst ins Ziel |
| Senior Rubber Duck | Lenkflieger | Fliegt mit Umhang los, ←/→ lenken, Leertaste: explodiert |
| Merge-Konflikt | Giftgas | Giftwolke: Vergiftete verlieren am Rundenende 5 Nerven, bis eine Kaffeepause hilft |
| Allen antworten | Giftregen | 4 Mails regnen auf das Ziel und vergiften alle in der Nähe |
| Cronjob | Geschützturm | Bot, der zwischen den Zügen 3-mal auf den nächsten sichtbaren Gegner schießt |
| Spam-Mail | Dauerfeuer | Feuerstoß aus 12 Mails, streut etwas |
| Rage-Quit-Uppercut | Aufwärtshaken | Springt hoch und wirft alle direkt davor in die Luft |
| Burnout-Ball | Feuerball | Fliegt kurz und gerade, trifft hart und schleudert weit |
| Anstupsen | Schubs | Kleiner Schubs ohne Schaden, ideal an Kanten |
| Golden Parachute | Fallschirm | Im Fall aufspannen: langsam sinken, Wind treibt ab, kein Fallschaden |
| Notfall-Rollback | Zufallssprung | Springt an einen zufälligen sicheren Ort und beendet den Zug |
| Headhunter | Magnet | Steht 3 Runden herum und zieht Geschosse in seiner Nähe an |
| Kamera aus | Unsichtbarkeit | Das ganze Team ist unsichtbar (auch für die KI), bis es wieder etwas abfeuert |
| Credits klauen | Stehlen | Klaut einem Gegnerteam eine zufällige Waffe |
| Performance Review | Verzögerter Schaden | Gegner anklicken: Nach der nächsten Runde verliert er die Hälfte seiner Nerven |
| Standup-Applaus | Teamheilung | Alle eigenen Devs bekommen +15 Nerven |

![Feuer und rm -rf](docs/screenshots/11-feuer-und-rm-rf.png)

## Teams

| Team | Erkennungszeichen | Typische Namen |
|---|---|---|
| **Backend** | Hoodie, Augenringe | Kevin (Senior), Der Monolith-Flüsterer, Null-Pointer-Nina |
| **Frontend** | Kopfhörer, bunte Sneaker | CSS-Chris, Pixel-Paula, Flexbox-Finn |
| **DevOps** | Pager am Gürtel | YAML-Yannick, On-Call-Olga, Pipeline-Pete |
| **QA** | Lupe | Edge-Case-Emma, Regression-Rolf, Flaky-Fritz |
| **Management** | Krawatte | Synergie-Sven, KPI-Karin, Roadmap-Rüdiger |
| **KI-Agenten** | Roboter-Look, halluzinieren gelegentlich | Agent-7b, Prompt-Paul, Token-Tina |

Jedes Team hat eigene Sprüche und eine eigene Stimme für die Sprechblasen-Blips.
Treffer quittieren die Devs mit „Works on my machine!“, „Ist ein Feature!“ oder „Wer hat das reviewed?!“.

### KI-Gegner

Die KI rechnet für jede Waffe durch, was sie an dieser Stelle bewirken würde: Einschläge, Rückstoß bis nach /dev/null, Kettenreaktionen, Gift und Eigenschaden. Danach wählt sie die beste und wiederholt sich dabei ungern. Lohnt sich von ihrem Platz aus nichts, läuft sie zu einer besseren Stelle. Vor der eigenen Sprengladung rennt sie weg.

- **Praktikant:** ungenau, ignoriert den Wind und kennt nur die einfacheren Waffen.
- **Senior:** trifft gut, nutzt fast das ganze Arsenal und leistet sich ab und zu einen Patzer.
- **Staff Engineer:** gefährlich. Sucht fein und nutzt zusätzlich Kaffee-Boost, Credits klauen, Kamera aus und Headhunter.

LAN-Kabel, Golden Parachute und Workaround nutzt die KI noch nicht.

## Maps

Die Maps werden prozedural aus einem Seed erzeugt. Der Seed wird angezeigt und lässt sich eingeben. Es gibt fünf Themen mit eigener Palette, Terrain-Textur, Parallax-Hintergrund und Deko:

| | |
|---|---|
| **Großraumbüro:** Schreibtische, Drehstühle, Topfpflanzen, Nacht-Skyline ![Großraumbüro](docs/screenshots/03-zielen-aufladen.png) | **Serverraum:** Racks, Kabelsalat, blinkende LEDs ![Serverraum](docs/screenshots/07-map-serverroom.png) |
| **Kantine:** Kaffeemaschinen, Tabletts, Mikrowellen-Schlange ![Kantine](docs/screenshots/08-map-canteen.png) | **Legacy-Codebase:** Terrain aus verschachteltem Spaghetti-Code ![Legacy-Codebase](docs/screenshots/09-map-legacy.png) |
| **Rechenzentrum im Wald:** mit Grüßen von der Deprecated Farm ![Rechenzentrum im Wald](docs/screenshots/10-map-forest.png) | |

### Kartenformen

Unabhängig vom Thema hat jede Karte eine von sieben Formen:

| Form | Beschreibung |
|---|---|
| **Burndown-Hügel** | Klassisches Hügelland mit Höhlen und schwebenden Schreibtisch-Inseln |
| **Microservices** | Lauter kleine Inseln über /dev/null. Jede deployt für sich, keine redet mit der anderen. |
| **Tech-Debt-Höhle** | Eine Decke über allem, Tropfsteine und Säulen. Oberlichter lassen Luftschläge und Kisten durch. |
| **Abteilungs-Silos** | Steile Türme mit flachen Dächern, dazwischen Abgründe und wackelige Brücken |
| **Kommunikationsgraben** | Zwei Hochplateaus, dazwischen eine tiefe Schlucht, manchmal mit Felsbogen |
| **Hierarchie-Pyramide** | Ein Berg aus Treppenstufen. Ganz oben sitzt die Geschäftsführung. |
| **Karriereleiter** | Ein hoher, schmaler Schacht mit Stufen links und rechts. In der Deadline steigt /dev/null hier schneller. |

| | |
|---|---|
| ![Microservices](docs/screenshots/16-form-islands.png) | ![Tech-Debt-Höhle](docs/screenshots/17-form-cave.png) |
| ![Abteilungs-Silos](docs/screenshots/18-form-towers.png) | ![Hierarchie-Pyramide](docs/screenshots/19-form-pyramid.png) |

### Weltgenerator

Im Match-Setup öffnet `welt --generate` den Weltgenerator mit Live-Vorschau. Einstellbar sind Thema, Form, Höhlen (wenig, normal, viele), Inseln, Gelände (flach, normal, wild), Größe (klein, normal, groß), Fort-Modus und der Seed. **würfeln** (oder Taste R) zieht einen neuen Seed, **alles würfeln** würfelt alle Einstellungen. Gleicher Seed und gleiche Einstellungen ergeben immer dieselbe Welt.

Gras, hängende Kabel, Code-Tropfen und Kaffeeflecken sind reine Optik. Möbel und Deko sind dagegen echtes, zerstörbares Terrain.

![Weltgenerator](docs/screenshots/15-weltgenerator.png)

### Fort-Modus

Im Fort-Modus startet jedes Team in seiner eigenen Abteilungs-Festung, mit Zinnen, Turm, Halle, Keller und Teamflagge. Dazwischen liegt flaches Niemandsland über /dev/null.

![Fort-Modus](docs/screenshots/20-fort-modus.png)

## Missionen & Shop

| Nr. | Mission | Ziel |
|---|---|---|
| 1 | Erster Arbeitstag | Gewinne gegen QA (KI Praktikant) |
| 2 | Code Freeze | Gewinne gegen Frontend (KI Senior), bevor Runde 7 beginnt |
| 3 | Nur Hotfixes | Nur Git Push, Hotfix und Anstupsen gegen zwei Praktikanten-Teams |
| 4 | Microservices-Hölle | Inselwelt mit voller Klimaanlage gegen die KI-Agenten |
| 5 | Backlog-Sturm | Body Count bis mindestens Welle 3 |
| 6 | Gegen die Uhr | LAN-Kabel-Rennen in unter 75 Sekunden |
| 7 | Die Festung | Fort-Modus gegen QA (KI Staff Engineer) |
| 8 | Der Monolith | Allein mit 200 Nerven gegen drei Management-Devs (Staff) in der Höhle |

Jede geschaffte Mission bringt einmalig **Story Points**, jeder Sieg gegen die KI +5. Im **Shop** gibt es dafür Hüte (Merch-Cap, Release-Party-Hut, Bauhelm, Propellermütze, 10x-Zauberhut, Tech-Lead-Krone), Grabsteine (Kaffeetasse, Server-Rack, 404-Schild, Blue Screen) und Stimmen (Bass im Daily, Helium-Hotfix, Text-to-Speech). Kosmetik erscheint nur bei menschlich gesteuerten Teams.

| | |
|---|---|
| ![Missionen](docs/screenshots/23-missionen.png) | ![Shop](docs/screenshots/24-shop.png) |

## Postmortem-Bericht

Am Ende schreibt das Siegerteam den Bericht. Er enthält die Root Cause (das Verliererteam), eine Timeline, den MVP, den Meister im Schaden, den peinlichsten Selbstabschuss und Action Items, die garantiert nie umgesetzt werden.

![Postmortem](docs/screenshots/12-postmortem.png)

## Easter Eggs

Blame Game spielt im selben Universum wie **Deprecated Farm** und **Bunker-Devs**. Augen offen halten nach Kaffeesäcken, einem gewissen Hofschild und einem Bunker-Eingang.
Im Hauptmenü lohnt es sich außerdem, ein paar Wörter zu tippen, zum Beispiel `sudo`.

## Technik

- Eine HTML-Datei mit HTML, CSS und Vanilla JavaScript (ES2022). Keine Frameworks, CDNs, Fonts, Bilder oder Sounddateien.
- Canvas 2D mit interner Auflösung 1280×720, skaliert aufs Fenster, im Pixel-Art-Look.
- Das zerstörbare Terrain ist eine Pixelmaske mit synchronem Offscreen-Canvas.
- Fester 60-Hz-Physik-Timestep, Rendering per `requestAnimationFrame`.
- Soundeffekte, Chor und Chiptune-Soundtrack laufen über die Web Audio API.
- Einstellungen, Teamnamen und Statistiken werden in `localStorage` gespeichert, immer in `try/catch`.
- Der Code ist in kommentierte Abschnitte gegliedert: CONFIG → UTILS → AUDIO → INPUT → TERRAIN → PHYSICS → ENTITIES → WEAPONS → AI → CAMERA → UI → MENUS → GAME STATE → MAIN LOOP.
- Waffen, Teams, Sprüche und Map-Themen liegen als Datenobjekte vor und lassen sich leicht erweitern.

URL-Optionen zum Testen: `blame-game.html#seed=123&teams=backend,qa&size=4&ai=qa:staff&play` (`play` überspringt das Menü, `&form=cave` erzwingt eine Kartenform: hills, islands, cave, towers, canyon, pyramid, vertical; `&fort` schaltet den Fort-Modus ein).

Version und Changelog stehen als Kommentar oben in der Datei.
