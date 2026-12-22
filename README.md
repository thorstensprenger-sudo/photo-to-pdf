# Photo to PDF

Turns JPG and PNG images into a PDF, entirely in the browser.

Open `index.html` in a browser. There is no build step, server or external dependency, and it works offline.

## Settings

- Paper: A4, A3, A5, Letter or matched to the image
- Orientation: automatic, portrait or landscape
- Margin, and fit or fill
- Quality: original (lossless), high, medium, small, or custom resolution and JPEG quality
- Several images become one PDF, with one page per image. Pages can be reordered and rotated.

## Privacy

Images are never uploaded. A Content Security Policy in the page blocks network connections. EXIF data such as location and camera model is left out of the PDF.

## Font

Outfit is embedded in the page under the SIL Open Font License 1.1. See `OUTFIT-FONT-LICENSE.txt`.
