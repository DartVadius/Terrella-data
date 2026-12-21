# Roads

Motorways and main roads from OpenStreetMap. International routes and roads between capitals and major cities in the free version. More roads in Pro.

- `roads.json` — the pack in Terrella's own format: 106195 lines in 10° cells, six levels of
  detail, two styles (1.5 dp for the roads shown from ×4 and ×8, 1 dp for the rest). For
  anything else, take the GeoJSON.
- `roads.geojson` — the same roads as plain GeoJSON, 108186 LineStrings joined through junctions,
  at the pack's finest detail (simplified to 86 m). Properties: `main` — the roads Terrella
  shows first and draws wider; `min_zoom` — the zoom from which Terrella draws the line (×1 shows
  the whole globe; 1000 — never on its own); `min_zoom_with_cities` — the same while the cities
  pack is drawn.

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
- Only the roads that connect cities: at each zoom a road is drawn when it lies on a way between two
  cities of Terrella's map shown at that zoom, or on a loop through one; a road into the open is not
  drawn at all. A road ends at a city within 4 dp of its dot on screen, never closer than 10 km; the
  ramps connect, undrawn; a break in the data narrower than 1 dp on screen is bridged. Where a gap
  to a city starts to show at a deeper zoom, the road in the data that closes it is shown from
  there; where none does, the road waits for the zoom from which it reaches a city. With the
  cities pack drawn there are more cities to connect, so a road may appear earlier, or only then.

## Licence

This database is made available under the [Open Database License](LICENSE) (ODbL 1.0), as its
source is. Credit: **© OpenStreetMap contributors**, with a link to
<https://www.openstreetmap.org/copyright>. A database you derive from it and share must be offered
under the ODbL too; a map or picture made from it needs only the credit.
