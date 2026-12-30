<p align="center">
  <img src="logo.png" alt="Xboard Studio Logo" width="128" height="128" />
</p>

<h1 align="center">Xboard Studio • Social Video Recorder (v16)</h1>

<p align="center">
  A zero-backend, installable PWA interactive whiteboard and social video lesson recorder built for educators, creators, and online teachers. Designed for mobile landscape screens and desktop browsers, it runs 100% client-side on <strong>GitHub Pages</strong> over HTTPS.
</p>

---

## Deployment Package Contents

| File | Purpose |
| :--- | :--- |
| `index.html` | Main Xboard Studio application (v16) |
| `logo.png` | 512×512 high-DPI app icon and default watermark logo |
| `logo.svg` | Scalable vector version of the Xboard Studio logo |
| `icon-192.png` | 192×192 Progressive Web App (PWA) home screen icon |
| `apple-touch-icon.png` | 180×180 iOS Safari home screen icon |
| `favicon.ico` | Multi-size browser tab favicon (`16×16`, `32×32`, `48×48`) |
| `manifest.json` | Web App Manifest for fullscreen landscape installation |
| `sw.js` | Offline-first Service Worker for instant offline launch |
| `.nojekyll` | Bypasses Jekyll build processing on GitHub Pages |
| `README.md` | Project documentation and deployment guide |

---

## Key Features

### Smooth Drawing & Annotation Engine
- **Fluid Handwriting & Curves:** Combines coalesced pointer events, velocity-adaptive stabilization, and Catmull-Rom cubic Bezier splines for jitter-free writing at any speed.
- **Complete Toolset:**
  - **Pen:** Default `16 px` high-contrast red ink (customizable color palette and stroke width `2–48 px`).
  - **Highlighter:** Non-overlapping translucent ink layer.
  - **Shapes:** Box, Circle, Arrow, Line, and Triangle—automatically synced to your active pen color and stroke size.
  - **Eraser & Laser Pointer:** Smooth pixel erasing and a live red laser dot for presentations.
  - **Image Select & Transform:** Insert images onto any slide, drag to reposition, or pull the corner handle to resize.
- **Floating Quick Tools:** Minimal, draggable vertical quick-access pill with instant **Pen**, **Box Shape**, **Delete All Drawings**, and **Start/Stop Recording** buttons.

### Offline Document, Slide & PDF Importing
- **PDF Import:** Multi-page PDF documents rendered locally via `PDF.js` onto individual whiteboard slides.
- **Word & Text Documents (`.docx`, `.txt`, `.md`, `.rtf`, `.html`):** Built-in client-side ZIP/XML parser renders clean, large-print pages with automatic pagination.
- **Presentation Decks (`.pptx`):** Extracts slide headings, bullet points, and embedded images directly onto whiteboard pages.
- **Page Management:** Insert blank pages in the middle or at the end, switch between **Blank**, **Grid**, and **Lined** backgrounds, and toggle the compact slide thumbnail sidebar.

### Touch Gestures & Pinch-to-Zoom
- **Canvas Pinch-to-Zoom (`1.0×` – `5.0×`) & Two-Finger Pan:** Zoom into dense PDFs or diagrams to write fine annotations, with automatic stray-stroke cancellation when a second finger touches the screen.
- **One-Tap Zoom Reset:** A compact `1.0× ↺` pill appears whenever zoomed in (and resets automatically on page turns).
- **Quick Margin Page Turning:** Single-tap the left or right blank margin beside the document to flip to the previous or next page.
- **Forced Landscape & Fullscreen Mode:** One-tap landscape lock and collapsible top menu bar to maximize the writing stage on phones.

### Social Video Recording & Studio Overlays
- **Platform Aspect Ratio Templates:**
  - **YouTube:** `16:9` Widescreen, `9:16` Shorts
  - **Instagram:** `9:16` Reels/Story, `4:5` Feed Portrait, `1:1` Square
  - **Facebook:** `16:9` Video, `4:5` Portrait, `9:16` Reels, `1:1` Square
- **Screen Wake Lock During Recording:** Automatically prevents your phone or tablet display from dimming or locking while recording is active.
- **Video Quality & Pause/Resume:** Record in **2K (1440p)**, **1080p**, **720p**, or **480p** at **24 / 30 / 60 fps** with **Pause / Resume** support from either the top bar or the vertical floating recording pill.
- **Authentic Container Export & Preview:** Records directly to the browser's supported native format (**MP4 H.264** or **WebM VP9/VP8**) and opens an instant preview modal with file size readout, **Save**, and **Delete** options.
- **Draggable & Resizable Face Camera:** Circular or rectangular live facecam overlay with front/back camera switching (`🔄`), pinch/edge resizing, and optional `2×` watermark logo size lock.
- **Watermark & Timer Overlays:** Add a custom channel text badge and/or picture logo, plus a draggable countdown/stopwatch timer that burns directly into the recorded video.

### Raw Voice & Audio Pipeline
- **Microphone Selection:** Switch between **Phone Mic**, **External Mic** (wired headset, USB, or Bluetooth), or **Mute**.
- **Raw Voice Default:** Captures clean, unprocessed hardware microphone audio by default (`128 kbps`), with optional **Voice Clarity** (`100 Hz` high-pass + vocal presence EQ), **Room Rumble Cut** (`140 Hz` high-pass), adjustable gain (`50%–200%`), and a live mic level meter.

### Auto-Save & Session Recovery
- **Automatic Persistence (`IndexedDB`):** Automatically saves all slides, ink strokes, undo/redo history, imported documents/images, and studio settings locally in the browser as you work or switch apps.
- **Instant Recovery:** Reopening or refreshing the page restores your previous session automatically. Manual **Save Now** and **New Session** controls are available under **File**.

---

## Deploying on GitHub Pages

1. **Unzip the Package:** Extract `xboard-studio-v16-deploy.zip` on your computer or phone.
2. **Create a Repository:** Create a new repository on GitHub (e.g., `xboard-studio`).
3. **Upload All Extracted Files:** Upload all files (`index.html`, `logo.png`, `logo.svg`, `icon-192.png`, `apple-touch-icon.png`, `favicon.ico`, `manifest.json`, `sw.js`, `.nojekyll`, and `README.md`) to the root of your repository.
4. **Enable GitHub Pages:**
   - Open your repository **Settings → Pages**.
   - Under **Build and deployment → Source**, select **Deploy from a branch**.
   - Choose the `main` branch and `/ (root)` folder, then click **Save**.
5. **Open Your Live App:** After ~1 minute, your whiteboard studio will be live at `https://<your-username>.github.io/<repo-name>/` over **HTTPS** (required by mobile browsers for camera and microphone permissions).

---

## Running Locally

Because browsers restrict `getUserMedia` (camera and microphone) on `file://` URLs, serve the folder over `http://localhost` when testing locally:

- **Desktop (Python):**
  ```bash
  python -m http.server 8080
  ```
  Open `http://localhost:8080` in Chrome or Edge.
- **Android:** Point a local server app (such as *Simple HTTP Server*) to the extracted folder and open `http://localhost:<port>` in Chrome.

---

## Privacy & Architecture

- **100% Client-Side:** Built with vanilla HTML5 Canvas, CSS3, Web Audio API, `MediaRecorder`, `IndexedDB`, Service Worker, and `PDF.js` (loaded via CDN).
- **Zero Data Collection:** No backend server is used—your PDFs, documents, voice recordings, and camera feed never leave your device.
