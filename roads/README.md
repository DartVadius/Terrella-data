# Main roads

The world's motorways and main roads from OpenStreetMap. International routes and roads between capitals and major cities in the free version. All roads in Pro.

- `roads.json` — the pack in Terrella's own format: 111554 lines in 10° cells, six levels of
  detail, two styles (1.5 dp for the roads shown from ×4 and ×8, 1 dp for the rest). For
  anything else, take the GeoJSON.
- `roads.geojson` — the same roads as plain GeoJSON, 114915 LineStrings joined through junctions,
  at the pack's finest detail (simplified to 86 m). Properties: `main` — the roads Terrella
  shows first and draws wider; `min_zoom` — the zoom from which Terrella draws the line (×1 shows
  the whole globe).

## What was done to the source

OpenStreetMap's motorways and trunk roads, as Overture Maps publishes them in its transportation
theme (release 2026-11-18.0); segments from any source other than OpenStreetMap are left out.

- A trunk run under 30 km goes unless it joins the network at two points; dead ends under 30 km are
  cut, unless they end within 10 km of a city of Terrella's map. A city further than that from the
  network is joined to it, and to its three nearest neighbours, by its cheapest road path (primary,
  then secondary).
- A dual carriageway becomes one line: of two parallel carriageways the longer one stays; the
  joins and the fragments this leaves are mended or dropped. Ramps are left out.
- When the lines appear: international routes (E-roads, the Asian Highway, the Trans-African
  Highways and other multinational networks, where OpenStreetMap tags them) from ×4; the roads
  between neighbouring capitals and cities of a million from ×8; every other motorway from ×32;
  trunk roads and the city links from ×64.
- Where a road is seen to stop and go on a few dp further, the gap is closed by a short path over
  the deeper roads, or over OpenStreetMap's primary roads, shown from the same zoom.

## Licence

This database is made available under the [Open Database License](LICENSE) (ODbL 1.0), as its
source is. Credit: **© OpenStreetMap contributors**, with a link to
<https://www.openstreetmap.org/copyright>. A database you derive from it and share must be offered
under the ODbL too; a map or picture made from it needs only the credit.
