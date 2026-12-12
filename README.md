# The Hidden Library — Us CORE

This branch is the rebuilt visual foundation for the anniversary library.

## Preview locally
1. Download this branch as a ZIP.
2. Extract the ZIP without moving the `assets` folder away from `index.html`.
3. Open `index.html` in a modern browser (Edge or Chrome).
4. Choose Forest, Beach, or Mountains to begin.

## Current foundation
- Three arched landscape portals.
- A short arrival sequence and hidden cottage exterior.
- Romantic garden arch and cottage entrance.
- Cottage-library interior with arched living window, shelves, fireplace, sofa and warm timber details.
- Spiral staircase / attic scene with central skylight and empty writing desk.
- 75-slot bookshelf; Year 1 uses the supplied artwork at `assets/year-1-cover.jpg`.
- Five chapter tabs and the existing section labels.
- Blank two-page spreads, in-browser editing, photo/video insertion, chapter song and library soundtrack fields.
- IndexedDB-based local saving and JSON backup import/export.
- Empty shelf message: “We yet have to write it, my love. ♥”
- The selected Year 1 book can travel from the attic bookshelf to the attic desk before opening.

## Important limits in this milestone
- This is a local-first prototype. Edits stay in the browser/device where they are made; there is no account login or cloud sync yet.
- Audio playback needs a direct audio file URL supported by the browser. A normal Spotify/YouTube page URL is not a direct audio file.
- Browser storage has limits, especially for large videos. Keep backups.
- Live location-based daylight/weather, seasonal changes, and final visual polish/performance testing are still to be added.
- The environment and cottage are currently drawn with CSS artwork, not final photographic/3D scene assets.

The branch is intentionally separate from `main` until the user has previewed and tested it.


## First proper 3D room study

Open `library-3d.html` for the standalone Three.js room experiment.

### Run it
Because this page uses JavaScript modules, do not open it by double-clicking the HTML file (the `file://` protocol blocks module imports in many browsers).

From the extracted project folder, run one of these:

- **Python:** open a terminal in the folder and run `python -m http.server 8000`, then visit `http://localhost:8000/library-3d.html`.
- **VS Code:** use the Live Server extension and open `library-3d.html`.

An internet connection is required to load Three.js from jsDelivr.

### Controls
- Drag mouse / touch to orbit and look around.
- Scroll or pinch to move closer / farther.
- WASD or arrow keys to walk.
- Return to view resets the camera.
- Evening light switches the lighting mood.
- Full screen expands the room.

This is the first 3D room study, built from procedural geometry rather than uploaded scene images. It is not yet the final room: detailed spiral staircase, accurate arched architecture, richer furniture models, environmental window system, collision boundaries, mobile performance tuning, and integration with the book/shelf experience remain future work.
