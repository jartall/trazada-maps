# Trazada — offline map data

Regional data packages for [Trazada](https://github.com/jartall/Cycling_APP), a personal
cycling navigator. This repository holds **only data**, published as Releases so the app
can download a region over plain HTTP. There is no code here.

Each region ships two packages:

| Package | Format | Source | License |
|---|---|---|---|
| Map | PMTiles (z14) | Extracted from the [Protomaps](https://protomaps.com) daily planet build with `pmtiles extract` | ODbL |
| Routing | BRouter `.rd5` segment | [BRouter](https://github.com/abrensch/brouter) segment data | ODbL |

Sizes and SHA-256 hashes are declared in the app's `catalog.json`; the app verifies every
download against them before installing it.

## Attribution

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available
under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/). Basemap
tiles produced with [Protomaps](https://protomaps.com). Routing data derived from
OpenStreetMap via BRouter.

These files are ODbL Produced Works and are redistributed here under the same terms.
