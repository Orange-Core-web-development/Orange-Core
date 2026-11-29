# TALA Space Studio — Day 17 website

A six-page static website for a fictional Lusaka interior-design and fit-out coordination studio. It is a portfolio concept, not a real trading business.

## Fictional business brief

- **Name:** TALA Space Studio
- **Base:** Lusaka, Zambia (fictional studio; no real visitor address is published)
- **Service area:** Lusaka and selected projects elsewhere in Zambia by arrangement
- **Positioning:** Interior design, spatial planning, material direction and fit-out coordination for homes, workplaces, hospitality and retail environments.
- **Fictional contact:** hello@tala.example · +260 000 000 000
- **Scope boundary:** The concept does not claim to practise architecture, use the protected title architect, prepare statutory architectural submissions, provide structural/MEP/fire engineering or act as a construction contractor. Those scopes must be separately undertaken by appropriately qualified and registered professionals and competent contractors as applicable.

## Website pages

| File | Purpose |
|---|---|
| index.html | Brand introduction, service overview, concept portfolio and project CTA |
| spaces.html | Four filterable service pathways with deliverables |
| projects.html | Three fictional case studies, all explicitly labelled as concept work |
| studio.html | Studio approach, five-stage process, scope boundaries, policies and FAQs |
| materials.html | Six material notes, selection prompts and technical disclaimers |
| brief.html | Local project-brief builder with validation, copy and TXT download |

## Features

- Plain HTML, CSS and vanilla JavaScript; no build step or framework.
- Responsive navigation with keyboard focus support.
- Service filters using native buttons and aria-pressed.
- Scroll reveals with reduced-motion fallback.
- Native disclosure elements for FAQs.
- Project brief generator with required-field validation.
- Brief copied through the Clipboard API where available, with a manual fallback message.
- TXT download through a browser-generated Blob.
- Six original local SVG illustrations.
- No remote font, image, analytics or runtime dependencies.

## Preview locally

From this directory run:

    python3 -m http.server 8000

Then open http://localhost:8000. Any static file server is suitable. Opening the HTML files directly may work, but a local server is recommended for consistent browser behaviour.

## GitHub Pages

The project uses relative links and can be deployed as an independent static site from a repository root or /docs folder. If it is nested in the Orange-Core monorepo, it is a portfolio source directory rather than an automatically published Pages root. To publish independently, copy the contents of this directory into the chosen Pages root or configure a deployment workflow that publishes this folder. No deployment is included or claimed.

## Content and truthfulness

All project names, client briefs, locations, testimonials, outcomes, staff, addresses, prices and contact details are fictional. Case-study images are original illustrations, not photographs. Do not use this concept to impersonate a real practice or imply credentials, insurance, supplier relationships, registrations or completed commissions.

## Research

See research.md for niche research, customer types, service conventions, buying motivations, local reference observations, regulatory context and source links.