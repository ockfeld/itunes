# ockfeld // iTunes Library Archive (171 Pages)

A lightweight, retro-styled interactive flipbook viewer for browsing a 1,024-album, 171-page iTunes Library PDF archive directly in the browser.

## Features

* **Multi-Part PDF Stitching:** Seamlessly loads and maps `library_part1.pdf`, `library_part2.pdf`, and `library_part3.pdf` into a single continuous 171-page flipbook using **PDF.js** and **StPageFlip**.
* **On-Demand Page Rendering:** Renders only nearby pages around the active spread for fast initial load times and low memory usage.
* **Alphabetical & Direct Navigation:** Jump instantly via the A–Z / `RU/JP/KR` / `0-9` index bar, page number input, arrow keys, or page-corner clicks.
* **Scrollbar-Free Zoom & Pan:** Supports zooming from `70%` to `175%` with click-and-drag panning when zoomed in past `100%`, keeping native scrollbars hidden across all viewports.
* **Self-Hosted MS Gothic Typography:** Preloads and renders the interface in `MS-Gothic.woff2` (`font-display: block`) for consistent bitmap-style rendering across platforms.
* **Direct PDF Downloads:** Header buttons allow downloading each individual PDF volume (`PDF PT.1`, `PDF PT.2`, `PDF PT.3`).

## Project Structure

```text
├── index.html          # Flipbook viewer, styling, and navigation logic
├── MS-Gothic.woff2     # Self-hosted MS Gothic web font
├── library_part1.pdf   # Archive Part 1
├── library_part2.pdf   # Archive Part 2
├── library_part3.pdf   # Archive Part 3
└── favicon.ico         # Browser tab icon
```