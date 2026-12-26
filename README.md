# Offline map areas

Map files for a peak and trail labelling app. Each area is a SQLite database of places and trails plus compressed terrain tiles. `index.json` in the release lists the areas, file sizes and SHA-256 checksums.

These files are not for navigation or safety. Trail data may be wrong or out of date.

## Licence and credits

The databases are derived from OpenStreetMap and are made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

- Places and trails: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), ODbL
- Elevation (3DEP) and place names (GNIS): U.S. Geological Survey, public domain
- Some trails: USDA Forest Service; National Park Service
- Heights and notability: Wikidata, CC0
- Short descriptions (`summary` column): shortened from the English Wikipedia articles named in the `article` column, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)
