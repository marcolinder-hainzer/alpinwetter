# AlpinWetter – Projektnotizen für Claude

Private Progressive Web App (Wetter · Rennrad · Ski & Wachs) für iPhone und Android.
Gehostet über **GitHub Pages** (Branch `main`, Ordner `/ (root)`), auf den Handys über „Zum Home-Bildschirm“ installiert.
Der Nutzer ist kein Entwickler: auf Deutsch, einfach und Schritt für Schritt erklären.
**Vor jedem Push/Hochladen nachfragen.**

## Dateien (alle im Root, keine Unterordner)
- `index.html` – die komplette App: HTML + inline JS + **vorkompiliertes Tailwind-CSS** in `<style id="tw">`
- `sw.js` – Service Worker: App-Seite „Netz zuerst“ (3,5 s Zeitlimit, sonst Cache), Icons/Manifest stale-while-revalidate,
  alle Downloads mit `cache: 'reload'`/`'no-cache'` am Browser-Cache vorbei (GitHub Pages: max-age=600 → sonst landete
  nach Updates die alte Version im Cache). API-Aufrufe gehen direkt ans Netz. Antwortet auf `postMessage('version')` mit `{ cache }`.
- `leaflet.js`, `leaflet.css` – Leaflet 1.9.4 (BSD-2, Lizenztext oben in `leaflet.js`) nur für den Tab „Sonne“,
  wird erst beim Öffnen des Tabs geladen (`loadLeaflet`), steht im SW-`SHELL`
