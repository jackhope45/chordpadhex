# ChordPadHEX 🎹

**MIDI Chord Generator & Pad Sequencer** – eine eigenständige Single-File-Web-App (`index.html`). Kein Setup, keine Abhängigkeiten: Datei im Browser öffnen und loslegen.

![Hauptansicht](assets/screenshot-main.png)

## ✨ Features

- **Chord Pads** – Akkorde auf hexagonalen Pads anordnen und per Maus/Tastatur spielen
- **Arpeggiator** – Pads als Arpeggios mit Pattern, Geschwindigkeit und Oktaven
- **Sequenzer** – Step-Sequencer mit Preset-Speicherung (JSON)
- **Pianoroll** – Noten visuell bearbeiten
- **Drum-Section** – Drum-Pads und Patterns
- **Keyboard** – eingebautes Keyboard zum direkten Spielen
- **MIDI Player & MIDI Trigger** – MIDI-Wiedergabe und Trigger-Matrix
- **Web MIDI** – direkte Anbindung an externe Hardware (Synths, MIDI-Interfaces)
- **UMR-Modus** – Variante `ChordPadHEX_UMR12`

![Volle Oberfläche](assets/screenshot-full.png)

## 🚀 Schnellstart

1. `index.html` in einem aktuellen Browser öffnen (Chrome/Edge empfohlen, wegen Web MIDI)
2. MIDI-Gerät verbinden oder eingebautes Keyboard nutzen
3. Loslegen 🎶

Es ist kein Server und keine Installation nötig – alles läuft lokal im Browser.

## 🖼 Eindrücke

| Keyboard | Arpeggiator |
| --- | --- |
| ![Keyboard](assets/screenshot-keyboard.png) | ![Arpeggiator](assets/screenshot-arp.png) |

| Drum | Pianoroll |
| --- | --- |
| ![Drum](assets/screenshot-drum.png) | ![Pianoroll](assets/screenshot-pianoroll.png) |

| Sequenzer | MIDI Player |
| --- | --- |
| ![Sequenzer](assets/screenshot-sequenzer.png) | ![MIDI Player](assets/screenshot-midiplayer.png) |

| MIDI Trigger | UMR |
| --- | --- |
| ![MIDI Trigger](assets/screenshot-miditrigger.png) | ![UMR](assets/screenshot-umr.png) |

## 📁 Projektstruktur

```
.
├── index.html      # Die komplette App (Single File)
├── assets/         # Screenshots
├── Files/          # Anleitung & Handbuch
└── Backup/         # Ältere Versionen & Presets
```

## 📚 Dokumentation

Die ausführliche Anleitung liegt unter `Files/ChordPadHEX_Anleitung.pdf`, zusätzlich gibt es ein interaktives Handbuch (`Files/chordpadhex_interaktives_handbuch_referenz.html`).

## 🛠 Entwicklung

Die App ist bewusst eine einzelne HTML-Datei – CSS und JavaScript sind inline enthalten. Änderungen einfach direkt in `index.html` machen und im Browser testen. Eine Kopie der aktuellen Version vor größeren Änderungen in `Backup/` ablegen.

---

Getestet unter Windows mit Chrome/Edge. Feedback und Ideen sind willkommen!
