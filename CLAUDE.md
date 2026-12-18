# CLAUDE.md – Projekt-Tagebuch „Bootsführerschein-Podcast“

> Kurzfassung (Hausmeister-Runde 29.11.2026). Vollständiges früheres Tagebuch (alle Entscheidungen im Detail,
> Fehlersuche Teilwechsel, Prüfung Quellen/Stimme, komplette Test-Liste): `VERLAUF.md`.

## 1. Zweck
Der Nutzer lernt für den **Sportbootführerschein Binnen und See** – nur per Audio (Auto, abends). Die Lern-Podcasts
entstehen im Claude-Chat (Texte nach den amtlichen ELWIS-Prüfungsfragen) und werden mit ElevenLabs vertont.
**Diese App spielt die fertigen MP3s nur ab** (keine Sprachausgabe, kein ElevenLabs-Zugang).
- Folge: 5–10 Min., ein Thema: kurz erklärt → Prüfungsfrage → Pause → Antwort → Merksatz; am Ende 3 Merksätze.
  Reihenfolge: erst **Basis**, dann **See**, dann **Binnen**.
- **App:** https://marchens1977.github.io/Bootsfuehrerschein/ · **Repository:** öffentlich

## 2. Weitermachen hier (Stand 18.12.2026)
- App fertig (Liste, Filter, Player, Weiterhören, Fortschritt, Tempo, automatisch weiter, Sperrbildschirm, Export/Import,
  offline, installierbar). Teilwechsel-Fehler behoben und am Handy getestet ✅. Design-Feinschliff am Handy noch nicht angesehen.
- Folgen: **1 „Lichter und Signale“** (6:21), **2 „Ausweichen und Begegnen“** (6:38), **3 „Tanken, Gas und Feuer“**
  (7:41, erstmals komplett von Claude geschrieben und vertont, 29.11.), **4 „Propeller und Radeffekt“** (8:05, 12.12.),
  **5 „Motor überwachen und Störungen“** (8:14, 12.12.), **6 „Grundregeln an Bord“** (8:11, 18.12.), alle Basis, je 2 Teile.
- Der Nutzer liest die Manuskripte nicht selbst: Claude wählt Thema und Fragen, schreibt, vertont (nach Freigabe der Credits)
  und lädt die MP3s **selbst** herunter (`content_url` aus `creative_get_flow_run_status`, per `curl`, Link gilt ~3 Std.).
- Netz-Freigaben (Umgebung „Default“): `elevenlabsusercontent.com`, `elwis.de`, `www.elwis.de` (29.11.2026).
  **Freigaben/Umgebungs-Änderungen lassen sich in der Handy-App nicht erlauben** (nur „Ablehnen“) → am Pi-Browser
  claude.ai/code öffnen und dort erlauben.
- Nächstes: weitere Folgen; App auf dem Handy und im Auto testen; Veröffentlichung auf YouTube/Spotify vorbereiten.

## 3. Grundregeln (Kurzfassung) + Besonderheiten
- Nutzer hat nie programmiert: Deutsch, einfache Worte, nummerierte Schritte mit „Du machst:“ / „Ich mache:“.
- Nur Samsung-Handy und Raspberry Pi 400, kein PC; Arbeit über GitHub. Pi-Befehle komplett zum Kopieren.
- Unklar → nachfragen. Vor größeren Änderungen kurz sagen, was geplant ist. **Vor jeder Code-Änderung fragen:** `main` oder PR?
- Nichts löschen/überschreiben ohne Rückfrage. Keine Schlüssel/persönlichen Daten ins Repository (öffentlich!).
- Vorher sagen, wenn etwas Geld kostet. **ElevenLabs: immer nur eine Variante.**
- Nur „funktioniert“ melden, wenn getestet. Tests/Hilfsprogramme ins Repository, nach jeder Änderung laufen lassen.

## 4. Entscheidungen und Stolperfallen (gilt weiter)
- **Eine Folge = mehrere MP3-Teile** (ElevenLabs max. 5.000 Zeichen je Auftrag). Die App zeigt sie als eine Folge;
  Zeiten über Teile rechnet `js/zeitleiste.js`.