- `manifest.webmanifest` – PWA-Manifest (relative Pfade, `start_url`/`scope` = `./`, `shortcuts` = Schnellzugriffe per Deep-Link)
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`
- `README.md` – Installationsanleitung für den Nutzer (Deutsch)

## Aufbau von index.html (ein IIFE im letzten `<script>`)
- **Daten:** Open-Meteo Forecast (`api.open-meteo.com/v1/forecast`, `past_days=2`, `forecast_days=FC_DAYS`=10, `timezone=auto`)
  und Geocoding (`geocoding-api.open-meteo.com/v1/search`), kein API-Key.
  **Modelle** (`MODEL_SETS`, `prefs.model`): Standard `models=geosphere_seamless,best_match` (GeoSphere C-LAEF 1 km 60 h → ECMWF IFS 9 km;
  Best Match = DWD ICON füllt Lücken). Mehrere Modelle → Open-Meteo hängt `_<modell>` an jede Variable → `mergeModels()` (erstes Modell
  hat Vorrang, je Wert). Fallback-Kette bei HTTP 400: gleiche Modelle ohne `HOURLY_EXTRA`, dann nur `best_match`. Best Match für Mitteleuropa
  = ICON-D2/EU + globale Modelle (laut Open-Meteo-Doku), GeoSphere AROME 2,5 km wurde am 4.11.2026 eingestellt (→ C-LAEF).
  **Messwert-Korrektur** (`prefs.obsCorr`, `recorrect(slot)`, `correctData`): `S.raw` = Modell, `S.data` = korrigiert. Quelle: GeoSphere-Nowcast
  `dataset.api.hub.geosphere.at/v1/timeseries/forecast/nowcast-v1-15min-1km` (INCA, 15 Min., +3 h, nur Österreich-Raum, `refreshNowcast`, `NC`),
  sonst Station aus `stationFor` (±150 m Höhe, ≤ 15 km, < 90 Min. alt). Abweichung jetzt → linear über 24 h ausgeblendet (`CORR_FADE_H`),
  Nowcast-Stunden direkt übernommen, Tages-Max/Min neu, „Jetzt“-Werte gemessen; |Abweichung| > 6 °C → nicht anwenden (Höhe passt nicht).
  Geprüft (Dez. 2026, 6 Tiroler TAWES-Stationen, 450 Vergleiche): C-LAEF roh 2,46 °C MAE → mit Korrektur 1,50 °C.
  Open-Meteo ist in Cloud-Sessions oft per Tageslimit gesperrt (HTTP 429) → in Tests mocken (`mock.js` kann Mehrmodell-Antworten).
  **Wettersymbole** (`applySky`, nach `correctData` in `recorrect`): hourly `weather_code` wird ersetzt (Original in `weather_code_model`) –
  tagsüber aus `sunshine_duration` (Anteil an möglicher Sonne, `skyCode`: ≥0,75 ☀️ / ≥0,45 🌤️ / ≥0,2 ⛅ / sonst ☁️), bei Sonne < 8° und nachts
  aus Wolkenschichten (hoch ×0,35, mittel ×0,8); Niederschlagscodes erst ab 0,1 mm/h, Regen + Sonne ≥ 35 % → 80 🌦️, Schauer ohne Sonne → 61/63/65.
  Tagescode aus `sunshine_duration`/`daylight_duration` (÷0,85) + `precipitation_sum`/`precipitation_hours` (nicht Open-Meteos „schlimmste Stunde“).
  Jetzt: Nowcast-Regen, sonst gemessene Sonne (`skyObs`: TAWES `SO` → `s.so`, LWD `GS_O` → `s.gs` mit Haurwitz-Klarhimmel; ±400 m, ≤ 20 km,
  Sonne ≥ 8°), `is_day` aus `sunPos`. Geprüft 8.12.2026 (40 Stationen, 312 Tagesstunden): aus Bewölkung 62 % richtig, aus Sonnenschein 71 %;
  gemessene Sonne hilft nur ~1 h voraus (deshalb nächste Stunde 50/50).
  **Niederschlagsart** (`precipPhase`, `phaseAt`, `phaseOf`, `PHASE`, `amountTxt`): Temperatur am Ort entscheidet (≤ 0,5 °C Schnee, ≥ 3 °C Regen,
  dazwischen Schnee-Anteil cm×1,43/mm → Schnee ≥ 0,6 / Schneeregen ≥ 0,25), Codes 71/73/75/85/86 bzw. 68/69 bzw. 61/63/65/80–82 (gefrierender
  Regen 66/67 nur wenn Modell kaum Schnee hat). Alle Texte über `PHASE` (Schneerisiko/Regenrisiko, ❄️ cm statt 💧 mm). Anlass: Rofanspitze 2259 m,
  −5 °C, 39 mm / 20,9 cm stand als „Starker Regen“ da.
- **Cache:** Antworten im `localStorage` (`aw_cache_v2`, max. 8 Einträge, TTL 10 Min., Schlüssel inkl. Modell); bei Fehlern werden die
  gespeicherten Daten mit Hinweis angezeigt.
- **Zustand / localStorage:** `aw_locations`, `aw_selected`, `aw_temp`, `aw_tab`, `aw_theme`, `aw_skimode`, `aw_snowtype`, `aw_ridedur`, `aw_st_v1`, `aw_gsmeta_v1`, `aw_prefs`,
  `aw_bgimg` (eigenes Hintergrundfoto, JPEG-Data-URL, max. 1280 px), `aw_kp_v1` (Kp-Vorhersage), `aw_aq_v1` (Staub),
  `aw_sunspot` (aktiver Punkt im Tab Sonne, null = Wetter-Ort), `aw_spots` (gemerkte Punkte), `aw_maplayer`, `aw_mapoverlay`.
- **Einstellungen** (`prefs`, `PREF_DEFAULTS`, Sheet `INFO.settings`, Zahnrad oben rechts): Tabs ein/aus (`prefs.tabs`, `TABS = visibleTabs()`,
  Wetter immer an), Start-Tab, Wind-Einheit (`fW()`/`windVal()`/`windU()` – intern immer km/h), gefühlte Temp. in Listen (`prefs.feels`),
  Rad: Tempo (`bikeSpeed` = Fahrtwind), Kälteempfinden (`coldFeel` ±3 °C auf Ampel/Bekleidung), Windtoleranz (`windTol` × Grenzen),
  Wachsmarke (`waxBrand`: swix | toko | holmenkol | neutral), Swix-Linie (`swixLine()`), Toko-Linie (`tokoLine()`),
  Messstationen an/aus + Umkreis (`stRadius`), „Mein Standort“ beim Öffnen aktualisieren (`geoAuto`), Wettermodell (`model`),
  Messwert-Abgleich (`obsCorr`). Änderungen → `applyPrefs(k)`. Neue Windanzeigen immer über `fW()` schreiben, nie fest „km/h“.
- **Höhen:** `mainElev(loc)` (Wetter/Rad) = Höhenangabe des Favoriten, sonst Talhöhe; Ski-Tab: `talElev` / `bergElev`
  (über den API-Parameter `elevation`).
- **Tab Himmel** (`renderSky`, `skyData`): Astronomie ohne Internet (`sunPos`, `moonPos`, `moonIllum`, `sunDay`, `moonDay`,
  Mondphasen nach Meeus `moonPhaseJDE` – geprüft gegen offizielle Termine, `moonDistance` für Supermond < 365 000 km,
  `seasons`), Abend-/Morgenrot-Schätzung `glow()` aus `cloud_cover_low/mid/high`, `nightSky()`, Ereignisse `skyEvents()`
  (Meteorströme `METEORS`, Finsternisse `ECLIPSES` – Liste für Mitteleuropa, bei Bedarf ergänzen). Zeiten via `hmTz()` in der
  Zeitzone des Ortes (Open-Meteo `timezone`). Info-Sheets: skylight, moon, stars, skyevents, aurora, skycolors.
  **Polarlicht** (`aurora(S)`, `auroraCard`, `kpChart`): NOAA SWPC `services.swpc.noaa.gov/products/noaa-planetary-k-index-forecast.json`
  (CORS `*`, Objekte `{time_tag, kp, observed, noaa_scale}`, Zeit = UTC ohne „Z“; altes Tabellenformat wird auch gelesen, `parseKp`),
  `loadKp` (TTL 30 Min., Wiederholung frühestens nach 2 Min.). Geomagnetische Breite `geomagLat` (Dipol), nötiger Kp `kpNeed`
  (Tirol ≈ 7), Chance `kpChance` × Wolken × Mond, nur in nautischer Dunkelheit (`sunD2`/`sunD3` in `skyData`).
  **Himmelsfarben** (`skyColors`, `colorsCard`): Abend-/Morgenrot (`glow`), Alpenglühen, Venusgürtel, Regenbogen (Schauer + Sonne 3–42°),
  Halo (hohe Wolken ohne tiefe/mittlere), Saharastaub über Open-Meteo Air Quality (`air-quality-api.open-meteo.com`, `dust`,
  `aerosol_optical_depth`, `loadAq`, TTL 60 Min.), saisonal leuchtende Nachtwolken & Zodiakallicht.
- **Tab Sonne & Schatten** (`renderSun`, Schlüssel `sonne`, Akzent orange): Leaflet-Karte bleibt als Element `mapEl` erhalten und wird
  nach jedem `render()` per `sunAfterRender()` in `#mapSlot` eingehängt (`data-nogesture` → keine App-Gesten auf der Karte,
  `aw-nozoom` → kein CSS-zoom, sonst stimmen Leaflet-Koordinaten nicht; `isolate` hält Leaflet-z-Indizes unter Kopf-/Tab-Leiste).
  Kartenebenen `MAP_LAYERS` (OpenTopoMap, OSM, basemap.at-Orthofoto nur AT). Gelände: AWS Terrain Tiles
  `s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png` (CORS *, Höhe = R·256+G+B/256−32768, `demTile` mit 1 Wiederholung),
  Mosaike 3×3 nah z12 / fern z10 (`demMosaic`), Horizont je 1° mit Erdkrümmung/Refraktion (`horizonAt`, auch Hangneigung, Sky-View-Factor),
  Tag `sunDayCalc` (2-Min.-Schritte, Sonne sichtbar, klarer Himmel nach Meinel), Wetter `spotForecast`/`weatherDay`
  (Open-Meteo direct/diffuse_radiation, „preceding hour mean“). Schattenkarte: Schattenhöhen-Ausbreitung `shadowField`/`shadowPair`
  (fern → Randwerte für nah), Canvas-Ebenen `CanvasOverlay` (ImageOverlay mit Canvas, kein PNG-Umweg), Sonnenstunden `computeHours`
  (15-Min.-Schritte, gestückelt). Uhrzeit-Regler `#sunTime` (input = nur Karte, change = alles), Datum `#sunDate`.
  Info-Sheet `sunspot`. Gebäude/Bäume sind nicht im Modell – so auch in der App gesagt.
