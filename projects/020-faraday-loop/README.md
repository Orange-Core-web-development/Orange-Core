# FARADAY LOOP — Day 20 website

**Tagline:** Retire technology. Keep its value moving.  
**Niche:** Circular IT advisory, e-waste planning and IT asset disposition.  
**Base:** Makeni, Lusaka, Zambia (fictional; no visitor address).  
**Service area:** Lusaka, Kitwe, Ndola and Livingstone by arrangement (fictional).  
**Fictional contact:** hello@faradayloop.example · +260 000 000 000.

> FARADAY LOOP is a fictional portfolio concept, not a real business. All locations, contacts, policies, service descriptions, case studies and operational details are illustrative.

## Scope boundary

This concept is a **client-side advisory and inventory-planning studio**. It does not claim to hold a ZEMA licence. It does not collect, transport, store, handle, refurbish, dismantle, recycle, treat, export or dispose of e-waste. It does not erase, wipe, degauss or physically destroy data. The client remains the asset owner / waste generator and contracts directly with any competent, appropriately licensed downstream operator. Licence scope and current validity must be independently checked with ZEMA before regulated activity.

## Pages in the downloadable source package

| Page | Purpose |
|---|---|
| index.html | Positioning, asset-life route and scope note |
| services.html | Six filterable advisory modules |
| sectors.html | Enterprise, education, public/NGO, retail/finance and industry |
| projects.html | Three explicitly fictional project scenarios |
| process.html | Five stages, responsibility split and sample policies |
| data-care.html | Data-bearing asset checklist and Zambian regulatory links |
| brief.html | Local-only inventory brief builder, quantity total, risk flags, copy and TXT download |

## Interactions

Responsive navigation; service filters; native policy disclosures; local-only inventory brief generator with validation, approximate device counts, special-item flags, copy and .txt download; reduced-motion support.

The asset brief is generated in the browser. It is not submitted to a server and does not create a collection booking, licence validation, certificate, waste manifest or legal opinion.

## Preview

From the extracted project directory:

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## GitHub Pages

All paths are relative. Publish this directory as the Pages root, or copy its contents into the repository root / configured docs folder. If it remains under projects/020-faraday-loop/, it is a portfolio source directory until a project-specific deployment is configured.

## Assets and dependencies

All illustrations are original SVG files. No external images, remote fonts, paid assets, third-party JavaScript libraries, build tools or backend services are required. See ASSET-LICENSES.md.

## Research

See research.md for niche research, Zambian regulatory context, customer segments, buying motivations, local references, source links and the separation of sourced facts from design assumptions.

**Source package:** The complete seven-page website, CSS and JavaScript are included in the downloadable ZIP accompanying this project. This repository folder contains the research, implementation notes, QA, asset notes and original SVG assets.
