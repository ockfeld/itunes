# ockfeld // iTunes Library Archive (170 Pages)

A lightweight, retro-styled interactive flipbook viewer for browsing a 1,020-album, 170-page iTunes Library PDF archive directly in the browser across desktop and mobile viewports.

## Project Structure

```text
├── index.html            # Flipbook viewer, responsive styling, and navigation logic
├── MS-Gothic.woff2       # Self-hosted MS Gothic web font
├── library_part1.pdf     # Archive Part 1
├── library_part2.pdf     # Archive Part 2
├── library_part3.pdf     # Archive Part 3
└── favicon.ico           # Browser tab icon
```

## Overview

* **Multi-Part PDF Stitching:** Seamlessly loads and maps `library_part1.pdf`, `library_part2.pdf`, and `library_part3.pdf` into a single continuous 170-page flipbook using **PDF.js** and **StPageFlip**.
* **On-Demand Page Rendering:** Renders only nearby pages around the active spread for fast initial load times and low memory usage.
* **Responsive Mobile Scaling:** Adapts the flipbook stage, single-page/spread layout, and header/index controls to narrow viewports and dynamic mobile browser bars (`dvh` / `svh` and `viewport-fit=cover`) without clipping pages or overflowing horizontally.
* **Alphabetical & Direct Navigation:** Jump instantly via the A–Z / `RU/JP/KR` / `0-9` index bar, page number input, arrow keys, swipe/tap gestures, or page-corner clicks.
* **Scramble Toggle:** Switch between standard sequential browsing and a randomized scramble mode to shuffle page/album order on the fly while preserving flipbook navigation and zoom behavior.
* **Scrollbar-Free Zoom & Pan:** Supports zooming from `70%` to `175%` with pointer/touch drag panning when zoomed in past `100%`, keeping native scrollbars hidden across all viewports while preventing accidental browser page-level bounce or double-tap zoom conflicts.
* **Self-Hosted MS Gothic Typography:** Preloads and renders the interface in `MS-Gothic.woff2` (`font-display: block`) for consistent bitmap-style rendering across desktop and mobile platforms.
* **Direct PDF Downloads:** Header buttons allow downloading each individual PDF volume (`PDF PT.1`, `PDF PT.2`, `PDF PT.3`).

## Mobile Scaling Notes

* **Viewport & Safe Areas:** Uses responsive viewport sizing (`width=device-width, initial-scale=1.0, viewport-fit=cover`) and dynamic viewport height units (`100dvh`) so mobile address bars do not cut off the index bar or bottom controls.
* **Spread & Aspect Ratio Fit:** Calculates flipbook dimensions dynamically from the available container width and height so wide spreads scale down cleanly on portrait screens or switch gracefully to compact dimensions without horizontal scrollbars.
* **Touch Pan vs. Page Turn:** Uses `touch-action: none` on the interactive zoom/pan canvas when zoomed above `100%` so single-finger drags pan across album pages smoothly instead of triggering browser scroll or premature page turns.
* **Canvas Resolution Cap:** Scales PDF.js render DPI relative to `window.devicePixelRatio` (clamped for mobile memory safety) to keep small album text legible on high-DPI screens without exhausting mobile GPU/RAM limits.

## License

© 2026 Också Stewart (`ockfeld`). All rights reserved.