- **Tabs:** `renderWeather()`, `renderBike()` (Ampel: `rateBike`, Bekleidung: `clothing`, Fahrt-Windchill: `rideChill`),
  `renderSki()` (Planer: `skiDayStats`/`skiScore`, Schneeart: `detectSnow`, Wachs: `waxAdvice`, Farben: `WAX`).
- **Orte:** Bottom-Sheet (`renderSheet`), Dialog zum Speichern/Bearbeiten (`openDlg`), Geolocation (`setGpsLoc`).
  „Mein Standort“ bekommt den Ortsnamen per OpenStreetMap/Nominatim (`placeName`, `fillPlaceName`, Quellenangabe im Footer).
  Nominatim mit `zoom=10` (Gemeinde) und Reihenfolge city/town/village – bei `zoom=14` kam für Jenbach der Ortsteil „Kasbach“
  (Nutzer-Reklamation). `NAME_V` erhöhen, wenn sich die Namenslogik ändert → gespeicherte Standortnamen werden neu geholt.
  Favoriten-Zeilen ohne Knöpfe: wischen = `deleteFav` (Snackbar mit „Rückgängig“), lange drücken = `openDlg` (`startLongPress`).
- **Design:** modern & weich (Nutzer fand die rein eckige Variante „zu eckig“ – nicht wieder eckig machen):
  abgerundete Karten mit Abstand zum Rand (`PANEL`/`GRID` = `rounded-[var(--r-card)]` = 1,75rem, Hero `rounded-[var(--r-hero)]` = 2rem,
  sanfter Verlauf `heroColor`), Haarlinien nur innerhalb der Karten, Neutralfarben `zinc`, Pillen-Umschalter (Box `p-1 gap-1 rounded-full bg-zinc-100`,
  aktiv `rounded-full bg-white shadow-sm`), runde Chips/Punkte/Knöpfe, Sheets `rounded-t-[1.75rem]`, Feder-Easing `cubic-bezier(.32,.72,0,1)`.
  Bausteine: `PANEL`, `GRID` + `cell()` bzw. `tiles([...cells], rows)` (Kacheln pro Reihe + Auffüllen), `CARD` (Kästen in Sheets), `LABEL`, `SUB`,
  `PRESS`, `sectionTitle()` mit Akzentpunkt (`ac-bg`). Kopfzeile: Ort + Favoriten-Punkte + Zahnrad, Tab-Leiste mit gleitender
  Material-3-Pille (`#tabInd` > `#tabPill`, `ac-soft`/`ac-ink`),
  Snackbar `toast(msg, { label, fn })`. Darstellung `aw_theme`: null = automatisch, 'light', 'dark' (`themePref`).