- Reines HTML/CSS/JS, keine Bibliotheken, kein Build-Schritt. **Ein einziges Audio-Element** (stabil für Sperrbildschirm
  und Lenkradtasten); Länge wird aus den MP3s gemessen. „Fehlt“ nur bei echter 404-Meldung.
- **Teilwechsel abgesichert:** `play()` sofort beim nächsten Teil, Wächter nach 2 s am Teil-Ende, Play/+15 s helfen weiter.
  Plan B, falls es doch hakt: Teile vorab zu einer MP3 zusammenfügen.
- Offline (`sw.js`): App immer; MP3s nach „⬇ Offline speichern“ oder automatisch **nach** dem fertigen Hören
  (Speichern während des Abspielens störte die Wiedergabe). Wiederaufnahme nach Abbruch bis zu 3-mal.
- Lenkrad: Weiter/Zurück = Folge, Spulen = ±15 s. Daten in `localStorage` (`bfp-daten-v1`), Export/Import als JSON.
- Design: Mets-Farben (Hintergrund `#001a42`, Flächen `#002d72`, Orange `#ff5910`), dunkel fürs Auto; Farben in
  `css/style.css` (`:root`). Player-Knöpfe kreisrund mit eigenen SVG-Symbolen (`flex: none`, sonst oval auf 360-px-Handys).
- Claude-Sitzungen können github.io nicht öffnen → Veröffentlichung über den Reiter Actions prüfen.

## 5. Neue Folge – Ablauf und Einstellungen
- **Bequem:** MP3s und Manuskript in Google Drive legen und Claude Code bitten „Hol Folge N … und trag sie ein“.
  Claude holt sie über die Google-Drive-Verbindung (`download_file_content`; Drive-Download per Browser ist gesperrt).
  Ordner: Hauptordner `1OTZ_CjS2TqEH-52egq04CnHjRDk3vslF`, `folgen` (MP3s) `1qfg5up9OnT-VhzsQE2uDcUuE24N2zkG8`,
  `texte` (Manuskripte) `1H75fH5yBp8U2K08bUR6kKn3xQDYiZKZ3`. Klappt auch mit MP3s (getestet 24.11.).
- Dateinamen `folge-NN-a.mp3`, `folge-NN-b.mp3` … (zweistellig, klein, ohne Leerzeichen) in `folgen/`; Manuskript
  `texte/folge-NN.md`; Eintrag in `folgen/folgen.json` (`nummer`, `titel`, `bereich` = Basis/See/Binnen, `teile`).
  MP3s von Folge 1 nicht anfassen.
- **Vertonung (alle Folgen gleich):** ElevenLabs, Stimme „Marco – Warm & Friendly Narrator“ (`xpx2H2DghGxsTBJ1pQO1`),
  Modell `eleven_v4`, max. 5.000 Zeichen je Teil, **eine** Variante, bezahltes Konto.
- **Quellen:** nur amtlich (ELWIS, Gesetze) – keine Kurs-, Video-, App- oder Lehrbuchtexte. Quellen im Manuskript eintragen.
- **Amtliche Kataloge (Stand 01.08.2023) liegen als PDF in Drive `texte`:** `Fragenkatalog-Binnen-August-2023.pdf`
  (`1SnWyG2FVXHQNKb27oNlsC4PkX7Yi6nub`, Basis 1–72, Binnen 73–253, Segeln 254–300) und `Fragenkatalog-See-August-2023.pdf`
  (`1N_lLQfRmabsCbyeO85c8qcy4eRy8Fn6b`). Lesen mit `read_file_content` (Ergebnis zu groß → Datei, mit `jq -r .fileContent`).
  elwis.de selbst ist in Claude-Sitzungen gesperrt. Bildfragen (Tafelzeichen, Lichter 16–30) fehlen im Text als Bild.
- **Basisfragen schon verwendet:** 1–16, 24, 34, 36, 37, 41–57, 59, 61, 62, 63, 64, 68, 69, 70, 72.
  Ideen für später: Anlegen/Ankern/Verlassen (35, 39, 40, 60),
  Umwelt (31–33, 38), Gas Betrieb (65, 66), Rettungsmittel/Wetter (67, 71).
