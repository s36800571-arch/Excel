# Excel Web — Frontend Spreadsheet Starter

A browser-based spreadsheet application with an Excel-inspired interface. It requires no backend or account.

## Run it
1. Unzip the download.
2. Open `index.html` in Chrome, Safari, or Edge.
3. For Excel `.xlsx` import/export, keep an internet connection so the SheetJS library can load from its CDN.

You can also run a local static server from this folder:
- macOS: open Terminal in this folder and run `python3 -m http.server 8000`
- Visit `http://localhost:8000`

## Included
- Excel-inspired title bar, tabs, ribbon, formula bar, grid and worksheet tabs
- Cell editing, basic formatting, zoom, multiple worksheets
- Basic formulas: SUM, AVERAGE, MIN, MAX, COUNT, COUNTA and arithmetic expressions
- Browser autosave with localStorage
- XLSX import/export and CSV export (SheetJS loaded from CDN)
- Simple chart preview

## Notes
This is a functional starter application, not a complete Microsoft Excel replacement. It does not yet implement full Excel compatibility, robust multi-cell selection, full formula coverage, pivot tables, advanced charts, collaboration, macros, or cloud sync. Browser storage is local to the browser/device. Exported `.xlsx` files may not preserve every formatting detail.