- **Aussehen & Anordnung** (`prefs.look`, `LOOK_DEFAULTS`, Sheet `INFO.look`, eigener Zurücksetzen-Knopf): Akzent über CSS-Variablen
  `--ac`/`--ac-ink`/`--ac-deep` (`ACCENTS`, `TAB_ACCENT`, `setAccent()` – „Je Bereich“ = Standardfarben sky/emerald/indigo/amber) und
  eigene Klassen `ac-bg`, `ac-soft`, `ac-ink`, `hero-ac` im normalen `<style>` (nicht Tailwind). `applyLook()` setzt `data-shape|card|bg|font|density|tiles`
  am `<html>` (auch früh im `<head>`-Script → kein Aufblitzen), Hintergrund-Ebene `#bgfx` (Verlauf/Foto) + `#bgpat` (Muster `.pat-*`),
  Statusleistenfarbe = `--bg`. Kacheln: `aw-card`/`aw-grid`/`aw-cell`/`aw-val` (Schatten/Glas per CSS). Schriftgröße = `zoom` auf
  `#view > *`, `#infoBody > *`, `#sheetBody > *`. Reihenfolge/Sichtbarkeit je Tab: `SECTIONS`, `sectionOrder`, `isHidden`, `arrange(tab, sec)` –
  jede render-Funktion baut ein `sec`-Objekt (neue Bereiche dort und in `SECTIONS` eintragen). Foto: `setBgPhoto` (`#bgFile`).
