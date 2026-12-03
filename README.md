# New York Bio-Based Stakeholder Registry

A research prototype from the Dynamic Sustainability Lab (DSL), Syracuse University. It lists growers, producers and consumers of sustainable aviation fuel, mass timber, bioplastics and biofuels in New York, merged from public databases. Every entry links back to the source record it came from.

**Open the registry:** https://naoki-matsushima.github.io/ny-bioregistry/

The registry refreshes itself about once a month from the public databases (first automatic refresh 2026-12-03).

## What is on the page

- **Map** (opens first): stakeholders per county; zoom in or click a county bubble to see each stakeholder
- **Stakeholders**: searchable list with filters and the source records behind each entry
- **Databases**: the 15 public databases reviewed, which ones are merged, and when each was last pulled
- **How it works**: method, evidence levels and known gaps

Link to a tab directly by adding `#map`, `#stakeholders`, `#databases` or `#method` to the address.

## Data

594 stakeholders built from 643 records in six public databases (DOE Alternative Fueling Station Locator, EPA ECHO, USAspending.gov, FAA enplanements, NYS wood products directory, USDA BioPreferred), with county boundaries from the U.S. Census Bureau. 152 further records were screened out, each with its reason. Last update 2026-12-03; the Databases tab shows when each source was pulled. USDA BioPreferred has no API, so its company list is exported by hand (last export 2026-10-26).

Entries marked **Inferred** were assigned by a rule or an AI first pass; check the original record before relying on them. Wood business roles come from business-name rules, except for firms checked against their own websites and other public records (first done 2026-12-03; each check is quoted in the entry's evidence). Public data only; no personal contact details.

## Technical notes

`index.html` is a single self-contained file: the data, county boundaries, the DSL logo and the Leaflet 1.9.4 map library (BSD-2-Clause, https://leafletjs.com) are embedded, and the page uses the Verdana system font, so it works offline and makes no outside requests.

## Contact

Naoki Matsushima, Research Fellow, Dynamic Sustainability Lab, Maxwell School, Syracuse University
