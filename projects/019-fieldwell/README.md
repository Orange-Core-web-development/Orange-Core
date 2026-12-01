# FIELDWELL Irrigation Studio — Day 19 website

A seven-page static website for a fictional Lusaka irrigation-planning and water-systems studio. Portfolio demonstration only; not a real supplier, engineer, installer, dealer or permit adviser.

## Fictional business brief
- **Name:** FIELDWELL Irrigation Studio
- **Base:** Lusaka, Zambia (fictional; no physical visitor address)
- **Service area:** Lusaka, Chongwe, Chisamba, Kafue, Central Province and selected Zambian projects by arrangement (fictional)
- **Positioning:** Field-first irrigation planning and project coordination, with emphasis on source data, maintainability and operator handover.
- **Brand line:** Good water starts with good questions.
- **Fictional contact:** hello@fieldwell.example · +260 000 000 000
- **Scope boundary:** No claims of borehole drilling, water abstraction authorisations, licensed engineering, manufacturer dealership, completed installations, guaranteed savings, crop-yield outcomes or product warranties. Real projects require competent providers, verified site data and relevant approvals.

## Pages
| File | Purpose |
|---|---|
| index.html | Brand story, system families, field-first philosophy and sector pathways |
| systems.html | Filterable drip, sprinkler/pivot, micro-sprinkler, solar pumping, filtration and storage catalogue |
| sectors.html | Horticulture, orchards, field crops, greenhouses and cooperatives |
| projects.html | Three explicitly fictional field studies |
| method.html | Five-stage project process, policies and FAQs |
| water-guide.html | Site-data guide, method selection, WARMA context, checklist and source links |
| brief.html | Local-only project brief generator and gross water-volume calculator |

## Interactions
Responsive navigation; filterable system cards; native FAQ disclosures; site-readiness checklist; local-only project brief with validation, copy and TXT download; gross application-volume calculator; scroll reveals and reduced-motion support.

The calculator uses area in hectares × depth in millimetres × 10 = cubic metres. It is a geometric calculation only, not an irrigation schedule or pump-sizing result. No form data is sent to a server.

## Preview
Run python3 -m http.server 8000 from the extracted day19-fieldwell directory and open http://localhost:8000.

## GitHub Pages
All paths are relative. Publish the directory as the Pages root or copy its contents into the chosen repository root / docs directory. When kept under projects/019-fieldwell, it remains a portfolio source folder unless a workflow is configured to publish it.

## Truthfulness and technical limits
All business details, contacts, locations, coverage, staff, policies and case studies are fictional. Diagrams are conceptual, not engineering drawings or evidence of completed work. The calculator reports gross geometric volume only and excludes efficiency, runoff, rainfall, soil storage, crop demand, water availability, filtration, pressure and pump duty. The site does not determine permit obligations; confirm current requirements directly with WARMA.
