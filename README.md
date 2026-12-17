# bearing_capture
Webapp for exporting location and bearing to mapping applications.

Shows your GPS position and compass bearing, draws a line from your spot along
the bearing the phone points (2 mi by default), and exports it as GPX to onX,
Gaia, CalTopo and other map apps through the iPhone share sheet. Works offline
once it's added to the Home Screen.

Live: https://alexhunts1985.github.io/bearing_capture/

## Files
- `index.html`: the whole app (GPS, compass, line math, GPX export, calibration)
- `sw.js`: offline cache. **Bump `VERSION` whenever any file changes.**
- `manifest.webmanifest`, `icon-180.png`, `icon-512.png`: Home Screen app

## Setup
1. Push to GitHub.
2. Repo Settings → Pages → Source: Deploy from a branch → `main` / root → Save.
3. On the iPhone, in Safari, open the link → Share → Add to Home Screen.
4. Open it from the icon → Start → allow Location and Motion & Orientation.
5. Open it once with signal before each trip so the offline copy is fresh.

## Use
- Hold the phone flat with the top edge pointed at the target → **Shoot bearing**
  (it averages the compass for about 2 s).
- **Export last / Export all** → share to onX (the phone app imports GPX only).
- Settings → Calibrate: enter the lat, lon of a visible landmark, aim at it, and tap
  Calibrate. This sets the compass correction so bearings are true north.

Build notes: 00_AlexOS/builds/bearing_capture/build_notes.md
