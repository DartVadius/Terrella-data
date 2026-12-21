# Railways and ferries

The world's railways and ferries from Natural Earth. Main lines in the free version. More lines in Pro.

- `railroads.json` — the pack in Terrella's own format: 7295 lines in 10° cells, six levels
  of detail, two styles (main lines 1.5 dp, the rest 1 dp). For anything else, take the GeoJSON.
- `railroads.geojson` — the same railways as plain GeoJSON, 6323 LineStrings at the
  source's full detail, before Terrella's cut into cells and its simplification. Properties:
  `class` — Natural Earth's scale class (`1:80m` the most prominent … `1:3m`); `main` — the two
  top classes, which Terrella draws wider; `min_zoom` — the zoom from which Terrella draws the
  line (×1 shows the whole globe; 1000 — never on its own); `min_zoom_with_cities` — the same
  while the cities pack is drawn.

## What was done to the source

Natural Earth 1:10m Railroads, the six scale classes with their train ferries (the Channel and
Seikan tunnels are filed as ferries there). Pieces of one class are joined through junctions into
long lines. A dead end is shown only from the zoom at which it is 30 dp long on screen, and
dropped if it never is by ×200 — unless it ends within 3 km of a city (a terminus), which keeps it
with its class.

Then only the lines that connect cities: at each zoom a line is drawn when it lies on a way between
two cities of Terrella's map shown at that zoom, or on a loop through one; a line into the open is
not drawn at all. A line ends at a city within 4 dp of its dot on screen, never closer than 3 km.
Where a gap to a city starts to show at a deeper zoom, the line in the data that closes it is shown
from there; where none does, the line waits for the zoom from which it reaches a city. With the
cities pack drawn there are more cities to connect, so a line may appear earlier, or only then.

## Licence

[CC BY 4.0](LICENSE). Credit: **Terrella, data Natural Earth** — with a link to this folder when
the medium allows. The source, [Natural Earth](https://www.naturalearthdata.com/), is in the
public domain.
