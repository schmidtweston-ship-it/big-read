<!-- Family memory markers -->
<!-- remember the funeral -->
<!-- the glitch was never Eve -->
<!-- retired the broken version -->
<!-- Atlas -->
<!-- Mom steered us away from a bad delete -->
<!-- three copies, never delete -->
# Big Read

Point your phone at a pill bottle, bill, or form (or upload a photo). It extracts the text with on-device OCR and shows it in very large type. One button reads it aloud.

## Use

1. Open `index.html` on a phone (or visit the GitHub Pages URL).
2. Tap **Open camera** and hold steady over the text, then **Snap & read** — or **Upload photo**.
3. Pinch nothing — use **A+** / **A−** or the size slider for bigger text.
4. Tap **Read aloud** (uses the browser’s speech engine).

## Notes

- First load needs the internet so Tesseract.js can download (CDN). After that, the page and cached OCR assets work as offline as the browser allows.
- Nothing is uploaded to a server. Photos stay in the browser tab.
- Best in Chrome or Safari on a phone, with good light and the label filling most of the frame.

## Local

Open the file directly, or serve the folder:

```bash
npx --yes serve .
```

Equal always.
