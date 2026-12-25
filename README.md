# PDF Scanner

Scan documents to PDF in one tap, then edit, sign, merge, compress and organise them. Everything runs on the device: no account, no login, no watermark.

## Features
- **Document scanner**: ML Kit's scanner with automatic edge detection, filters and multi-page scans into one PDF.
- **Image to PDF**: turn gallery photos or image files into a PDF.
- **Edit PDF**: reorder, rotate, duplicate and delete pages; sign, annotate, add watermarks and page numbers, with live previews.
- **PDF tools**: merge, split, extract pages and compress with a size estimate; PDF to text with on-device OCR in five writing systems.
- **Protect**: add or remove a password.
- **Organise**: categories, search, sorting and favourites; share as PDF or images, print or save to the device.
- **Viewer**: built-in PDF reader with smooth, sharp pinch and double-tap zoom.
- **Polish**: light and dark themes, landscape layouts, haptic feedback and 8 languages.

## Live Demo

Get the app from Google Play: [https://play.google.com/store/apps/details?id=com.elite.scanner](https://play.google.com/store/apps/details?id=com.elite.scanner)

## Technology Stack

- **Kotlin** and **Jetpack Compose** – native UI with Material 3, custom motion and animations
- **MVI + Clean Architecture** – data, domain and presentation layers
- **Navigation 3** – type-safe destinations with back-stack ownership
- **Koin** – dependency injection
- **Coroutines and Flow** – background file work and reactive state
- **PdfBox-Android** – editing, merging, splitting, compressing and rendering PDFs
- **ML Kit** – document scanner and on-device text recognition
- **Jetpack DataStore** – user preferences
- **Firebase** – Analytics, Crashlytics and Cloud Messaging
- **Testing** – Robolectric, Roborazzi screenshot tests and Kover coverage checks

## Screenshots

<table>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_01.webp" width="250" alt="Scan, sign and share PDFs: the scanner over the PDF tools"/></td>
    <td align="center"><img src="assets/play-store/screenshot_02.webp" width="250" alt="Every PDF tool in one app"/></td>
    <td align="center"><img src="assets/play-store/screenshot_03.webp" width="250" alt="Sign PDFs in seconds"/></td>
    <td align="center"><img src="assets/play-store/screenshot_04.webp" width="250" alt="Scan to PDF in one tap with automatic edge detection"/></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/play-store/screenshot_05.webp" width="250" alt="Merge PDFs in the order you choose"/></td>
    <td align="center"><img src="assets/play-store/screenshot_06.webp" width="250" alt="Compress PDFs with a live size preview"/></td>
    <td align="center"><img src="assets/play-store/screenshot_07.webp" width="250" alt="Lock private documents with a password"/></td>
  </tr>
</table>
