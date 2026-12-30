# US drydock map

An interactive map of 121 US drydocks at 60 yards that are 400 ft or longer, big enough for oceangoing ships. Each dock has its size, use, status, notes and a source. Filter by length, use, region and owner, or zoom from the whole country down to a single dock.

**Live page:** <https://clp93.github.io/osint/us-drydocks/>

## How it was made

1. Private yards come from the US Maritime Administration's (MARAD) shipbuilding and repair survey, May 2025, updated with later news. Navy docks come from UFC 4-213-12, a 2003 Navy table.
2. Closed yards were found by listing 146 sites tied to shipbuilding from World War I to the Gulf War, then scanning OpenStreetMap at those spots for drydock-shaped water. A shape was added only when a written source confirmed a dock there.
3. The same sites were looked at in USGS aerial photos. No more docks turned up, but some positions were corrected.
4. Docks were matched to OpenStreetMap outlines where one fits. Others were read off the shoreline or an aerial photo, and about half sit at their yard's pin.

## Good to know

- Long enough is not the same as able to build. Only 7 docks are used to build ships and 8 to launch them; most do repairs.
- MARAD lengths are the largest ship that fits. Navy and news lengths are the dock itself. They are not exactly comparable.
- 400 ft is the line MARAD uses for a major shipyard, not a legal definition of oceangoing.
- Great Lakes ships must fit the St. Lawrence Seaway limit of 740 x 78 ft to reach the ocean.
- Docks that were filled in, scrapped or moved can be missing. The aerial photos are undated, and some old yard positions are approximate.

The spreadsheet's "Method and gaps" sheet lists what was left out and why.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole page: markup, styles and script |
| `us-drydocks.xlsx` | The full list with sources, coordinates, a cutoff you can change, and the 146 sites checked |
| `docks.json` | Dock data the page reads |
| `map/` | Background map data: `overview.json` for the whole country, one file per yard area |
| `preview.jpg` | Picture used on the home page |

No build step. Open `index.html` from a web server (or GitHub Pages) and it runs.

Licences and credits are in [ATTRIBUTION.md](ATTRIBUTION.md).
