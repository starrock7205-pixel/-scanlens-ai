# Scanlens

A keyless, static product-label scanner hosted on GitHub Pages. Ingredient analysis runs in your browser; barcode lookups use the public Open Food Facts API. Scan history is stored locally in your browser.

## Features

- Read retail barcodes with the native `BarcodeDetector` API or an `html5-qrcode` browser fallback.
- Capture or upload JPG, PNG, or WebP label photos. Barcode decoding runs before local, grayscale-and-contrast-enhanced Tesseract.js OCR.
- Reject general photos unless a real supported retail barcode is decoded or OCR recognizes at least two product-label terms.
- Show the exact decoded barcode when Open Food Facts has no match or cannot be reached; no product grade is generated for an unknown barcode.
- Show OCR text and highlight recognized ingredient, nutrition, and allergen terms alongside the local analysis.
- Analyze ingredient lists and optional nutrition facts locally for common additives, high sugar or sodium, saturated fats, and allergen terms.
- Try the packaged masala noodles, cola, and whole rolled oats samples without camera access.
- Reopen or clear recent scans saved in local storage.

The ingredient and nutrition checks are simplified comparisons, not medical advice. Confirm ingredients and allergen information on the package.

## Deploy

The `Deploy static site to GitHub Pages` workflow publishes `index.html` from the `main` branch. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. No API keys, build step, or Jekyll are required.
