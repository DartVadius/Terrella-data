# Cities

About 12,000 towns and cities in addition to the built-in ones, with an info card, search and the travel journal. About 100 of them show in the free version. The full effect is in Pro.

- `cities.json` — the pack in Terrella's own format: 11927 towns and cities in 10° cells, each a
  row of the app's own city list (`cities.json` in the app): coordinates, the names in seven
  languages (en, uk, ru, de, fr, es, pt), the Wikidata item, the population and the zoom from which
  the town is shown. For anything else, take the GeoJSON.
- `cities.geojson` — the same towns as plain GeoJSON Points. Properties: `wikidata`, `population`
  (absent where no figure for the town itself was found), `min_zoom` — the zoom from which
  Terrella shows the town (×1 shows the whole globe), `name_<language>`.

## What was done to the source

The towns of GeoNames' `cities500` with 30 000 people or more that Terrella's own map, about 5 000
cities, does not already show; then, town by town:

- Each is joined to its own Wikidata item, which is what its card in the app opens. A town with no
  item of its own is joined to the administrative unit of the same name; a part of a city, a camp,
  a district counted as a town, or a second point for one town is left out.
- The names in seven languages are the Wikipedia article's title where that language has one, and
  otherwise written by the rules of that language; every name a model wrote was checked by a
  second model and the disagreements judged one by one.
- The population is the item's Wikidata figure, as in the app's own city list, else GeoNames'; a
  figure that belongs to the county or district around the town is not used.
- The zoom from which a town appears is computed with Terrella's own cities: a town appears when
  its dot stands 44 dp clear of every more populous one on a 412 dp-wide phone.

## Licence

[CC BY 4.0](LICENSE), as GeoNames is. Credit: **GeoNames** (<https://www.geonames.org>), CC BY
4.0; Wikidata (CC0) needs no credit.
