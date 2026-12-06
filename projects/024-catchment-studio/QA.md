# Quality assurance

## Static checks performed
- [x] Four standalone HTML pages included in the downloadable package.
- [x] Local navigation targets and SVG image references checked against package files.
- [x] Shared CSS and vanilla JS; no framework or build process.
- [x] Semantic landmarks, labels, accessible names and keyboard focus styles included.
- [x] Mobile navigation exposes aria-expanded state.
- [x] System filters update card visibility and aria-pressed.
- [x] Yield calculator validates numeric input and displays assumptions.
- [x] Project brief generated locally; no network submission.
- [x] Copy, TXT download and print checklist actions implemented.
- [x] Reduced-motion preference included.
- [x] Relative paths support a GitHub Pages project subpath.
- [x] ZIP integrity and local references verified.

## Manual tests still recommended
- [ ] Test all pages on physical mobile devices.
- [ ] Test keyboard-only navigation and browser accessibility tree.
- [ ] Test clipboard permissions, TXT download and print output in target browsers.
- [ ] Inspect console/network requests in browser devtools.
- [ ] Confirm Google Fonts fallback offline.
- [ ] Review legal/technical wording before adapting for a real client.

## GitHub Pages
Static HTML/CSS/JS; no build command. All local links are relative-path based. Enable Pages for the selected branch and directory. The complete downloadable package contains all source and local SVG assets.
