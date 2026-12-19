<div align="center">
  <img src="assets/logo/luma-icon.png" width="132" alt="Luma-Symbol: ein offenes Buch mit einem Lichtstrahl">
  <h1>Luma</h1>
  <strong>Deine Bücher. Deine Ordnung. Dein Kindle.</strong><br>
  Deine persönliche E-Book-Bibliothek für Windows mit eigenen Ordnern und Kindle-Export.
  <p>
    <img src="https://img.shields.io/badge/version-0.1.0-blue" alt="Version 0.1.0">
    <img src="https://img.shields.io/badge/platform-Windows%2011-0078D4?logo=windows11&logoColor=white" alt="Windows 11">
    <img src="https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1">
    <img src="https://img.shields.io/badge/Konvertierung-MOBI%20%7C%20AZW3-2E8B57" alt="MOBI- und AZW3-Konvertierung">
    <img src="https://img.shields.io/badge/Lizenz-MIT-green" alt="MIT-Lizenz">
  </p>
  <p>Sprache: <a href="README.de.md">Deutsch</a> · <a href="README.md">English</a></p>
</div>

---

## ✨ Über Luma

Luma ist deine persönliche E-Book-Bibliothek für Windows. Lege den Speicherort selbst fest, ordne deine Bücher in einer eigenen Ordnerstruktur, suche Metadaten im Internet und kopiere Kindle-fertige Dateien auf ein angeschlossenes Gerät.

Die Bibliotheksdateien bleiben auf deinem PC. Calibre wird nicht benötigt.

* * *

## 🖼️ Screenshots

### Hauptfenster

<p align="center">
  <img src="assets/screenshots/main_window_deu.png" width="900" alt="Luma-Hauptfenster mit deutscher Oberfläche und Beispielbibliothek">
</p>

### Über Luma

<p align="center">
  <img src="assets/screenshots/about_window_deu.png" width="460" alt="Über-Dialog von Luma auf Deutsch">
</p>

* * *

## 🚀 Funktionen

- EPUB-, PDF-, MOBI-, AZW3- und TXT-Dateien in die Bibliothek aufnehmen.
- Eigene Ordner und Unterordner anlegen, zum Beispiel Fantasy/Tolkien.
- Bücher als Cover-Karten anzeigen und nach Ordner filtern.
- Metadatensuche und Aktionen stehen in getrennten Zeilen oberhalb der Buchkarten.
- Oberfläche über **Einstellungen** auf Englisch oder Deutsch sowie auf Hell oder Dunkel umstellen.
- Metadaten über die Deutsche Nationalbibliothek (DNB), Google Books und Open Library suchen oder manuell eintragen. Mit einem Doppelklick auf ein Buch öffnest du die Metadaten und kannst ein eigenes Cover auswählen.
- DRM-freie EPUB-Dateien mit dem mitgelieferten Epub3-Kindle-Konverter in MOBI oder AZW3 umwandeln.
- EPUBs mit einem Klick in MOBI umwandeln und per USB auf ein Kindle senden.
- Das ursprüngliche EPUB bleibt beim Umwandeln erhalten.

* * *

## 📚 Bibliothek und Ordner

Über **Speicherort wählen** legst du fest, wo Luma deine Bibliothek speichert. Importierte Bücher werden in die Bibliothek kopiert. Metadaten liegen in library.json; heruntergeladene Covers liegen im Ordner covers.

Über **Einstellungen** kannst du die Anzeigesprache (Deutsch oder Englisch) und das Design (Hell oder Dunkel) auswählen. Die Auswahl wird für den nächsten Start gespeichert.

### Eigene Ordner anlegen und Bücher sortieren

1. Klicke auf **Ordner anlegen** und gib einen Ordnernamen ein. Für Unterordner verwende einen Schrägstrich, zum Beispiel Fantasy/Tolkien.
2. Klicke auf die Buchkarte, die du verschieben möchtest.
3. Klicke auf **In Ordner verschieben**.
4. Wähle den Zielordner aus der Liste und bestätige.
5. Über den Ordnerfilter oberhalb der Buchkarten kannst du den Ordner anzeigen.

Zum Entfernen mehrerer Bücher markiere die Kästchen auf den Buchkarten und klicke auf **Entfernen**. Die Buchdateien bleiben in der Bibliothek erhalten.

Liegt ein Buch bereits in der Luma-Bibliothek, wird es dort an den neuen Ort verschoben. Liegt die Quelldatei außerhalb der Bibliothek, kopiert Luma sie in die Bibliothek und lässt die Originaldatei am bisherigen Ort.

* * *

## 📲 Umwandeln und auf Kindle kopieren

1. Wähle ein EPUB in der Buchansicht aus.
2. Für eine Datei ohne Kindle-Transfer wähle **MOBI** oder **AZW3** und klicke auf **Umwandeln**. Die Datei wird neben dem EPUB in der Bibliothek gespeichert, aber nicht als zusätzlicher Bucheintrag angezeigt.
3. Für den direkten Transfer schließe dein Kindle per USB an und klicke auf **Mobi erstellen und an Kindle senden**. Luma zeigt den Fortschritt an und meldet den erfolgreichen Transfer.

Der Konverter ist als eigenständige Windows-Datei im Repository enthalten. Calibre muss nicht installiert sein. Für den USB-Transfer muss Windows das angeschlossene Kindle als Wechsellaufwerk erkennen. Luma kopiert die MOBI-Datei in den Dokumente-Ordner des Geräts.

### Grenzen der Konvertierung

