# King Arthur Shall Come Again

An interactive web story-map built from **Julie Ricks'** B.A. Honors thesis,
*King Arthur Shall Come Again: Geography, Religion, and Education in Arthurian
Tradition* (Department of English, The University of Texas at Austin, May 2020;
supervised by Professor Daniel Birkholz).

It journeys through the real places where the Arthurian legend stepped out of the
page and into the English landscape — Glastonbury, Stonehenge, and the Isle of
Avalon — using Julie's own words, an interactive map, and her original classroom
teaching materials.

## Viewing it

Open `index.html` in any modern web browser. Everything is self-contained; no
build step or server is required.

## How it's built

- A single `index.html` with native CSS and vanilla JavaScript (no frameworks, no
  build tooling).
- Scroll-driven reveals via `IntersectionObserver`; a 3D, tilt-on-pointer relief
  map with markers placed at each site's true latitude and longitude.
- Respects `prefers-reduced-motion`.

## Credits

All quoted passages are Julie's own words, or sources cited within her thesis. The
lesson slides are her original teaching materials.

Location photographs are from Wikimedia Commons under their respective Creative
Commons licenses:

- Glastonbury Tor at dawn, and the Somerset Levels in mist — Neil Owen, CC BY-SA 2.0
- Glastonbury Tor and St Michael's Tower — Marley Sexton, CC0
- Summer solstice sunrise, Stonehenge — Andrew Dunn, CC BY-SA 2.0
- View from Tintagel Castle, Cornwall — Terragio67, CC BY-SA 4.0
- Relief map of England — Nilfanion, CC BY-SA 3.0
