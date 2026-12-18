# Princeton Syllabus Studio

A stateless, fully browser-local schedule editor. No backend, database, analytics, accounts within the app, or persistent browser storage.

## Use
Open the GitHub Pages site, or double-click `dist/Princeton_Syllabus_Generator.html` in a browser. It contains all code and images and works offline. The example, including the supplied reference logo and events, resets on refresh. Start blank to create a new schedule. Upload a PNG logo, set dates, add/edit/duplicate/delete or reorder events, and choose a download format. Use the visibility checkbox to omit an event. Optional manually downloaded JSON is the only way to restore your work after closing.

- PDF downloads directly as a high-resolution image-based letter PDF; use Print / Save PDF for browser-native selectable text.
- HTML is a static self-contained report, not the editor.
- PNG is 2550×3300 pixels per page; multiple pages download as a ZIP.
- ZIP contains PDF, HTML and PNG files.
- The report uses the supplied PDF's coordinates, #EF7724 orange, and partial embedded Graduate and Arimo faces with fallback characters; upload full official fonts for exact character coverage. Font files uploaded by users are embedded into manually generated HTML and JSON; ensure you have permission to distribute them.

## Source and build
`node build.mjs` assembles HTML, CSS and vanilla JS into one self-contained web app. No package install or network required. Static site root is `dist`. Original PDF is not published; only its reference sample logo and partial fonts are used from the supplied document.

## Verification
Run `node --check src/app.js` and `node build.mjs`. Browser functional checks: date controls, CRUD, overflow, logo upload, direct downloads, print and refresh. Compare sample report to the supplied reference. Desktop browsers with Canvas, File, Blob, FontFace, and Dialog support are recommended.

Browser QA completed in Chromium: example loaded with 8 events on one page; duplicate and add created two pages; ZIP downloaded; ZIP CRC verified, PDF parsed and rendered at Letter size, PNG dimensions verified. The direct PDF intentionally contains 300-DPI page images. Browser Print / Save PDF is the selectable-text option. Full Safari/Edge and physical-printer testing were not performed.
