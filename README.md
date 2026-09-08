# Haiti Administrative Divisions / Haïti

Open dataset of Haiti's administrative hierarchy — 10 departments, 140 communes, and 570 communal sections. This repository provides structured, bilingual (French + English) reference data with geographic coordinates and postal codes at every level. Designed for developers, researchers, government agencies, and AI agents.

Licensed under CC-BY-4.0. Browse the hierarchy through GitHub's folder navigation, download aggregate files in JSON/CSV/NDJSON, or integrate directly via raw URLs.

## Overview

| Item | Details |
|------|---------|
| Department | 10 |
| Commune | 140 |
| Communal Section | 570 |
| Coordinates | ✅ Included (all levels) |
| Postal Codes | ✅ Included (communal section level) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-09-08 |
| Website | [openadmindata.org/ht](https://openadmindata.org/ht/) |
| API | [openadmindata.org/api/ht](https://openadmindata.org/api/ht/) |
| Flag | [PNG](https://onlygames.me/flags-png/ht/) · [CDN](https://www.freeflags.org/cdn/) · [CSS](https://www.freeflags.org/css/) · [Collections](https://www.freeflags.org/collections/) |
| National Anthem | [🎵 Listen & Download Haiti National Anthem MP3](https://onlygames.me/national-anthems/ht/) |
| Statistics | [GDP](https://nationdata.org/gdp/country/hti) · [Population](https://nationdata.org/population/country/hti) — via [NationData.org](https://nationdata.org) |

## Browse by Department

| # | Department | Communes | Communal Sections | Link |
|---|----|----|----|------|
| 1 | Artibonite | 15 | 63 | [Browse](divisions/artibonite-ht05/) |
| 2 | Centre | 12 | 35 | [Browse](divisions/centre-ht06/) |
| 3 | Grande&#39;Anse | 12 | 47 | [Browse](divisions/grandeanse-ht08/) |
| 4 | Nippes | 11 | 37 | [Browse](divisions/nippes-ht10/) |
| 5 | Nord (North) | 19 | 82 | [Browse](divisions/north-ht03/) |
| 6 | Nord-Est (North-East) | 13 | 36 | [Browse](divisions/north-east-ht04/) |
| 7 | Nord-Ouest (North-West) | 10 | 39 | [Browse](divisions/north-west-ht09/) |
| 8 | Sud (South) | 18 | 69 | [Browse](divisions/south-ht07/) |
| 9 | Sud-Est (South-East) | 10 | 50 | [Browse](divisions/south-east-ht02/) |
| 10 | Ouest (West) | 20 | 112 | [Browse](divisions/west-ht01/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-department.json](data/all-department.json) | JSON | All 10 department records |
| [all-commune.json](data/all-commune.json) | JSON | All 140 commune records |
| [all-section.json](data/all-section.json) | JSON | All 570 communal section records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-2 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-department.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['commune']} communes")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-department.json", "utf-8"));
console.log(`Total: ${data.length} departments`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=department, 2=commune, 3=communal section |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{department-slug}/
divisions/{department-slug}/{commune-slug}/
```

Communal Sections are listed inline in each commune's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-department links
- [Per-department data](docs/llms-full/) — Full data by department

## Citation

```
Haiti Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/haiti-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
- [FreeFlags.org](https://www.freeflags.org) — Free flag images for every country
- [Flag CDN](https://www.freeflags.org/cdn/) — Hotlink flag images directly
- [Flag CSS](https://www.freeflags.org/css/) — CSS flag sprites for web projects
- [Flag Collections](https://www.freeflags.org/collections/) — Curated flag image packs