- **Gesten** (Abschnitt „Gesten“, Touch-Events auf `document`): Tab wischen (`switchTab`), Ziehen zum Aktualisieren (`#ptr`, `doRefresh`),
  Ort wischen (`cycleLoc`), Sheets nach unten wischen, Stunde/Tag im Info-Sheet wischen (`data-swipe`), Favoriten wischen/lange drücken.
  Elemente mit `data-scroll` (horizontale Leisten) und Eingabefelder sind ausgenommen, ebenso 22 px am Bildschirmrand (Android-Zurück).
  Gipfelhöhe per Schieberegler `#bergRange` (800–4000 m). touchmove/touchend hängen am berührten Element (nicht am document),
  und während einer Geste wird nicht neu gezeichnet (`renderPending`/`flushRender`) – sonst gehen Gesten bei Daten-Updates verloren.
  Keine sichtbaren Bedien-Hinweise („wischen“, „antippen“) in der Oberfläche – Nutzerwunsch; Gestenhilfe nur in den Einstellungen.
- **Wachs:** Marken in `WAX_BRANDS` (swix, toko, holmenkol, neutral; `waxBrand()`, `brandIdx(B, t)`): je Marke `classes` (kalt → warm),
  `bounds`, `wetMin`, Namen (`big`, `nm`, `short`, `title`, `side`), `products`, `extra`, `notes`, `source`. Swix (Standard): `WAX` = PS5 Türkis/
  PS6 Blau/PS7 Violett/PS8 Rot/PS10 Gelb, Grenzen −12/−7/−3/+2 °C (`waxIdx`), Linien PS/HS/TS + F4. Toko: Gelb/Rot/Blau (Base Performance /
  Performance / Express), Holmenkol: Alphamix Yellow / Betamix Red / Ultramix Blue (+ Liquid, Racing Bar). Nur fluorfreie Produkte nennen.
- **Messstationen:** `static.avalanche.report/weather_stations/stations.geojson` (LWD Tirol/Südtirol/Trentino, Wind km/h,
  `HS` Schneehöhe, `OFT` Schnee-Oberflächentemp.) + GeoSphere TAWES (`dataset.api.hub.geosphere.at/v1/station/current/tawes-v1-10min`,
  Wind m/s → ×3,6). Beide CORS `*`. `loadStations` (Umkreis 30 km, Cache `aw_st_v1`, Metadaten `aw_gsmeta_v1`),
  Auswahl je Ort `loc.stMain` / `loc.stSki` (null = automatisch, `pickStation`), Karte `stationCard`.
