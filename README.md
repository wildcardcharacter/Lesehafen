# Lesehafen

![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-blue) ![Windows 11](https://img.shields.io/badge/platform-Windows%2011-0078D4?logo=windows11&logoColor=white) ![PowerShell 5.1](https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white) ![MIT License](https://img.shields.io/badge/license-MIT-green)

**Deine E-Book-Bibliothek für Windows.** Lesehafen verwaltet E-Books in einer frei wählbaren Bibliothek mit eigener Ordnerstruktur, Metadatensuche und Kindle-Export.

## Funktionen

- E-Books in eine Bibliothek an einem frei wählbaren Speicherort kopieren
- Eigene Ordner und Unterordner anlegen, zum Beispiel Fantasy/Tolkien
- Bücher als Cover-Karten anzeigen und nach Ordner filtern
- Metadaten manuell pflegen oder online über Open Library und Google Books suchen
- DRM-freie EPUB-Dateien mit dem mitgelieferten Epub3-Kindle-Konverter in MOBI oder AZW3 umwandeln
- Konvertierte Dateien zusätzlich in die Bibliothek aufnehmen und auf ein angeschlossenes Kindle-Laufwerk kopieren

Die EPUB-Quelldatei bleibt beim Konvertieren erhalten. Die Konvertierung benötigt keine separate Calibre-Installation.

## Starten

Voraussetzungen: Windows 11 und Windows PowerShell 5.1.

1. Repository vollständig herunterladen oder klonen. Die Datei tools/epub3-kindle.exe muss im Unterordner tools liegen.
2. Start-Lesehafen.bat doppelklicken oder in PowerShell starten:

       powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Lesehafen.ps1

3. Beim ersten Start wird standardmäßig %USERPROFILE%\Documents\Lesehafen als Bibliothek angelegt. Über „Speicherort wählen“ kann ein anderer Ort eingestellt werden.

Die Bibliotheksdatei library.json und Covers werden in diesem Bibliotheksordner gespeichert. Einstellungen für den ausgewählten Speicherort liegen unter %APPDATA%\Lesehafen\settings.json.

## EPUB in MOBI oder AZW3 umwandeln

1. Ein EPUB in der Buchansicht auswählen.
2. Im Formatfeld MOBI oder AZW3 wählen.
3. „Umwandeln“ anklicken.
4. Die erzeugte Datei erscheint als zusätzlicher Eintrag in derselben Bibliothek. Ein vorhandenes Buch wird nicht überschrieben.
5. Den neuen MOBI- oder AZW3-Eintrag auswählen und „Auf Kindle kopieren“ anklicken.

Lesehafen kopiert dabei die bereits konvertierte Datei unverändert auf das Kindle-Laufwerk. Eine Umwandlung beim Kopieren findet nicht statt.

## Bücher in eigene Ordner verschieben

1. Falls der Zielordner noch nicht existiert, klicke auf **Ordner anlegen** und gib den Namen ein. Für Unterordner kannst du zum Beispiel `Fantasy/Tolkien` verwenden.
2. Klicke in der Buchansicht auf die Buchkarte, die du verschieben möchtest.
3. Klicke auf **In Ordner verschieben**.
4. Gib im Dialog den Namen des vorhandenen Ordners genau so ein, wie er angelegt wurde, und bestätige mit **OK**.
5. Wähle den Ordner im Filter oben aus, um die Bücher darin anzuzeigen.

Das Buch wird in den entsprechenden Bibliotheksordner verschoben. Die Quelldatei außerhalb der Lesehafen-Bibliothek bleibt dabei erhalten.

## Unterstützte Formate und Grenzen

### Import und Verwaltung

EPUB, PDF, MOBI, AZW3 und TXT können in die Bibliothek aufgenommen werden. Diese Dateien werden verwaltet und bei Bedarf auf ein angeschlossenes Wechsellaufwerk kopiert.

### Konvertierung

Der mitgelieferte Konverter verarbeitet EPUB als Eingabe und erzeugt MOBI oder AZW3. Seine Unterstützung deckt einen dokumentierten Teil der EPUB-3.3-Funktionen ab, aber nicht jede EPUB-Datei und nicht jede Sonderfunktion. DRM-geschützte Bücher lassen sich damit nicht umwandeln.

Epub3-Kindle unterstützt laut Projekt keine Kindle-Geräte vor dem Kindle Touch (4. Generation). Seine MOBI-Datei enthält nur eine minimale ältere Kompatibilitätsschicht und den neueren KF8-Leseinhalt; sie ist kein vollständiges MOBI7 für sehr alte Geräte. In-Buch-Cover werden unterstützt. Kindle-Bibliotheksminiaturen werden laut Projekt für MOBI, nicht aber für AZW3 unterstützt.

Die konkreten Grenzen und der geprüfte Funktionsumfang stehen in der Epub3-Kindle-Dokumentation: https://github.com/cbz-tools/Epub3-Kindle#limitations

### Kindle-Kopie

Der Kindle muss per USB als Wechsellaufwerk erkannt werden. Lesehafen kopiert die ausgewählte Datei in den Dokumente-Ordner des Geräts. EPUB wird dabei nicht konvertiert; bitte vorher MOBI oder AZW3 erzeugen. Ob ein bestimmtes Format auf jedem Kindle-Modell lesbar ist, hängt vom Modell und der Firmware ab.

### Online-Metadaten

Die Suche benötigt eine Internetverbindung. Lesehafen fragt Open Library und Google Books ab. Die Dienste können Anfragen begrenzen oder einzelne Bücher nicht finden; Metadaten lassen sich deshalb auch manuell eintragen.

## Mitgelieferter Konverter und Lizenzen

tools/epub3-kindle.exe ist der Windows-x64-Build von Epub3-Kindle v0.5.4: https://github.com/cbz-tools/Epub3-Kindle/releases/tag/v0.5.4

SHA-256:

    30988BF5976B1DAB6B0851D6A0A7FE366E439C96491CE6C686EFE76B28D1B792

Epub3-Kindle steht unter MIT-Lizenz. Die Lizenz und die Laufzeit-Abhängigkeiten sind in tools/Epub3-Kindle-LICENSE und tools/Epub3-Kindle-THIRD-PARTY-NOTICES.md enthalten. Lesehafen selbst steht unter der MIT-Lizenz; siehe LICENSE.

## Projektstatus

Früher Prototyp. Die Windows-Oberfläche und die Konvertierung werden weiterentwickelt. Vor einer Veröffentlichung sollten Konvertierungen mit den eigenen Kindle-Modellen und typischen EPUB-Dateien geprüft werden.

---

## 📄 Lizenz

Lesehafen wird unter der **MIT-Lizenz** veröffentlicht.

Den vollständigen Lizenztext findest du in [`LICENSE`](https://github.com/wildcardcharacter/Lesehafen/blob/main/LICENSE).

---

## 🔗 Links

- 🌐 **Website:** [wildcardcharacter.github.io](https://wildcardcharacter.github.io)
- 💻 **GitHub:** [wildcardcharacter/Lesehafen](https://github.com/wildcardcharacter/Lesehafen)
- ☕ **Support:** [buymeacoffee.com/wildcardcharacter](https://buymeacoffee.com/wildcardcharacter)

---

### ⚓ Lesehafen

**Deine Bücher. Deine Ordnung.**

Mit ❤️ und PowerShell für Windows 11 entwickelt 🪟

© 2026 Markus
