# Projektseite (öffentlich)

Das Schaufenster zu unserem Hobby-Spiel: Familie und Freunde sehen hier, woran wir arbeiten, wie weit wir sind, Bilder und die Story.
Veröffentlicht wird sie über GitHub Pages. Das schaltet der Projektinhaber frei.

**Achtung: Alles in diesem Projekt ist sofort öffentlich**, auch Entwürfe. Interne Aufgaben, Recherchen und Entscheidungen gehören in den privaten Wissensordner, nicht hierher.

## Dateien
| Datei/Ordner | Inhalt |
|---|---|
| `index.html` | die ganze Seite mit sieben Reitern: Übersicht, Neu, Weg (mit Verlauf), Galerie, Story, Mitmachen (mit Formular „Schreib uns“), KI-PC |
| `style.css` | Aussehen (Richtung „Neonregen“, seit 01.12.2026) |
| `bilder/` | `logo-4k.webp` (Logo oben, 4K), `screenshots/` (Bilder aus dem Spiel für Galerie und Kopfbild, das Logo ist das große Titelbild oben) |
| `schriften/` | „Barlow Condensed“ (Überschriften: `kopf.woff2`), „Source Sans 3“ (Text: `text.woff2`, `text-fett.woff2`), „Cormorant Garamond“ (Story: `titel.woff2`, `titel-kursiv.woff2`). Alle SIL Open Font License 1.1, Lizenztexte liegen daneben. Quelle: Fontsource. |

Kein Baukasten-Programm, keine Bibliotheken. Einfach die Dateien bearbeiten.

## Gestaltung („Neonregen“)
- **Farben** kommen aus dem Kopfbild: Petrol-Schwarz als Grund, Cyan für Beschriftungen und Links, **Rot nur als Signal** („hier sind wir“, „entscheiden“, Nummern bei „Mitmachen“). Rot sparsam lassen.
- **Schriftgrößen:** Es gibt nur die Stufen aus `style.css` (`--s-klein`, `--s-text`, `--s-h3`, `--s-h2`, `--s-h1`, dazu `--s-story` für den Erzähltext). Keine eigenen Pixelwerte dazuerfinden. Kleinste Größe 14 px.
- **Abstände:** nur `--raum-1` bis `--raum-4`.
- **Wenige Kästen:** Linien statt Karten. Bewusst anders aussehen dürfen der Weg S0–S8, die Story (Erzählung mit rotem Anfangsbuchstaben) und „Mitmachen“ (roter Rand).
- Die Seite bleibt auch im Hellmodus des Systems dunkel. Das sanfte Einblenden entfällt bei „weniger Bewegung“.

## So aktualisiert man die Seite
Fester Ablauf, etwa alle drei Wochen (entschieden 25.12.2026). Die ausführliche Fassung steht im Wissensordner unter `Aufgaben-Details/Webseite-bauen.md`, Abschnitt „Homepage aktualisieren“.
1. **Aufräumen:** Einträge im Reiter **Neu** (`id="p-neu"`), die älter als drei Wochen sind, ziehen in den **Verlauf** (Reiter Weg, `id="verlauf"`, Datum als `tag leise`). Ihre Bilder aus `id="neu-bilder"` ziehen in die **Galerie**, als neuer Block ganz oben mit `<h3 class="zeitraum">`.
2. **Neu eintragen:** oben im Reiter Neu (Datum als `tag`, fettes Stichwort, 1 bis 3 Sätze, höchstens etwa 10 Einträge). In der Übersicht unter „Neu seit …“ nur die 3 wichtigsten.
3. **Weg:** Unterpunkte (`ok`, `laeuft`, `offen`, `idee`), Fortschrittsleiste (`done`, `now` mit `<em>hier sind wir</em>`) und den Satz darunter (`class="note"`) anpassen.
4. **Stand-Datum** im Startbereich (`class="stand"`) ändern.
5. **Bilder:** nach `bilder/screenshots/`, Name mit Datum vorne, immer **zwei Fassungen**: `2026-12-25_name.webp` (1920 breit, für die Übersicht) und `2026-12-25_name_4k.webp` (3840 breit, lädt beim Antippen über `data-gross`). Muster als Kommentar bei der Galerie. Nie auf eine Dateigröße drücken, die meisten schauen am Handy und zoomen (Wunsch von Wakashu23, 25.12.2026).
6. Nach Änderungen an `style.css` die Nummer `style.css?v=…` in `index.html` hochzählen, sonst zeigen Browser die alte Gestaltung.

**Rezept für scharfe Screenshots (Unreal):** Auflösung 100 bis 200 % statt „nach Bildschirm“, Texturspeicher hochstellen, Figuren in höchster Detailstufe, nah ran, `HighResShot 2` (4K), daraus zwei Fassungen: 3840 und 1920 Pixel breit, WebP Qualität 90, ohne Fotodaten. Nicht auf 300 KB drücken, sonst wird es pixelig.

## Regeln vor jedem Hochladen
- Keine echten Namen, Adressen, Telefonnummern, E-Mail-Adressen, keine GitHub-Namen im Text.
- **Commits nur mit anonymer GitHub-Adresse** (`<Zahl>+<Name>@users.noreply.github.com`), nie mit der eigenen E-Mail.
- Keine Fotos von echten Häusern, Hausnummern, Kennzeichen oder Personen.
- Keine Story-Spoiler (Herkunft der Seuche, warum manche verschont bleiben, was hinter dem versteckten Ende steckt).
- Keine fremden Dienste: keine Google Fonts, keine eingebetteten Videos, keine Cookies, keine Dateien von fremden Servern. **Ausnahme (entschieden 03.12.2026):** der Besucherzähler GoatCounter (ohne Cookies, speichert keine IP-Adressen), eingebunden ganz unten in `index.html`, mit Hinweis im Fußbereich. Übersicht: https://wakashu.goatcounter.com
- **Zweite Ausnahme (13.12.2026):** Formular „Schreib uns“ über Web3Forms (kostenlos, 250 Nachrichten/Monat). Der Schlüssel `access_key` in `index.html` ist öffentlich und darf dort stehen; die Empfängeradresse steht nicht auf der Seite. Hinweis im Fußbereich.
- Bilder: nur freigegebene, je in 1920 und 3840 Pixel Breite (Qualität vor Dateigröße, siehe Rezept oben), `.webp` oder `.jpg`, Fotodaten (EXIF) entfernt, mit Alternativtext (`alt`).
