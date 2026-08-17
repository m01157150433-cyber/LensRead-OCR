# LensRead — OCR Camera & Image Recognition

**LensRead** is a browser-based English OCR tool. Capture text with your camera or upload an image, then copy it or hear it read aloud.

---

## Features

- **Live camera OCR** — scans about every 5 seconds
- **Image upload** — click or drag-and-drop (JPG, PNG, WEBP)
- **English text recognition** via [Tesseract.js](https://tesseract.projectnaptha.com/)
- **Read aloud** using the browser’s speech synthesis
- **Copy / Clear** tools for recognized text
- Progress status and on-screen feedback

---

## Requirements

- A modern browser (Chrome, Edge, or Firefox recommended)
- Camera access (for live recognition)
- Local server or HTTPS for camera (e.g. XAMPP / Apache)
- Internet connection (loads Tesseract.js and fonts from CDN)

---

## Quick start

### Option A — XAMPP (local)

1. Place this project in your web root, e.g. `C:\xampp\htdocs\OCR`
2. Start **Apache** in XAMPP
3. Open in your browser:

   ```
   http://localhost/OCR/
   ```

   or

   ```
   http://localhost/OCR/ocr-camera-upload.html
   ```

### Option B — Open the HTML file

You can open `ocr-camera-upload.html` directly.  
**Note:** Camera access may be blocked on `file://`. Prefer a local server (Option A).

---

## User guide

### 1. Recognize with the camera

1. Open LensRead in your browser.
2. Click **Start camera**.
3. Allow camera permission when prompted.
4. Point the camera at clear, well-lit English text.
5. Wait for recognition (progress bar appears).
6. Results show on the right; text may be read aloud automatically.
7. Click **Stop** when finished.

### 2. Recognize from an uploaded image

1. Drag an image onto the drop zone, or click it to browse.
2. Choose a JPG, PNG, or WEBP file.
3. Recognition runs once for that image.
4. Review the text in **Recognized text**.

### 3. Work with results

| Action        | What it does                          |
|---------------|----------------------------------------|
| **Read aloud** | Speaks the recognized English text    |
| **Copy**       | Copies text to the clipboard          |
| **Clear**      | Clears results and the image preview  |

---

## Tips for better accuracy

- Use sharp, high-contrast text
- Avoid blur, glare, and heavy shadows
- Keep the page flat and fill the frame with the text
- Prefer printed English text over handwriting
- For camera mode, hold steady until a scan completes

---

## Project structure

```
OCR/
├── index.php                 # Redirects to the app (preferred on Apache)
├── index.html                # Redirects to the app (static fallback)
├── ocr-camera-upload.html    # Main LensRead application
└── README.md                 # This user manual
```

---

## How it works

1. The page captures a camera frame or loads an uploaded image.
2. [Tesseract.js](https://github.com/naptha/tesseract.js) runs English OCR in the browser.
3. Recognized text is shown in the results panel.
4. Optional speech uses the Web Speech API (`en-US`).

No server-side OCR is required — recognition runs in the browser.

---

## Privacy

- Images are processed **in your browser**.
- Nothing is uploaded to a custom backend by this app.
- Tesseract language data is loaded from the CDN as needed.

---

## Troubleshooting

| Problem | What to try |
|---------|-------------|
| Camera does not start | Allow camera permission; use `http://localhost` (not `file://`) |
| “Camera blocked” | Check browser site settings for camera access |
| Poor recognition | Improve lighting, focus, and contrast; use a clearer image |
| No speech | Check system volume; ensure the browser allows speech synthesis |
| Page does not open via `/OCR/` | Confirm Apache is running and files are under `htdocs/OCR` |

---

## License

This project is provided as-is for personal and educational use.
