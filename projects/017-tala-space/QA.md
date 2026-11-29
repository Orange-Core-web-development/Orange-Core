# Quality assurance — Day 17 TALA Space Studio

## Automated / static checks

- [x] Six HTML pages are present.
- [x] All local navigation links target included pages.
- [x] All six local SVG assets are present.
- [x] JavaScript parses with Node's syntax checker.
- [x] HTML IDs are unique within each page.
- [x] Local href and src references resolve within the package.
- [x] SVG files parse as XML.
- [x] CSS braces are balanced.
- [x] ZIP archive integrity check passes.
- [x] Relative paths are suitable for a GitHub Pages subdirectory.
- [x] Reduced-motion fallback is included.
- [x] Form has labels, required fields, local-only copy/download and no network submission.
- [x] Local HTTP smoke test: all six pages, CSS, JS and six SVG assets returned HTTP 200.

## Manual / environment-dependent checks

- [ ] Test at 360px, 390px, 768px, 1024px and wide desktop in real browsers.
- [ ] Test menu keyboard operation and screen-reader announcements.
- [ ] Test project-brief form, validation, clipboard permissions and TXT download in Chrome, Firefox and Safari.
- [ ] Inspect browser console on all six pages.
- [ ] Test colour contrast with a dedicated accessibility checker.
- [ ] Test on a physical low-bandwidth mobile device.
- [ ] Publish to a real GitHub Pages site and verify deployment URL.

## Known limitations

- No backend, booking, email delivery, CRM or data persistence.
- Contact information is fictional and uses the reserved .example domain.
- Material notes are general prompts, not technical specifications or supplier endorsements.
- All case studies, quotes and outcomes are fictional concept work.
- The site is a static design prototype and is not legal, architectural, engineering or construction advice.