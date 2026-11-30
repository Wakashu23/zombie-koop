# Projektseite (öffentlich)

Das Schaufenster zu unserem Hobby-Spiel: Familie und Freunde sehen hier, woran wir arbeiten, wie weit wir sind, Bilder und die Story.
Veröffentlicht wird sie über GitHub Pages. Das schaltet der Projektinhaber frei.

**Achtung: Alles in diesem Projekt ist sofort öffentlich**, auch Entwürfe. Interne Aufgaben, Recherchen und Entscheidungen gehören in den privaten Wissensordner, nicht hierher.

## Dateien
| Datei/Ordner | Inhalt |
|---|---|
| `index.html` | die ganze Seite mit vier Reitern: Übersicht, Galerie, Story, KI-PC |
| `style.css` | Aussehen (Richtung „Dämmerung“) |
| `bilder/` | freigegebene Bilder für die Galerie |
| `schriften/` | Schriften „Cormorant Garamond“ (Überschriften: `titel.woff2`, `titel-kursiv.woff2`) und „Source Sans 3“ (Text: `text.woff2`, `text-fett.woff2`), Lizenz SIL Open Font License 1.1, Lizenztexte liegen daneben. Quelle: Fontsource. |

Kein Baukasten-Programm, keine Bibliotheken. Einfach die Dateien bearbeiten.

## So aktualisiert man die Seite
1. **Fortschritt:** In `index.html` beim Weg (`class="path"`) die Klassen setzen: `done` = geschafft, `now` = gerade dran. `--p` ist die Länge der Leuchtlinie in Prozent (je Stufe etwa 11).
2. **Woran wir gerade arbeiten:** die Karten (`class="card"`) im Abschnitt „Diese Woche am Feuer“ anpassen. Chips: `chip` = läuft, `chip decide` = entscheiden, `chip next` = als Nächstes.
3. **Stand-Datum** im Startbereich (`class="stand"`) ändern.
4. **Galerie:** Bild nach `bilder/` legen und in `index.html` im Bereich `id="gallery"` eintragen (Muster steht dort als Kommentar). Ist kein Bild eingetragen, erscheint automatisch „Die ersten Bilder kommen bald“.

## Regeln vor jedem Hochladen
- Keine echten Namen, Adressen, Telefonnummern, E-Mail-Adressen, keine GitHub-Namen im Text.
- Keine Fotos von echten Häusern, Hausnummern, Kennzeichen oder Personen.
- Keine Story-Spoiler (Herkunft der Seuche, warum manche verschont bleiben, was hinter dem versteckten Ende steckt).
- Keine fremden Dienste: keine Google Fonts, keine Statistik, keine eingebetteten Videos, keine Cookies, kein Kontaktformular, keine Dateien von fremden Servern.
- Bilder: nur freigegebene, höchstens 1920 Pixel breit, möglichst unter 300 KB, `.webp` oder `.jpg`, Fotodaten (EXIF) entfernt, mit Alternativtext (`alt`).
