# Rathinam Global Explorer 3D

A campus-first virtual exploration and global map web app, developed for **IT HAPPENS @ RAALE #19 — Rathinam Campus Tour 3D**.

## Problem and purpose
New students, parents and visitors may find it difficult to understand campus layouts and locate facilities before arriving. This prototype provides a searchable campus guide, an interactive virtual walking demonstration, and access to real map services. Its global mode extends exploration to places worldwide.

## Features
- Rathinam campus directory with location details and category filters.
- Interactive illustrative 3D campus, virtual walking, selected-landmark navigation and guided campus tour.
- Global place search, map/satellite previews, saved places and guided world tour.
- External Google Maps directions and Google Earth links.
- Campus QR navigation: paste a campus QR URL or scan a QR code on compatible browsers.
- Optional Google Maps Platform integration for supported 3D imagery and Street View, using the user's own authorized browser API key.
- Responsive web interface for desktop and mobile.

## How to use
### Laptop (Windows/macOS)
1. Download the repository as a ZIP and extract it.
2. Open `index.html` in a modern browser (Chrome recommended).
3. Choose **Rathinam Campus** > **3D Walk demo** to explore the illustrative campus. Select a facility and press **Walk to this place**. Use on-screen arrows or keyboard controls to walk; drag to look around.
4. Use **Campus tour** to visit curated stops with Next and Previous.
5. Choose **Explore world**, enter a place name, and select Search. Use the map/satellite controls or open Google Maps for real directions.
6. For the campus QR feature, select **Scan campus QR**, paste an official campus QR URL (for example, `https://map.rathinam.in/?loc=TEMPLE`), or use a compatible browser's camera/photo scanner.

### Mobile (Android/iPhone)
Use a deployed HTTPS website link in Chrome or Safari for the best experience. Touch controls support virtual walking and exploration. Do not open the HTML attachment inside WhatsApp's document preview: it may block Google Maps and external links (`ERR_BLOCKED_BY_CSP`). Camera scanning requires browser support and a secure context; use your phone's ordinary QR scanner and paste the link if necessary.

### Deploy with GitHub Pages
If permitted by the repository owner and the hackathon's visibility rules, host this static app on GitHub Pages. Upload `index.html` and this README at the repository root. In Settings > Pages, select Deploy from a branch, then the appropriate branch (usually `main`) and `/ (root)`, and save. Share the actual URL shown by GitHub after deployment completes. Private repository Pages availability depends on the account plan. Do not make a private repository public without permission.

## Technology and architecture
- HTML, CSS and JavaScript in a self-contained `index.html`.
- Procedural campus visualization, location metadata and demo waypoint routing embedded in the page.
- Google Maps/Earth external services for geographic exploration, with optional Google Maps JavaScript API integration.
- No backend, npm install or Python runtime is required for the basic app.

## Benefits
- Helps prospective students and parents familiarize themselves with campus facilities.
- Supports visitor orientation, guided exploration and access to real map directions.
- Demonstrates QR-based location selection and a mobile-friendly wayfinding workflow.
- Extends the campus concept into a worldwide place explorer.

## Data sources and limitations
- Hackathon reference: https://rathinam-campus-tour.vercel.app/
- Campus official website: https://rtc.ac.in/ and https://rtc.ac.in/learning-spaces/ (facility descriptions where available in the app).
- Official QR map example supplied in the project: https://map.rathinam.in/?loc=TEMPLE
- Maps and imagery are provided by Google services, subject to their terms and regional coverage.
- The campus 3D scene is a conceptual demo, not a verified survey or photorealistic reconstruction. Do not use its simulated paths for real-world directions. Building-level coordinates and appearances are not verified.
- Official campus map/360-degree viewers may be inaccessible. Real 3D imagery and embedded Street View require supported coverage and the appropriate Google Maps API setup; billing may apply. No API keys are included.
- Basic local demo can run offline; global maps and external services need internet. Browser security policies may block embedded previews.
- Public deployment and real-device testing are not verified in this package. The WhatsApp preview issue is known; hosting on HTTPS avoids that specific preview environment but does not guarantee map service availability.

## Demo checklist
- Open the campus overview and test rotate/zoom/walking controls.
- Search a landmark and navigate to it in the demo.
- Complete the guided campus tour.
- Paste the Temple QR URL and check location selection.
- Search a global destination and open real directions.
- Test the deployed link on desktop and mobile, including Google Maps fallback.

## Team contributions
Add the actual team member names and their contributions before submission. No individual contributions have been assumed.
