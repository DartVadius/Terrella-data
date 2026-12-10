# Railways and ferries

The world's railways and ferries from Natural Earth. Main lines in the free version. All lines in Pro.

- `railroads.json` — the pack in Terrella's own format: 10590 lines in 10° cells, six levels
  of detail, two styles (main lines 1.5 dp, the rest 1 dp). For anything else, take the GeoJSON.
- `railroads.geojson` — the same railways as plain GeoJSON, 9435 LineStrings at the
  source's full detail, before Terrella's cut into cells and its simplification. Properties:
  `class` — Natural Earth's scale class (`1:80m` the most prominent … `1:3m`); `main` — the two
  top classes, which Terrella draws wider; `min_zoom` — the zoom from which Terrella draws the
  line (×1 shows the whole globe).

## What was done to the source

Natural Earth 1:10m Railroads, the six scale classes with their train ferries (the Channel and
Seikan tunnels are filed as ferries there). Pieces of one class are joined through junctions into
long lines. A dead end is shown only from the zoom at which it is 30 dp long on screen, and
dropped if it never is by ×200 — unless it ends within 3 km of a city (a terminus), which keeps it
with its class.

## Licence

[CC BY 4.0](LICENSE). Credit: **Terrella, data Natural Earth** — with a link to this folder when
the medium allows. The source, [Natural Earth](https://www.naturalearthdata.com/), is in the
public domain.
