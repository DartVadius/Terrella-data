# Terrella data

The data packs of [Terrella](https://play.google.com/store/apps/details?id=com.globus.globus), a
globe app: what the app downloads, and the same data as GeoJSON for anyone else. Each pack is a
folder with its own licence and credit line.

| pack | what | licence |
|---|---|---|
| [`railroads`](railroads/) | Railways and ferries | CC BY 4.0 |
| [`roads`](roads/) | Roads | ODbL 1.0 |
| [`cities`](cities/) | Cities (v1 in testing) | CC BY 4.0 |

`catalog.json` is the app's index of the packs; `catalog-test.json` adds the packs being tested
(a pack's `test/` folder), which the released app never reads. The files here are generated;
corrections are welcome as issues.
