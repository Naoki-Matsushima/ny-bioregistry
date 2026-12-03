# New York Bio-Based Stakeholder Registry

A research prototype from the Dynamic Sustainability Lab (DSL), Syracuse University. It lists growers, producers and consumers of sustainable aviation fuel, mass timber, bioplastics and biofuels in New York, merged from public databases. Every entry links back to the source record it came from.

**Open the registry:** see the website link in this repository's About box, or open `index.html` in any web browser.

## What is on the page

- **Map** (opens first): stakeholders per county; zoom in or click a county bubble to see each stakeholder
- **Stakeholders**: searchable list with filters and the source records behind each entry
- **Databases**: the 15 public databases reviewed and which ones are merged
- **How it works**: method, evidence levels and known gaps

Link to a tab directly by adding `#map`, `#stakeholders`, `#databases` or `#method` to the address.

## Data

599 stakeholders built from 649 records in six public databases (DOE Alternative Fueling Station Locator, EPA ECHO, USAspending.gov, FAA enplanements, NYS wood products directory, USDA BioPreferred), with county boundaries from the U.S. Census Bureau. 152 further records were screened out, each with its reason. Data retrieved 2026-10-26.

Entries marked **Inferred** were assigned by a rule or an AI first pass; check the original record before relying on them. Public data only; no personal contact details.

**Last updated 2026-12-03: role rules for wood businesses corrected.** Mass timber growers are now loggers and log sellers that supply sawmills; sawmills and panel makers are producers; firms that sell wood structures or construction materials are consumers. Wood businesses are no longer tagged as sustainable aviation fuel (SAF) feedstock, so the 109 SAF "growers" in the earlier build are gone. SAF has 1 producer and 18 consumers (commercial airports).

**Also 2026-12-03: wood businesses checked against their websites.** Every wood directory firm the name rule had placed as a sawmill (82), plus 23 mills from the DSL NYS Mass Timber Supply Guide that it missed, was looked up on its own website and other public records. Lumber yards, dealers and remanufacturers moved from producer to consumer; firms that also log or sell logs gained the grower role; closed firms and pallet or furniture makers were dropped; and missed mills were added, including New York's glulam maker, Unadilla Laminated Products. Each check is quoted in the entry's evidence. Mass timber now has 24 growers, 85 producers and 278 consumers.

## Technical notes

`index.html` is a single self-contained file: the data, county boundaries, the DSL logo and the Leaflet 1.9.4 map library (BSD-2-Clause, https://leafletjs.com) are embedded, and the page uses the Verdana system font, so it works offline and makes no outside requests.

## Contact

Naoki Matsushima, Research Fellow, Dynamic Sustainability Lab, Maxwell School, Syracuse University
