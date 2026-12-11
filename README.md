# AlpinWetter – Wetter · Rennrad · Ski & Wachs

Private Web-App für iPhone und Android: Wetter, Rennrad-Ampel mit Bekleidungstipp und Skiwachs-Berater.
Wetterdaten: [Open-Meteo.com](https://open-meteo.com/) (kostenlos, kein API-Key).

---

## Anleitung: App über GitHub aufs Handy bringen

Dauer: ca. 10 Minuten, einmalig. Am bequemsten am Computer, geht aber auch komplett am Handy.
GitHub ist auf Englisch – die Knopf-Namen stehen deshalb unten in „Anführungszeichen“ genau so, wie sie dort heißen.

### Schritt 1 – ZIP entpacken
- **Computer:** Doppelklick auf `alpinwetter.zip` (Windows: Rechtsklick → „Alle extrahieren“).
- **iPhone:** in der Dateien-App auf die ZIP tippen. **Android:** in „Dateien“/„Eigene Dateien“ → Entpacken.

Im Ordner `alpinwetter` liegen diese 10 Dateien:
`index.html`, `manifest.webmanifest`, `sw.js`, `leaflet.js`, `leaflet.css`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `README.md`

### Schritt 2 – GitHub-Konto anlegen (falls noch keins vorhanden)
1. <https://github.com/signup> öffnen, E-Mail, Passwort und **Benutzernamen** wählen.
2. E-Mail bestätigen.

> 💡 Der Benutzername steht später in der App-Adresse (`https://BENUTZERNAME.github.io/alpinwetter/`).
> Wenn dir das lieber ist, nimm einen Fantasienamen statt deines echten Namens.

### Schritt 3 – Neues Repository (Projekt) anlegen
1. Oben rechts auf **„+“** → **„New repository“**.
2. **Repository name:** `alpinwetter` (genau so, klein geschrieben).
3. **„Public“** auswählen.
   *(Kostenlose GitHub-Seiten gehen nur mit „Public“. Sichtbar ist dann nur der App-Code – keine persönlichen Daten. Deine Favoriten bleiben auf deinem Handy.)*
4. Keine Haken bei „Add a README“ usw. setzen.
5. **„Create repository“** klicken.

### Schritt 4 – Dateien hochladen
1. Auf der neuen, leeren Projektseite auf den Link **„uploading an existing file“** klicken.
   *(Alternativ: „Add file“ → „Upload files“.)*
2. **Alle 10 Dateien** aus dem Ordner `alpinwetter` markieren (Strg+A bzw. Cmd+A) und in das Feld ziehen
   – oder auf **„choose your files“** klicken und alle 10 Dateien auswählen.
   ⚠️ Die Dateien selbst hochladen, **nicht** den Ordner `alpinwetter` – `index.html` muss ganz oben im Projekt liegen.
3. Warten, bis alle 10 Dateien in der Liste stehen, dann unten auf **„Commit changes“** klicken.

### Schritt 5 – Als Webseite einschalten (GitHub Pages)
1. Im Projekt oben auf **„Settings“** (Zahnrad).
2. Links in der Seitenleiste auf **„Pages“**.
3. Unter „Build and deployment“ → **Source:** „Deploy from a branch“.
4. **Branch:** „main“ und daneben „/ (root)“ wählen → **„Save“**.
5. 1–3 Minuten warten und die Seite neu laden. Oben erscheint:
   **„Your site is live at https://BENUTZERNAME.github.io/alpinwetter/“**
6. Adresse einmal im Browser öffnen und prüfen, dass das Wetter erscheint.
7. Adresse an dich selbst schicken (Mail/Notiz/Messenger), damit du sie am Handy hast.

### Schritt 6a – Installieren auf dem iPhone
1. Adresse in **Safari** öffnen und warten, bis das Wetter angezeigt wird.
2. Auf das **Teilen-Symbol** tippen (Quadrat mit Pfeil nach oben; bei neuen iOS-Versionen ggf. zuerst auf **„…“** neben der Adresszeile).
3. **„Zum Home-Bildschirm“** wählen. Falls der Schalter **„Als Web-App öffnen“** erscheint: eingeschaltet lassen.
4. **„Hinzufügen“** tippen – das Berg-Icon „AlpinWetter“ liegt jetzt auf dem Home-Bildschirm.
5. Ab jetzt immer **über das Icon** starten (öffnet im Vollbild ohne Safari-Leisten).

### Schritt 6b – Installieren auf Android
1. Adresse in **Chrome** öffnen und warten, bis das Wetter angezeigt wird.
2. Unten erscheint **„App installieren“** → antippen.
   Falls nicht: Menü **⋮** oben rechts → **„App installieren“** bzw. **„Zum Startbildschirm hinzufügen“** → **„Installieren“**.
3. AlpinWetter liegt jetzt im App-Menü und auf dem Startbildschirm und startet im Vollbild.

✅ **Fertig!** Nach dem ersten Start funktioniert die App auch ohne Netz und zeigt dann die zuletzt geladenen Daten.

---

## Neu in Version 11

- **Regen oder Schnee – jetzt richtig beschriftet:** Die Niederschlagsart richtet sich nach der Temperatur in der Höhe
  des Ortes (bis ca. 0 °C Schnee, ab ca. 3 °C Regen, dazwischen Schneeregen). Vorher konnte auf über 2000 m bei
  Minusgraden „Starker Regen“ stehen (falsche Umrechnung Schnee-cm ↔ Wasser-mm, und das Modell rechnet den
  Schnee-Anteil oft für tiefere Lagen).
- Texte und Symbole passen dazu: „Schneerisiko“ statt „Regenrisiko“, ❄️ mit Neuschnee in cm statt 💧 mm,
  „Niederschlag (als Wasser)“, 🌨️ Schneeregen; im Wetter-Kopf „Schnee“ bzw. „Regen“.

## Neu in Version 10

- **Passendere Wettersymbole:** Bisher wurde das Symbol aus der Bewölkung berechnet – dünne hohe Schleierwolken
  ergaben dann „bedeckt“, obwohl die Sonne schien. Jetzt richtet sich das Symbol nach der **Sonnenscheindauer**
  (geprüft an 40 Tiroler Stationen: 71 % statt 62 % richtig, deutlich weniger „bewölkt“ bei Sonne).
- **„Jetzt“-Symbol nach gemessener Sonne** der nächsten passenden Station (GeoSphere-Sonnenscheindauer bzw.
  Globalstrahlung der Lawinenwarndienste); Regen „jetzt“ aus dem Nowcast (Radar).
- **Tagessymbole** nach Sonnenstunden und Regenmenge statt nach der „schlimmsten Stunde“ des Tages – eine
  Niesel-Stunde in der Nacht macht keinen Regentag mehr. Regen erst ab 0,1 mm pro Stunde; Schauer mit Sonne = 🌦️.
- **Sonnenstunden** in der 10-Tage-Liste (☀︎ 6,2 h) und als Kachel „Sonne heute“.
- Tag/Nacht wird aus dem Sonnenstand berechnet (kein Mond-Symbol mehr mittags).

## Neu in Version 9

- **Genauere Vorhersage:** Standard ist jetzt das Modell von **GeoSphere Austria (C-LAEF, 1-km-Raster)** für die ersten
  2,5 Tage, danach **ECMWF** (9 km) – vorher kamen die gröberen DWD-ICON-Modelle (2–7 km). Fehlende Werte ergänzt
  automatisch DWD ICON (z. B. die Regenwahrscheinlichkeit aus Ensembles).
- **Abgleich mit Messwerten:** Die „Jetzt“-Werte kommen aus dem GeoSphere-Nowcast (Messnetz + Radar, 1 km,
  alle 15 Minuten); außerhalb Österreichs aus der nächsten passenden Messstation. Die Abweichung des Modells wird
  für die nächsten 24 Stunden eingerechnet. Getestet an 6 Tiroler Stationen: mittlerer Temperaturfehler
  2,5 °C → 1,5 °C (in den ersten Stunden unter 1 °C).
- **10-Tage-Vorhersage** in der Tagesliste (ab Tag 8 als Trend etwas blasser).
- **Einstellungen → Wetterdaten:** Wettermodell wählbar (GeoSphere + ECMWF, ECMWF, MeteoSwiss, DWD ICON) und
  Abgleich mit Messwerten ein/aus.

## Neu in Version 8

- **Neuer Bereich „Sonne“ (Sonne & Schatten)** mit Karte (Topo, Karte, Luftbild für Österreich):
  - Auf die Karte tippen setzt einen Punkt. Die App berechnet aus einem Geländemodell den **Bergschatten** und den
    Horizont rundum (bis ca. 25 km) und zeigt, **wann die Sonne den Punkt wirklich erreicht** – z. B. „erste Sonne 10:46“.
  - **Schattenkarte:** Mit dem Uhrzeit-Regler siehst du, wo zu welcher Zeit Bergschatten liegt
    (orange Linie = Richtung zur Sonne, gestrichelt = Schattenwurf).
  - **Sonnenstunden-Karte:** färbt die ganze Umgebung nach Stunden direkter Sonne am gewählten Tag.
  - **Horizont & Sonnenbahn**, **Sonneneinstrahlung** (bei klarem Himmel, am Hang und laut Wettervorhersage),
    Schattenlänge, Datum frei wählbar (z. B. 21. Dezember / 21. Juni).
  - **Punkte merken** und vergleichen (Sonnenstunden je Punkt).
  - Gebäude und Bäume sind im Geländemodell nicht enthalten.
- Die Karte lädt erst, wenn du den Bereich öffnest; zusätzliche Dateien: `leaflet.js`, `leaflet.css`.

## Neu in Version 7

- **Aussehen & Anordnung** (Zahnrad → ganz oben): Akzentfarbe (je Bereich oder eine feste Farbe), Kopfbereich
  (nach Wetter, Akzent, Dunkel, Bunt), Ecken (kantig bis extra rund), Kacheln (Rahmen, Schatten, Glas),
  Hintergrund (Standard, Hell, Warm, Kühl, Verlauf oder **eigenes Foto**), Muster (Punkte, Raster, Linien, Höhenlinien,
  Berge, Sterne, Wellen), Schriftgröße, Kacheln pro Reihe, Abstände, großer oder kompakter Kopfbereich.
  Unter „Anordnung & Inhalte“ lässt sich für jeden Bereich die **Reihenfolge der Kacheln ändern** und jede Kachel **ein- oder ausblenden**.
- **Weitere Wachsmarken:** Swix, Toko, Holmenkol oder markenunabhängig (nach Wachsfarbe) – einstellbar unter
  Einstellungen → Ski & Wachs. Empfehlung, Farbskala, Produkte und Farbtabelle passen sich der Marke an.
- **Polarlicht-Chance** im Himmel-Tab für heute Nacht, morgen und übermorgen – aus der Weltraumwetter-Vorhersage (NOAA),
  der Lage deines Orts, Dunkelheit, Wolken und Mondlicht. Mit Kp-Diagramm und Tipps.
- **Himmelsfarben:** Abend- und Morgenrot, Alpenglühen, Venusgürtel, Regenbogen, Halo & Nebensonnen und
  **Saharastaub** (milchig-gelber Himmel, gelber Schnee) – je mit Chance „kaum / möglich / gut / sehr gut“.
- **Ortsname** von „Mein Standort“ korrigiert: es wird jetzt die Gemeinde angezeigt (z. B. „Jenbach“ statt eines Ortsteils).

## Neu in Version 6

- **Himmel-Tab:** Goldene & Blaue Stunde, Chance auf Abend-/Morgenrot und Alpenglühen, Mondphase mit Auf-/Untergang und
  Supermond, Sternenhimmel heute Nacht und kommende Ereignisse (Sternschnuppen, Sonnenwenden, Finsternisse).
- **Einstellungen** (Zahnrad oben rechts): Bereiche ein-/ausblenden, Start-Bereich, Wind-Einheit (km/h, m/s, Knoten, Beaufort),
  gefühlte Temperaturen, persönliches Rad-Tempo, Kälte- und Windempfinden, bevorzugte Swix-Linie, Messstationen & Umkreis,
  Darstellung. So kann jede Person AlpinWetter an ihre Vorlieben anpassen – gespeichert nur auf dem eigenen Handy.
- **Gefühlte Temperaturen** in der Stundenleiste, der 7-Tage-Übersicht, bei Rad, Ski und Messstationen.
- **„Mein Standort“** zeigt jetzt den Ortsnamen (über OpenStreetMap) statt Koordinaten.

## Bedienung mit Gesten (wie auf Android)

| Geste | Was passiert |
|---|---|
| **Seitlich über den Inhalt wischen** | Wechsel zwischen Wetter, Rennrad und Ski & Wachs (oder unten auf den Tab tippen) |
| **Oben nach unten ziehen** | Daten aktualisieren |
| **Über den Ortsnamen oben wischen** | Nächster / voriger Favorit (die kleinen Punkte zeigen, wo du bist) |
| **Ortsnamen antippen** | Orte-Liste: suchen, Standort, Favoriten, Darstellung (Automatisch / Hell / Dunkel) |
| **Favorit zur Seite wischen** | Löschen – mit „Rückgängig“ in der Leiste unten |
| **Favorit lange drücken** | Name / Höhe bearbeiten |
| **Fenster nach unten wischen** | Schließen (oder daneben tippen bzw. Zurück-Geste) |
| **Im Stunden-/Tagesfenster seitlich wischen** | Nächste / vorige Stunde bzw. Tag |
| **Gipfelhöhe** | Im Ski-Tab mit dem Schieberegler einstellen |

Wischen in den Leisten (Stunden, Startzeit, Skitage) scrollt die Leiste selbst. Wischen ganz am Bildschirmrand
bleibt für die Zurück-Geste von Android reserviert.

## Neu: Tippen für Details, Wetterstationen, Swix-Wachs & Schnellzugriffe

- **Mehr Infos durch Antippen:** Fast alles ist antippbar – Temperatur, Stunden, Tage, Kacheln, die Rennrad-Ampel,
  die Bekleidung und die Wachsempfehlung. Es öffnet sich ein Fenster mit Details und Verlauf.
  Schließen: nach unten wischen, daneben tippen oder die Zurück-Geste.
- **Wetterstationen:** Im Wetter- und im Ski-Tab steht die Karte „Messstation · live“ mit echten Messwerten
  (Lawinenwarndienste Tirol/Südtirol/Trentino und GeoSphere Austria). Über „Wechseln“ kannst du jede Station
  im Umkreis von 30 km nehmen (Filter „Berg ab 1500 m“), eine Station als eigenen Ort speichern oder wieder
  „Automatisch“ wählen. Im Ski-Tab vergleicht der Wachsberater die Messung mit der Vorhersage.
- **Swix-Wachs:** Die Empfehlung nennt Swix-Produkte (PS = Alltag, HS = schneller, TS = Rennen, F4 = unterwegs)
  mit Bügeltemperatur und Anleitung. Die Werte stammen von den Swix-Packungsangaben (ca.).
- **Schnellzugriffe (Android):** AlpinWetter-Symbol lange drücken → **Wetter, Rennrad, Skiwachs, Stationen**.
  Einen Schnellzugriff gedrückt halten und auf einen freien Platz ziehen → eigenes Symbol, das AlpinWetter direkt
  mit diesen Details öffnet. Erscheinen evtl. erst nach bis zu einem Tag, wenn Chrome die installierte App aktualisiert hat.
  (Echte Widgets mit Live-Werten kann eine Web-App unter Android nicht anzeigen – dafür bräuchte es eine eigene Android-App.)

## Gut zu wissen
- **„Mein Standort“:** Beim ersten Tippen nach der Erlaubnis fragen lassen und „Erlauben“ wählen.
  iPhone, falls versehentlich abgelehnt: Einstellungen → Datenschutz & Sicherheit → Ortungsdienste → Safari-Websites.
- **Favoriten** werden nur auf dem jeweiligen Handy gespeichert (nicht bei GitHub).
- **Updates einspielen:** geänderte Dateien wieder per „Add file“ → „Upload files“ hochladen (gleiche Namen überschreiben),
  vorher in `sw.js` die Version erhöhen (z. B. `alpinwetter-v5` → `alpinwetter-v6`) und in `index.html` `APP_BUILD` gleich setzen.
  Auf dem Handy die App öffnen – sie lädt neue Versionen automatisch. Welche Version läuft, steht ganz unten in der App
  und in der Orte-Liste („AlpinWetter · Version …“).

## Wenn etwas nicht klappt
| Problem | Lösung |
|---|---|
| „404 – There isn't a GitHub Pages site here“ | 2–3 Minuten warten. Prüfen, ob `index.html` direkt im Projekt liegt (nicht in einem Unterordner) und ob in „Settings → Pages“ „main“ + „/ (root)“ gespeichert ist. |
| Seite lädt, aber ohne Design oder Icons | Prüfen, ob wirklich alle 8 Dateien hochgeladen wurden. |
| „Verbindung fehlgeschlagen“ in der App | Internetverbindung prüfen; Werbe-/Tracking-Blocker für die Seite deaktivieren. |
| iPhone zeigt Safari-Leisten | App über das Home-Bildschirm-Icon starten, nicht über Safari. Notfalls Icon löschen und Schritt 6a wiederholen. |
| Android bietet „Installieren“ nicht an | Seite einmal neu laden, kurz warten, dann über Menü ⋮ → „App installieren“. |