Der mitgelieferte Epub3-Kindle-Konverter verarbeitet EPUB als Eingabe und erzeugt MOBI oder AZW3. Er unterstützt einen dokumentierten Teil der EPUB-Funktionen, aber nicht jede EPUB-Datei und nicht alle Sonderfunktionen. DRM-geschützte Bücher lassen sich damit nicht umwandeln. Kindle-Modelle vor dem Kindle Touch (4. Generation) liegen außerhalb des unterstützten Bereichs. Das erzeugte MOBI enthält neben dem neueren KF8-Leseinhalt eine begrenzte Kompatibilitätsschicht für ältere Kindles. Das bedeutet nicht, dass es nur auf alten Geräten funktioniert: Laut Projekt werden Kindle ab dem Kindle Touch (4. Generation) unterstützt; die 11. und 12. Generation liegen innerhalb dieses Bereichs. Die tatsächliche Darstellung hängt auch von der EPUB-Datei und der Firmware ab. Buchcover im Buch werden unterstützt. Cover-Miniaturen in der Kindle-Bibliothek unterstützt das Projekt für MOBI, nicht für AZW3.

Details stehen in den [Kompatibilitätshinweisen von Epub3-Kindle](https://github.com/cbz-tools/Epub3-Kindle#limitations).

* * *

## 🌐 Metadatensuche

Die Suche fragt zuerst die Deutsche Nationalbibliothek ab und nutzt Open Library sowie Google Books als weitere Quellen. Bei einer ISBN-Suche wird die ISBN direkt abgefragt; dadurch hängt die Suche nicht allein von Googles gelegentlich ausgeschöpftem Anfragekontingent (HTTP 429) ab. Gib Titel, Autor oder ISBN in das Suchfeld ein. Titel, Autor, ISBN, Erscheinungsjahr und Beschreibung kannst du auch manuell bearbeiten.

Für die Online-Suche ist eine Internetverbindung erforderlich. Die Anbieter können Anfragen begrenzen oder keinen Treffer für ein Buch haben. Die manuelle Eingabe bleibt verfügbar.

* * *

## 🔐 Lokale Daten und Datenschutz

Bücher und Bibliotheksdaten bleiben im ausgewählten Speicherort. Bei einer Online-Metadatensuche wird der Suchtext an die Deutsche Nationalbibliothek, Google Books oder Open Library gesendet. Das ausgewählte EPUB wird erst bei **Mobi erstellen und an Kindle senden** umgewandelt und auf das Kindle kopiert.

Der Standardordner ist Dokumente/Luma. Der gewählte Speicherort wird unter %APPDATA%/Luma/settings.json gespeichert.

* * *

## 🧰 Voraussetzungen

- Windows 11
- Windows PowerShell 5.1
- Für den direkten Transfer: per USB angeschlossenes Kindle, das Windows als Wechsellaufwerk erkennt

Calibre und zusätzliche PowerShell-Module werden nicht benötigt.

* * *

## 🚀 Luma starten

1. Lade das Repository vollständig herunter oder klone es. Der Ordner tools muss neben Luma.ps1 erhalten bleiben.
2. Starte Start-Luma.bat per Doppelklick oder führe diesen Befehl in PowerShell aus:

       powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Luma.ps1

3. Beim ersten Start legt Luma Dokumente/Luma an. Über **Speicherort wählen** kannst du einen anderen Ordner festlegen.

* * *

## 📁 Projektstruktur

    Luma/
    ├── assets/
    │   ├── logo/
    │   │   ├── luma-icon.png
    │   │   └── luma-icon.ico
    │   └── screenshots/
    │       ├── main_window_deu.png
    │       ├── main_window_eng.png
    │       ├── about_window_deu.png
    │       └── about_window_eng.png
    ├── tools/epub3-kindle.exe
    ├── Luma.ps1
    ├── Start-Luma.bat
    ├── README.md
    ├── README.de.md
    ├── THIRD_PARTY_NOTICES.md
    └── LICENSE

* * *

## 🧩 Technologie

| Komponente | Technologie |
|---|---|
| Sprache und Oberfläche | PowerShell 5.1, Windows Forms |
| E-Book-Konvertierung | Epub3-Kindle 0.5.4, mitgelieferte Windows-x64-Version |
| Metadaten | DNB SRU, Google Books API, Open Library API |
| Plattform | Windows 11 |
| Lizenz | MIT |

* * *

## 📌 Entwicklungsstand

Luma ist ein früher Prototyp. Bibliotheksverwaltung, Metadatensuche und Konvertierung werden weiterentwickelt. Prüfe Konvertierungsergebnisse mit deinem Kindle-Modell und typischen EPUB-Dateien.

* * *

## 📄 Lizenz

Luma wird unter der **MIT-Lizenz** veröffentlicht. Den vollständigen Text findest du in [LICENSE](https://github.com/wildcardcharacter/Luma/blob/main/LICENSE).

Der enthaltene Epub3-Kindle-Konverter steht ebenfalls unter MIT-Lizenz. Lizenz- und Drittanbieterhinweise liegen im tools-Ordner und sind in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) zusammengefasst.

* * *

## 🔗 Links

- 🌐 **Website:** [wildcardcharacter.github.io](https://wildcardcharacter.github.io)
- 💻 **GitHub:** [wildcardcharacter/Luma](https://github.com/wildcardcharacter/Luma)
- ☕ **Support:** [buymeacoffee.com/wildcardcharacter](https://buymeacoffee.com/wildcardcharacter)

* * *

### Luma

**Deine Bücher. Deine Ordnung. Dein Kindle.**

Mit ❤️ und PowerShell für Windows 11 entwickelt 🪟

© 2026 Markus
