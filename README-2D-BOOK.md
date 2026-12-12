# The Hidden Library — 1st Year (2D rebuild)

This branch contains the clean 2D book-first rebuild. The previous prototype remains untouched on `rebuild/hidden-library-world`.

## Run locally
Open `index.html` in a modern browser. IndexedDB is used for autosaving the book text and uploaded media on that browser/device.

## Add the original full-cover artwork
The book front is intentionally styled to use the original artwork at:

`assets/1st-year-cover.png`

Create the `assets` folder and place the exact original painting there with that filename. Do not crop, redraw, or add a title over the painting. The CSS uses `center/cover` so the image fills the entire front board; if the original image needs a different crop, adjust only `background-position`, not the source artwork.

The artwork is in the user's ChatGPT Library as **Enchanted Library Heartbound Book.png**. It has not yet been copied into this GitHub branch, so the current cover surface is a placeholder until that exact file is added.

## Current first milestone
- Five empty chapters, with editable chapter names (double-click a chapter tab).
- Editable left and right page headings and writing.
- Add images and videos to either page.
- Add a direct audio-file URL per chapter; the audio player appears when a chapter has a song URL.
- Add more spreads, turn pages with arrows, keyboard, page-edge clicks, or horizontal swipe.
- IndexedDB autosave and JSON export/import backup.
- Reduced-motion support.

The real-world daylight/weather window, wider room navigation, and polished final anime background are intentionally not part of this first book-focused milestone.
