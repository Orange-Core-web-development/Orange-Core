# Quality assurance — FIELDWELL Day 19

## Automated/local checks
- [x] Seven standalone HTML pages.
- [x] Shared CSS and vanilla JavaScript; no build tool or runtime dependency.
- [x] All internal page links and local asset references resolve.
- [x] No duplicate IDs within any page.
- [x] All SVG files parse as XML.
- [x] JavaScript passes node --check.
- [x] Local HTTP smoke tests return 200 for every page, stylesheet, script and SVG.
- [x] ZIP archive integrity passes unzip -t.
- [x] Relative paths support GitHub Pages subdirectory hosting.
- [x] Responsive breakpoints, keyboard focus and reduced-motion support included.
- [x] Local-only brief, checklist and calculator controls are wired.

## Manual checks recommended
- [ ] Inspect in current Chrome, Firefox and Safari.
- [ ] Test mobile navigation with touch and keyboard.
- [ ] Test clipboard permission behaviour in secure contexts.
- [ ] Confirm external source links remain live.
- [ ] Review contrast and screen-reader output with assistive technology.
- [ ] Test on a physical phone and slow connection.
- [ ] Inspect browser console during manual interaction.

## Limitations
Browser automation and physical-device testing were not available in this run. Static markup, JavaScript syntax, local server paths and internal references were checked programmatically. External legal information may change; confirm current permit requirements with WARMA. No live GitHub Pages deployment is claimed.
