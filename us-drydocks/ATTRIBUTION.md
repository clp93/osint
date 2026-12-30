# Attribution and licences

The code in `index.html` is under the repository's [MIT licence](../LICENSE). The dock notes and the rest of the text are under [CC BY-SA 4.0](../LICENSE-CONTENT.md). The map data keeps its own terms:

| File | Source | Terms | Changes made |
|---|---|---|---|
| `map/` yard files | © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), via the [Overture Maps](https://overturemaps.org) release of 16 December 2026 | [ODbL](https://opendatacommons.org/licenses/odbl/) | Clipped to the area around each yard, simplified and repacked |
| `map/overview.json` | [Natural Earth](https://www.naturalearthdata.com/) | Public domain | Clipped and repacked |
| `docks.json`, `us-drydocks.xlsx`: dock outlines and coordinates | Mostly taken from OpenStreetMap, as above; some read off USGS aerial photos | [ODbL](https://opendatacommons.org/licenses/odbl/) | Matched to each dock |
| `preview.jpg` | Picture of this page, with map data © OpenStreetMap contributors | Data under the ODbL | None |

Other sources:

- Dock sizes and uses: US Maritime Administration survey (May 2025) and US Navy UFC 4-213-12 (2003), both US government works, plus the news and reference pages linked from each dock.
- Aerial photos: USGS, The National Map. Used for checking only; none are included here.
- Map drawing: [MapLibre GL JS](https://github.com/maplibre/maplibre-gl-js), BSD 3-Clause, loaded from jsDelivr.
