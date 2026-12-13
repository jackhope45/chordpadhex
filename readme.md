# ChordPadHEX 🎹

**MIDI Chord Generator/Converter & Pad Sequencer** – eine eigenständige Single-File-Web-App (`index.html`).

Kein Setup, keine Abhängigkeiten: Datei im Browser öffnen und loslegen.

1. Schritt - Akkorde auswählen
2. Schritt - "NOff" wählen ob die Noten mit Intialisierung oder NoteOff gesendet werden sollen
3. Schritt - Pads einzeln oder gesamt in die Zwischenablage kopieren
4. Schritt - HEX Werte z.b in JAMJUM oder M-Vave App einfügen
5. Schritt - Speichern und fertig!

Diese App wurde zunächst nur entwickelt um Akkord Progressionen zu entwickeln um diese in Hardware Controllern wie z.b JAMJUM JP-1 oder M-Vave SMK 37 Elite im HEX Format speichern zu können.

Wer ein paar Funktionen mehr sucht sollte sich unbedingt auch mal mein neues Projekt "chordmatrix2" anschauen.

https://github.com/jackhope45/chordmatrix2

Aber hier mehr über ChordPadHex dem kleinen Bruder von chordmatrix2...

![Hauptansicht](assets/screenshot-main.png)

## ✨ Features

- **Chord Pads** – Akkorde auf Matrix Pads anordnen und per Maus/Tastatur spielen oder per MIDI triggern.
- **Arpeggiator** – Pads als Arpeggios mit Pattern, Geschwindigkeit und Oktaven
- **Sequenzer** – Step-Sequencer mit Preset-Speicherung (JSON)
- **Pianoroll** – Noten visuell darstellen
- **Drum-Section** – Drum-Pads und Patterns
- **Keyboard** – eingebautes Keyboard zum direkten Spielen von Noten oder Pads
- **MIDI Player & MIDI Trigger** – MIDI-Wiedergabe und Trigger-Matrix
- **MIDI File Import** – MIDI-Import für Pads Akkorde
- **Web MIDI** – direkte Anbindung an externe Hardware (Synths, MIDI-Interfaces)
- **UMR-Modus** – Universal Midi Remote

![Volle Oberfläche](assets/screenshot-full.png)

## 🚀 Schnellstart

1. `index.html` in einem aktuellen Browser öffnen (Chrome/Edge Opera empfohlen, wegen Web MIDI)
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

| MIDI Trigger | UMR- Universal Midi Remote |
| --- | --- |
| ![MIDI Trigger](assets/screenshot-miditrigger.png) | ![UMR](assets/screenshot-umr.png) |

## 📁 Projektstruktur

```
.
├── index.html      # Die komplette App (Single File)
├── assets/         # Screenshots
```

## 📚 Dokumentation

Die ausführliche Anleitung ist in Arbeit.

## 🛠 Entwicklung

Die App ist bewusst eine einzelne HTML-Datei – CSS und JavaScript sind inline enthalten. Änderungen einfach direkt in `index.html` machen und im Browser testen. Eine Kopie der aktuellen Version am besten vor größeren Änderungen in `Backup/` ablegen.

---

Getestet unter Windows mit Chrome/Edge. Firefox ist nicht MIDI kompatibel... 

Feedback und Ideen sind stets willkommen!
