# Order Sheet Converter

Upload any brand's order sheet (XLSX / XLS / CSV). It auto-detects the header row,
maps columns into the Maison template, and downloads a clean CSV.

**Template columns:** Error, Product, Barcode, Description, Qty, Unit, Unit Price, Disc %, Color, Size

Fully client-side (SheetJS). No backend, no data leaves the browser. Just `index.html`.
