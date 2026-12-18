<div align="center">
  <img src="assets/logo/lesehafen-icon.png" width="132" alt="Lesehafen icon: an open book beneath a lighthouse">
  <h1>⚓ Lesehafen</h1>
  <strong>Your books. Your shelves. Your Kindle.</strong><br>
  A personal ebook library for Windows with custom folders and Kindle export.
  <p>
    <img src="https://img.shields.io/badge/version-0.1.0-blue" alt="Version 0.1.0">
    <img src="https://img.shields.io/badge/platform-Windows%2011-0078D4?logo=windows11&logoColor=white" alt="Windows 11">
    <img src="https://img.shields.io/badge/PowerShell-5.1-5391FE?logo=powershell&logoColor=white" alt="PowerShell 5.1">
    <img src="https://img.shields.io/badge/conversion-MOBI%20%7C%20AZW3-2E8B57" alt="MOBI and AZW3 conversion">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT License">
  </p>
  <p>Language: <a href="README.md">English</a> · <a href="README.de.md">Deutsch</a></p>
</div>

---

## ✨ About

Lesehafen is a personal ebook library for Windows. Keep your books in a library folder you choose, organize them in your own folder structure, look up metadata online, and copy Kindle-ready files to a connected device.

The library files remain on your computer. Lesehafen does not require Calibre.

* * *

## 🚀 Features

- Import EPUB, PDF, MOBI, AZW3 and TXT files into your library.
- Create custom folders and nested folders such as Fantasy/Tolkien.
- Browse books as cover cards and filter by folder.
- Keep metadata search and actions on separate rows above the book cards.
- Switch the interface between English and German and choose light or dark mode in **Settings**.
- Search for metadata through the German National Library (DNB), Google Books and Open Library, or enter it manually. Double-click a book to edit its metadata and choose a custom cover.
- Convert DRM-free EPUB files to MOBI or AZW3 with the bundled Epub3-Kindle converter.
- Convert an EPUB to MOBI and send it directly to a Kindle connected over USB.
- Keep the original EPUB when creating a converted copy.

* * *

## 📚 Your Library and Folders

Choose where the library lives with **Choose library location**. Lesehafen copies imported books into that library and stores its metadata in library.json, with downloaded covers in the covers folder.

Use **Settings** to choose English or German and a light or dark appearance. Your choice is saved for the next launch.

### Create and organize folders

1. Click **Create folder** and enter a folder name. Use a slash for a nested folder, for example Fantasy/Tolkien.
2. Select a book card.
3. Click **Move to folder**.
4. Choose the destination folder from the list and confirm.
5. Use the folder filter above the book cards to view that folder.

To remove multiple books, tick their checkboxes on the book cards and click **Remove**. The book files remain in the library.

When a book already lives inside the Lesehafen library, moving it updates its location there. If its source file is outside the library, Lesehafen copies it into the library and leaves the original in place.

* * *

## 📲 Convert and Copy to Kindle

1. Select an EPUB book.
2. To create a file without transferring it, choose **MOBI** or **AZW3** and click **Convert**. The converted file is saved beside the EPUB in the library, without adding another book card.
3. To transfer directly, connect your Kindle by USB and click **Create MOBI and send to Kindle**. Lesehafen shows progress and confirms when the transfer is complete.

The converter is included in the repository as a standalone Windows executable. Calibre does not need to be installed. For USB transfer, connect the Kindle so Windows recognizes it as a removable drive. Lesehafen copies the selected file into the device's documents folder.

### Conversion limits

The bundled Epub3-Kindle converter supports EPUB input and MOBI or AZW3 output within its documented EPUB feature set. It does not convert DRM-protected books and does not support every EPUB feature. Kindle models earlier than Kindle Touch (4th generation) are outside its supported range. The MOBI output includes newer KF8 reading content plus a limited compatibility layer for older Kindles. This does not mean it only works on old devices: the project supports Kindles from the Kindle Touch (4th generation) onward, which includes the 11th and 12th generations. Actual rendering also depends on the EPUB file and device firmware. In-book covers are supported. The project documents Kindle library cover thumbnails for MOBI, not AZW3.

See the [Epub3-Kindle compatibility notes](https://github.com/cbz-tools/Epub3-Kindle#limitations) for details.

* * *

## 🌐 Metadata Search

Metadata lookup uses the German National Library first, followed by Open Library and Google Books. ISBNs are queried directly, so lookup does not depend only on Google's occasionally exhausted request quota (HTTP 429). Enter a title, author or ISBN in the search field. You can also edit title, author, ISBN, year and description yourself.

An internet connection is required for online lookup. The providers may limit requests or have no match for a particular book; manual editing remains available.

* * *

## 🔐 Local Data and Privacy

Book files and the library database stay in the library location you choose. Online metadata searches send the search text to the German National Library, Google Books or Open Library. The selected EPUB is converted and copied to the Kindle only when you use **Create MOBI and send to Kindle**.

The default library folder is Documents/Lesehafen. The selected path is saved in %APPDATA%/Lesehafen/settings.json.

* * *

## 🧰 Requirements

- Windows 11
- Windows PowerShell 5.1
- USB-connected Kindle recognized by Windows as a removable drive for direct transfer

No separate Calibre installation or PowerShell modules are required.

* * *

## 🚀 Start Lesehafen

1. Download or clone this repository, keeping the tools folder alongside Lesehafen.ps1.
2. Double-click Start-Lesehafen.bat, or run this command in PowerShell:

       powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\Lesehafen.ps1

3. On first start, Lesehafen creates Documents/Lesehafen. Choose another location with **Choose library location** if you prefer.

* * *

## 📁 Project Structure

    Lesehafen/
    ├── assets/logo/lesehafen-icon.png
    ├── tools/epub3-kindle.exe
    ├── Lesehafen.ps1
    ├── Start-Lesehafen.bat
    ├── README.md
    ├── README.de.md
    ├── THIRD_PARTY_NOTICES.md
    └── LICENSE

* * *

## 🧩 Technology

| Component | Technology |
|---|---|
| Language and interface | PowerShell 5.1, Windows Forms |
| Ebook conversion | Epub3-Kindle 0.5.4, bundled Windows x64 build |
| Metadata | DNB SRU, Google Books API, Open Library API |
| Platform | Windows 11 |
| License | MIT |

* * *

## 📌 Development Status

Lesehafen is an early prototype. The library management, metadata search and conversion workflow are being developed. Conversion results should be checked with your Kindle model and typical EPUB files.

* * *

## 📄 License

Lesehafen is released under the **MIT License**. See [LICENSE](https://github.com/wildcardcharacter/Lesehafen/blob/main/LICENSE) for the complete license text.

The included Epub3-Kindle converter is also MIT-licensed. Its license and third-party notices are included in the tools folder and summarized in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

* * *

## 🔗 Links

- 🌐 **Website:** [wildcardcharacter.github.io](https://wildcardcharacter.github.io)
- 💻 **GitHub:** [wildcardcharacter/Lesehafen](https://github.com/wildcardcharacter/Lesehafen)
- ☕ **Support:** [buymeacoffee.com/wildcardcharacter](https://buymeacoffee.com/wildcardcharacter)

* * *

### ⚓ Lesehafen

**Your books. Your shelves. Your Kindle.**

Made with ❤️ and PowerShell on Windows 11 🪟

© 2026 Markus