- **Info-Sheets:** `INFO`-Objekt (now, hour, day, precip, uv, wind, humidity, sun, clouds, bike, clothing, wax, waxchart,
  snow, fzl, stations, station, shortcuts, settings, look, skylight, moon, stars, skyevents, aurora, skycolors, sunspot); Auslöser `data-info="…"` (+ `data-t`, `data-d`, `data-sid`, `data-mode`, `data-slot`).
  Zurück-Geste schließt Sheets (`navPush`/`navPop`/`popstate`).
- **Deep-Links** (Manifest-Shortcuts, Lesezeichen): `?tab=…&info=…&loc=<id>&lat=…&lon=…&name=…&elev=…&d=…&t=…` → `applyDeepLink()`.
- **Widgets:** Echte Android-Homescreen-Widgets gehen nur mit nativer Zusatz-App (APK). Der Nutzer hat das Akzeptieren der
  Android-SDK-Lizenz abgelehnt → stattdessen Manifest-`shortcuts`. Nicht ohne neue Rückfrage wieder aufgreifen.
- **Events:** ein zentraler Click-Handler über `data-act` / `data-tab` / `data-info`.
- UI-Texte auf Deutsch; Zahlen über `fmt()` (Komma, echtes Minuszeichen „−“). Mobile-first (`max-w-md`), Dark Mode über die Klasse `dark` am `<html>`.

## WICHTIG: Tailwind ist vorkompiliert (kein CDN)
Neue oder geänderte Tailwind-Klassen wirken erst, nachdem das CSS neu gebaut wurde:
1. Klassen immer als **vollständige Strings** schreiben (kein `bg-${farbe}-500`), sonst findet der Scanner sie nicht.
2. Eine Kopie von `index.html` erzeugen, in der der Inhalt von `<style id="tw">…</style>` geleert ist (nur scannen, nicht ausliefern).
3. Bauen mit Tailwind **v3**:
   ```
   npm i -D tailwindcss@3
   # tailwind.config.js:
   # module.exports = { darkMode: 'class', content: ['<kopie>.html'],
   #   theme: { extend: { fontFamily: { sans: ['-apple-system','BlinkMacSystemFont','"Segoe UI"','Roboto','Helvetica','Arial','sans-serif'] } } } };
   # in.css: @tailwind base; @tailwind components; @tailwind utilities;
   npx tailwindcss -c tailwind.config.js -i in.css -o app.min.css --minify
   ```
4. Den Inhalt von `<style id="tw">` in `index.html` durch `app.min.css` ersetzen. Build-Dateien nicht committen.

## Checkliste für jede Änderung
1. Inline-Scripts mit `node --check` prüfen (Scripts aus `index.html` extrahieren).
2. Im Browser testen (Playwright/Chromium ist in Cloud-Sessions vorinstalliert). Open-Meteo kann in der Sandbox
   blockiert sein: dann die API mit `route()` und Daten im Open-Meteo-Format mocken und das dem Nutzer offen sagen.
   Für echte Netzabrufe im Browser `proxy: { server: process.env.HTTPS_PROXY }` setzen (Port ändert sich je Sitzung).
   Gesten mit `hasTouch: true` und CDP `Input.dispatchTouchEvent` (touchStart/touchMove/touchEnd) testen.
3. Version erhöhen – **beide** zusammen: `CACHE = 'alpinwetter-vN'` in `sw.js` und `APP_BUILD = N` in `index.html`
   (Anzeige „Version N · Datum“ unten in der App und in der Orte-Liste; `APP_VERSION` enthält das Datum).
   Die App prüft beim Zurückkehren in den Vordergrund und beim Ziehen-zum-Aktualisieren auf Updates (`checkAppUpdate`)
   und lädt nur neu, wenn der neue Service Worker eine andere Version meldet.
4. Nach Rückfrage committen und nach `main` pushen; GitHub Pages veröffentlicht in 1–2 Minuten.
5. Dem Nutzer sagen: App auf dem Handy öffnen (ggf. ganz schließen und neu öffnen) → neue Version; prüfen über die Versionsnummer unten.
