# F1 Birthday Race Game

A retro-modern 3D racing experience built with Three.js featuring checkpoint banners displaying custom images for birthday celebrations.

## Current Status

**Phase 1: Track Creation** ✅ COMPLETED
- Scene setup with camera, lights, and renderer
- Racing track with smooth curves using CatmullRomCurve3
- Dark gray track surface with white center line
- Red/white striped barriers (kerbs) along track edges
- Green grass environment with trees
- Sky with fog for depth perception

## How to Run

Since the project loads images, you need to run it through a local server:

### Option 1: Python
```bash
cd f1-birthday-game
python -m http.server 8000
```
Then open http://localhost:8000

### Option 2: Node.js
```bash
cd f1-birthday-game
npx serve
```
Then open the provided URL

### Option 3: VS Code Live Server
Right-click on `index.html` and select "Open with Live Server"

## Project Structure

```
f1-birthday-game/
├── index.html          # Main game file (all-in-one)
├── README.md           # This file
└── images/             # Banner images (to be added in Phase 3)
    ├── 01_left.jpg
    ├── 01_right.jpg
    └── ... (20 images total)
```

## Next Phases

- **Phase 2**: Car creation and controls
- **Phase 3**: Banners and checkpoint images
- **Phase 4**: Polish and effects

## Tech Stack

- Three.js r128 (via CDN)
- Vanilla JavaScript
- HTML5 + CSS3