- **Kosten:** Folge 3: 6.853 Credits ≈ 1,37 $; Folge 4 (7.620 Zeichen) nur 3.810 Credits ≈ 0,76 $ (etwa 0,5 Credit je Zeichen); Folge 5: 3.729 Credits; Folge 6: 3.694 Credits. Starter-Tarif: Neustart am 18.; nicht verbrauchte Credits werden automatisch mitgenommen
  (bis zum Doppelten des Monatsguthabens, nur solange der Tarif bleibt). Stand 18.12.2026: 35.144 Credits vor Folge 6.

## 6. Aufbau und Tests
`index.html`, `css/style.css`, `js/zeitleiste.js`, `js/app.js`, `sw.js`, `manifest.webmanifest`, `icons/`,
`folgen/`, `texte/`, `tests/`, `werkzeuge/`, `.github/workflows/` (prüft folgen.json bei jeder Änderung).
- `node tests/pruefe-folgen.mjs` (mit `--streng`: fehlende MP3s = Fehler) – folgen.json, MP3s, Manuskripte, Zeichen je Teil, Zeitleiste.
- `node tests/browser-test.mjs` – echte App in Chromium mit Test-Tönen (Teilwechsel, Spulen, Offline, Export/Import, Design 320/360/412 px).
- Hilfsprogramme: `python3 werkzeuge/mache-icons.py` (Symbole), `node werkzeuge/bildschirmfoto.mjs bild.png 360 [--spielt]`.

## 7. Offene Punkte
- [ ] Alles auf dem Handy und im Auto testen (Liste unten).
- [ ] Weitere Folgen (Basis, dann See, dann Binnen). Folge 3 am Handy anhören (Aussprache, Pausen).
- [ ] Ideen: Schlaf-Timer, Lesezeichen/Kapitel, „nur ungehörte Folgen“.
- **YouTube/Spotify (kostenlos geplant):** Quellen und Stimme geprüft ✅ (Einzelheiten `VERLAUF.md`). Noch offen:
  [ ] ELWIS-Nutzungshinweise lesen · [ ] Hinweis „Gesprochen mit einer KI-Stimme (ElevenLabs)“ in jede Beschreibung ·
  Cover, Kanal, Beschreibungstexte noch nicht gebaut (Cover ohne Mets-Logo, nur Farben).

## 8. Test-Liste für den Nutzer (am Handy abhaken)
- [ ] Folge 3 „Tanken, Gas und Feuer“ (7:41) anhören: Aussprache, Pausen, Übergang A → B.
- [ ] Folge 4 „Propeller und Radeffekt“ (8:05) anhören: Aussprache (Backbord, Radeffekt, Schraubenstrom), Übergang A → B.
- [ ] Folge 5 „Motor überwachen und Störungen“ (8:14) anhören: Aussprache (Impeller, Seeventil, Quickstopp).
- [ ] Folge 6 „Grundregeln an Bord“ (8:11) anhören: Aussprache (Luv, Lee, Promille, Kilowatt), Übergang A → B.
- [ ] Folge 1 läuft nach „Gleich geht es weiter mit Teil vier“ von selbst mit Teil B weiter – Bildschirm an **und** gesperrt.
- [ ] Balken und Restzeit gelten für die ganze Folge; ±15 s klappt an der Grenze A/B.
- [ ] Weiterhören nach App-Neustart; Status Neu → Angefangen → Fertig (Zähler „2×“); Tempo bleibt gemerkt.
- [ ] „Automatisch weiter“: nach Folge 1 startet Folge 2 (6:38 Min.); „Folge wiederholen“ klappt.
- [ ] Sperrbildschirm zeigt den Titel; Play/Pause dort; im Auto: Titel im Display, Lenkradtasten.
- [ ] Installieren; „⬇ Offline speichern“ → Flugmodus → Folge spielt; fertig gehörte Folge zeigt „✓ Offline“.
- [ ] Design: Knöpfe kreisrund und gut zu treffen, Play ▶/⏸, Balken orange, „Automatisch weiter“ erkennbar, neues Symbol.
- [ ] ☰ → „Fortschritt sichern“ lädt eine Datei; „Fortschritt einlesen“ stellt den Stand wieder her.
