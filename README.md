# Convention Planner

A lean, high-performance, browser-based logistics and mapping tool designed for large-scale event organization.

Convention Planner lets event coordinators import architectural floor plans, draw complex seating layouts, calculate capacities, verify A/V sightlines, staff the room, and make the signs — all from a single, portable HTML file. There is no build step, no framework, and no server: the entire application is one self-contained document, with its libraries and fonts embedded, that works offline.

**Live app:** [app.conventionplanner.org](https://app.conventionplanner.org)

---

## Core Concepts

**Pages.** A project holds any number of pages. Each page is an imported *blueprint* (PDF, PNG, or JPG), a synthetic *drawing sheet* at a standard paper size, or a *sign page* (see below). Every page keeps its own drawing scale, so a project can mix a 3/64" = 1′ arena plan with a 1/8" = 1′ detail sheet. Pages can be marked as reference-only so they're excluded from count totals.

**Scale.** Set a page's scale by choosing from the full imperial set (12" = 1′ down to 1/64" = 1′), the engineering set (1" = 10′ through 1" = 400′), the metric scales, or a custom ratio — or calibrate it by clicking two points of a known distance. Scale can be changed at any time after import. The current named scale is shown on screen alongside pixels-per-foot.

**Layers.** Two independent systems. *Project layers* are user-created and named: assign any item to one, toggle its visibility to hide its items everywhere (screen, exports, and count totals), or lock it to keep items visible but protected from selection and accidental edits. Separately, *category visibility* toggles control whole classes of object — Seating, Key Items, Screens & Sightlines, Measures, Cutouts, Annotations, Attendants, and Display & Print.

---

## Features

### Seating & Capacity

* **Automatic chair counts.** Draw a polygonal seating area and chairs are generated inside it from a seat profile (custom width, depth, spacing, and color). Counts update live as the shape changes.
* **Multiple seat profiles.** Define as many chair types as the venue needs; each area references a profile, and totals break down per profile and per section.
* **Cutouts.** Carve holes out of a seating area — aisles, camera platforms, wheelchair bays — and the chair count adjusts automatically.
* **Per-section totals.** A running summary shows chair counts by page, by section, and by seat type, with items or layers excluded from counts on request.
* **Chair Styles.** Tag any subset of chairs with a named, numbered style (held seats, ADA companion chairs, VIP blocks) via a lasso, then reassign or clear tags. A per-page legend tallies each style for the current sheet and the whole project. Styles are a labeling layer only — they never affect the seat count.

### A/V Sightlines

* **Screen placement with beam angles.** Drop screens onto the plan and set an adjustable viewing angle to visualize line-of-sight coverage.
* **Obstacle occlusion.** Structural pillars, staging, and other obstacles block sightlines geometrically. Seats falling in a shadow are identified and can be excluded from usable counts.

### Attendants & Staffing

* **Attendant posts.** Place staffing positions on the plan with their own style profiles (marker shape, color, label).
* **Shifts and roster.** Define shifts, assign attendants to posts per shift, and record roles, reporting lines, phone numbers, and notes. Posts may be persistent across all shifts or specific to one.
* **Schedule and roster exports.** Generate an `.xlsx` schedule and a separate `.xlsx` roster. Attendant data round-trips through CSV import/export for editing in a spreadsheet and re-importing.

### Key Items & Signage

* **Point and measure profiles.** Key items are placed as color-coded nodes from named profiles, with an adjustable point color and label-text color that stay legible at any sheet size.
* **Dynamic legend.** A drag-and-drop map legend is generated from the key items in use.
* **Measures.** Record known distances and dimensions that carry through to exports.

### Annotation

* **Markup tools.** Dimension lines, polylines, freeform lines, text, boxes, ellipses, and leader-line callouts, drawn directly over the blueprint. Annotation text can use any bundled or imported font, with bold, italic, and underline.
* **Rotation.** Boxes, ellipses, and text rotate via a drag grip (5° snap; hold Shift for free rotation) or by typing an exact angle. Selection outlines and marquee selection follow the true rotated footprint.
* **Constrained editing.** Hold Shift to keep squares square, circles round, and lines straight — while drawing *and* while adjusting after placement.
* **Copy, paste, rotate.** Copy a mixed group of markups and press <kbd>R</kbd> while placing to rotate the whole group 90° (<kbd>Shift</kbd>+<kbd>R</kbd> to reverse). Pasted markups rescale to the destination sheet's scale without distortion.
* **Repeat tool.** Keep the active drawing tool armed after each use to place several in a row; <kbd>Esc</kbd> to stop.

### Sign Pages

* **Printable signs in the project.** A sign page is a sheet of paper at real size (11×17 landscape by default, any supported paper size and orientation) holding text, pictures, arrows, and shapes. Signs are stored in the same `.json` as the floor plans.
* **Direct editing.** Type straight onto the sign; move, resize, and rotate with handles and snap guides (page edges, center, printer margin, other items). Align, arrange, duplicate, copy/paste between signs, nudge with arrow keys, undo/redo.
* **Text styling.** Font, size in points, line spacing, bold, italic, underline, alignment, color, and rotation.
* **Pictures.** PNG, JPG, WebP, GIF, and SVG by import, drag-and-drop, or paste. Large photos are downscaled, and each picture is stored once per project however many signs use it; unused pictures are dropped on save.
* **Shapes.** Rectangle, rounded rectangle, ellipse, triangle, block arrow, line, and line arrow, with fill, outline, width, corner radius, and arrowhead options.
* **Output.** Vector PDF of one sign or every sign in one file, each page at its own paper size (text stays text; SVGs at 300 dpi), or print straight to paper.

### Fonts & Colors

* **Bundled fonts.** Helvetica, Times, and Courier (mapped to the PDF standard fonts) plus ten open fonts: Arimo, Tinos, Cousine (Arial / Times New Roman / Courier New metrics), Office Sans (Calibri metrics, derived from Carlito), Caladea (Cambria metrics), Open Sans, Inter, Oswald, Bebas Neue, and Roboto Slab. Fonts are Latin-subset and embedded gzip-compressed.
* **Imported fonts.** Import any TTF/OTF; it is saved in the project `.json` and usable on signs and annotation text. Characters a font lacks fall back to Arimo in PDF output.
* **Project colors.** Save colors to the project; they appear in every color picker in the app.

### Import & Export

* **Blueprint import.** PDF, PNG, and JPG. PDFs show a live rotation preview on import (↺ / ↻ in 90° steps) so orientation is baked in correctly and view, deep zoom, and export always agree.
* **Vector PDF export.** True vector output via pdf-lib, at true scale or fit-to-page. Signs export as vector PDF at their own paper sizes.
* **Print.** Print-ready hybrid layout maps for installation teams.
* **Spreadsheet exports.** Chair-and-key-item counts, attendant schedule, and attendant roster as `.xlsx`.
* **Project files.** Projects save and load as `.json`. A separate merge import folds another project's pages into the current one.

### Interface

* **Collapsible, resizable side panels.** Tools on the left, placed-item lists on the right. Collapse either — or both — for a full-screen canvas, or drag the edge between a panel and the canvas to widen it (double-click to reset). Widths persist per browser.
* **Selection follow.** Selecting an item on the canvas switches to its category, expands its group, and scrolls the sidebar to highlight it.
* **Sortable lists.** Profile and placed-item lists sort A–Z / Z–A on a toggle.
* **Grid and snapping.** Optional grid overlay (screen-only, never printed) with snap-to-grid.
* **Deep zoom.** Imported PDF sheets re-render crisply when you stop panning, cancelling cleanly if you move again — so large, detail-heavy plans stay smooth.
* **Undo/redo** throughout.
* **Localization.** The interface ships with a built-in English and Spanish dictionary (~900 strings), switchable instantly from the toolbar. The user manual (Word) is available in both languages from ℹ Help.
* **In-app feedback.** A Feedback button in the Help group opens a short form for bug reports and feature requests.
* **Video tutorials and offline copy.** ℹ Help lists the tutorial chapters and offers a downloadable offline copy of the app.

---

## Technologies Used

* **HTML5 Canvas** — rendering, hit-testing, and sightline geometry.
* **Vanilla JavaScript** — no framework, no build step; a single ~24,000-line HTML file.
* **PDF.js** (v6) — client-side blueprint rendering, including sub-rect deep-zoom re-rendering.
* **pdf-lib** (1.17) — vector PDF export.
* **@pdf-lib/fontkit** (1.1) — embeds TrueType/OpenType fonts in sign PDFs; stored compressed and loaded only when needed.
* **SheetJS (xlsx)** — spreadsheet exports.
* **Open fonts** — SIL OFL 1.1 and Apache 2.0 fonts listed above; their notices are embedded in `index.html`.

All libraries and fonts are embedded in `index.html`, so the app needs no network connection after it loads and works fully offline.

---

## Deployment

The app is a single `index.html`, served as a static asset from Cloudflare Workers at [app.conventionplanner.org](https://app.conventionplanner.org). Deployment is automatic: committing to `main` publishes through the GitHub integration — no manual `wrangler deploy` step is needed.

A small `_worker.js` accompanies the static assets and handles three routes: `/beacon` (cookieless, city-level usage counts and funnel events stored in Cloudflare KV), `/feedback` (in-app and landing-page feedback, emailed to the developer), and `/offline` (serves the live `index.html` as a dated download). An `.assetsignore` file keeps `_worker.js` and config files from being served publicly.

User manuals: `CP Manual v2.12 EN.docx` and `CP Manual v2.12 ES.docx` (also embedded in the app).

---

## Contributing

Contributions are welcome. If you have ideas for new features or improvements:

1. Fork the Project.
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`).
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the Branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## Contact

**Shane** – Abarca Services
**Email:** [dev@abarca-services.com](mailto:dev@abarca-services.com)
**Project Link:** [https://github.com/shanewall/Convention-Planner](https://github.com/shanewall/Convention-Planner)

## License

Distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

This program is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License as published by the Free Software Foundation. See the `LICENSE` file for more details.