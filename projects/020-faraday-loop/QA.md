# FARADAY LOOP — QA checklist

## Static checks performed
- [x] Seven standalone HTML pages created.
- [x] Navigation targets exist across all seven pages.
- [x] Local SVG, CSS and JavaScript references exist.
- [x] No external image, font, library or API dependency.
- [x] All nine SVG files are self-contained original vector artwork.
- [x] JavaScript syntax checked with Node.js.
- [x] HTML parsed with Python's standard-library HTML parser.
- [x] Internal IDs are unique per page.
- [x] Local href and src targets resolve within the package.
- [x] CSS braces and file structure checked.
- [x] Local HTTP smoke tests returned 200 for all seven pages, CSS, JS and sampled SVG assets.
- [x] ZIP archive integrity checked.

## Manual / environment-dependent checks still recommended
- [ ] Test mobile menu on physical iOS and Android devices.
- [ ] Test service filters with keyboard and screen reader.
- [ ] Test asset brief validation, copy and TXT download in current Chrome, Firefox and Safari.
- [ ] Inspect browser console and network panel in a full browser.
- [ ] Review colour contrast with an automated accessibility checker.
- [ ] Confirm GitHub Pages project-path deployment after publication.

## Known limitations
- The project brief is local-only; it does not send email or save to a server.
- Clipboard access may require a secure context (HTTPS or localhost); a visible fallback state is provided if copying is unavailable.
- No live provider directory, licence lookup, asset database, data destruction, waste collection or recycling is integrated.
- The legal explainer is educational and links to official / legal-database sources; it is not legal advice.
- Fictional case studies are not evidence of actual work, impact, licences or customer results.
