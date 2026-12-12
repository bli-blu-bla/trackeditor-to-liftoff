# Liftoff Track Converter

Wandelt Strecken aus dem [**FPV-Trackbuilder**](https://fpvtrackeditor.com/) (JSON-Export) in eigene Strecken für
[**Liftoff: Micro Drones**](https://www.liftoff-game.com/our-products/liftoff-micro-drones) um und zeigt Liftoff-Strecken (`.track` / `.race`) im Browser in 3D an.

Alles läuft lokal im Browser. Es wird nichts hochgeladen, es gibt keinen Server und keinen Build-Schritt.
Die ganze App ist eine einzige Datei: `index.html`.

## Benutzung

1. Im [Trackbuilder](https://fpvtrackeditor.com/) die Strecke als `.json` exportieren.
2. Die Seite öffnen und die Datei hineinziehen oder über **Datei öffnen** laden.
3. Name, Runden und Elemente einstellen und die **ZIP** herunterladen.
4. ZIP entpacken. Die Ordner `Tracks` und `Races` in den Liftoff-Spielordner kopieren
   und mit den vorhandenen Ordnern zusammenführen:
   - macOS: `~/Library/Application Support/Steam/steamapps/common/Liftoff Micro Drones/Liftoff Micro Drones.app/Contents/`
     (im Finder: Rechtsklick auf `Liftoff Micro Drones.app` → „Paketinhalt zeigen“)
   - andere Systeme: der Liftoff-Ordner unter `steamapps/common/`, in dem `Tracks` und `Races` liegen

   Nichts in den Workshop-Ordner (`steamapps/workshop/`) legen – den verwaltet Steam.
5. Liftoff neu starten.

Liftoff-Strecken lassen sich ebenfalls öffnen, z. B. aus dem Steam Workshop
(`steamapps/workshop/content/1432320/`, nur zum Ansehen – dort nichts ändern). Lädt man die passende `.race` dazu, zeigt die Ansicht
die Rennreihenfolge mit Nummern und Pfeilen.

## Was der Converter erzeugt

- Gate-Rahmen aus skalierbaren Blöcken (`CubeResize01`) mit Lichtschläuchen an den Öffnungen
- einen Checkpoint pro Öffnung; Fahnen bekommen ein großes Vorbeiflug-Feld neben der Stange
- ein Rennen (`.race`) aus der Durchflug-Reihenfolge, mit Start und Ziel am ersten Gate
- Startpunkt, Pilotposition, Flugpfad und Feldgrenze als Hütchen
- die Säulen bekannter Hallen, derzeit „Last OG3“
- eine Collection pro Gate (dazu Start, Flugpfad, Säulen und Feldgrenze), damit sich Gates im
  Liftoff-Editor als Ganzes auswählen und verschieben lassen

## Bekannte Grenzen

- Für lokale, nicht hochgeladene Strecken ist das genaue Dateiformat von Liftoff nicht dokumentiert.
  Die erzeugten Dateien orientieren sich an Workshop-Strecken.
- Die Checkpoints sind richtungslos: Liftoff prüft den Durchflug, nicht die Seite.
- Der Flugpfad ist eine vereinfachte Ideallinie und weicht keinen Hindernissen aus.

## Lokal starten

Wegen der ES-Module muss die Seite über einen Webserver laufen, zum Beispiel:

```bash
python3 -m http.server 8000
```

Danach `http://localhost:8000` öffnen. Auf GitHub Pages läuft sie ohne weitere Einstellungen.

Mit `?track=<url>&race=<url>` lassen sich Dateien direkt per Link laden.

## Hinweis

Dies ist ein inoffizielles Fan-Werkzeug und nicht mit LuGus Studios verbunden.
„Liftoff“ ist eine Marke der jeweiligen Inhaber. three.js wird von unpkg.com geladen.
