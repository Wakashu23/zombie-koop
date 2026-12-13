# Projektseite (öffentlich)

Das Schaufenster zu unserem Hobby-Spiel: Familie und Freunde sehen hier, woran wir arbeiten, wie weit wir sind, Bilder und die Story.
Veröffentlicht wird sie über GitHub Pages. Das schaltet der Projektinhaber frei.

**Achtung: Alles in diesem Projekt ist sofort öffentlich**, auch Entwürfe. Interne Aufgaben, Recherchen und Entscheidungen gehören in den privaten Wissensordner, nicht hierher.

## Dateien
| Datei/Ordner | Inhalt |
|---|---|
| `index.html` | die ganze Seite mit sechs Reitern: Übersicht, Weg, Galerie, Story, Mitmachen (mit Formular „Schreib uns“), KI-PC |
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
1. **Fortschritt:** In `index.html` beim Weg (`class="route"`) die Klassen setzen: `done` = geschafft (cyan), `now` = gerade dran (rot, mit `<em>hier sind wir</em>`). Den Satz darunter (`class="note"`) anpassen.
2. **Woran wir gerade arbeiten:** die Einträge in `class="log"` im Abschnitt „Diese Woche“ anpassen. Markierung: `tag` = läuft, `tag signal` = entscheiden, `tag leise` = als Nächstes.
3. **Stand-Datum** im Startbereich (`class="stand"`) ändern.
4. **Galerie:** Bild nach `bilder/` legen und in `index.html` im Bereich `id="gallery"` eintragen (Muster steht dort als Kommentar). Ist kein Bild eingetragen, erscheint automatisch „Die ersten Bilder kommen bald“.

## Regeln vor jedem Hochladen
- Keine echten Namen, Adressen, Telefonnummern, E-Mail-Adressen, keine GitHub-Namen im Text.
- **Commits nur mit anonymer GitHub-Adresse** (`<Zahl>+<Name>@users.noreply.github.com`), nie mit der eigenen E-Mail.
- Keine Fotos von echten Häusern, Hausnummern, Kennzeichen oder Personen.
- Keine Story-Spoiler (Herkunft der Seuche, warum manche verschont bleiben, was hinter dem versteckten Ende steckt).
- Keine fremden Dienste: keine Google Fonts, keine eingebetteten Videos, keine Cookies, keine Dateien von fremden Servern. **Ausnahme (entschieden 03.12.2026):** der Besucherzähler GoatCounter (ohne Cookies, speichert keine IP-Adressen), eingebunden ganz unten in `index.html`, mit Hinweis im Fußbereich. Übersicht: https://wakashu.goatcounter.com
- **Zweite Ausnahme (13.12.2026):** Formular „Schreib uns“ über Web3Forms (kostenlos, 250 Nachrichten/Monat). Der Schlüssel `access_key` in `index.html` ist öffentlich und darf dort stehen; die Empfängeradresse steht nicht auf der Seite. Hinweis im Fußbereich.
- Bilder: nur freigegebene, höchstens 1920 Pixel breit, möglichst unter 300 KB, `.webp` oder `.jpg`, Fotodaten (EXIF) entfernt, mit Alternativtext (`alt`).
