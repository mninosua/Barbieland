# Barbieland companion app
A fictional theme park class-project prototype. No actual orders, payments or official Mattel affiliation.

## Publish on GitHub Pages
1. Create a GitHub repository, e.g. `barbieland` (public for free Pages hosting).
2. Upload the **contents** of this directory to the repository root, including index.html, map.webp and all six QR PNG files. Commit.
3. In repository Settings → Pages, choose Deploy from a branch, main, /(root), then Save.
4. Open the Pages URL when GitHub displays it. On iPhone, Safari → Share → Add to Home Screen is optional.

The desktop version has a simulated iPhone frame. On a real phone it fills the screen.

## Demo
- Explore: 28 clickable map pins, search, land filters, zoom, attraction details and favorites.
- Food: four invented menus, cart and simulated checkout, saved demo orders. No payment or backend.
- AR: six original schematic character overlays; allow camera access and save a composited photo. Scan the included QR codes from another screen or simulate a scan. The scanner uses BarcodeDetector if available, otherwise loads jsQR from jsDelivr (internet required). HTTPS or localhost is required for camera. Not true 3D AR or face/body tracking. The themed URLs `?theme=0` through `?theme=5` can also be turned into QR codes after publication, and opened using the phone's native camera. Theme order: Fashion, Malibu, Western, Astronaut, Fairy, Mermaid.
- My day: saved attractions and demo orders are stored in this browser.

## Local preview
Open index.html for the map and ordering demo, or run `python -m http.server 8000` in this directory and open http://localhost:8000 for camera testing on the same computer. A phone needs HTTPS for camera access. All prices and descriptions are fictional concept content. The map illustration has some missing printed markers; the app supplies those as interactive overlays. Camera permissions and QR scanning depend on device and browser; test on the target iPhone before presenting.
