# Toll stations of Colombia with tariffs by vehicle category

**203 toll stations** in Colombia with their location, operator and current tariff by vehicle category, plus the **tariff history since 2014**, as **CSV, JSON, SQL, Excel and GeoJSON**. The data comes from ANI and INVÍAS; here it is joined, cleaned and ready to use.

[Versión en español](README.md)

- **Current tariff by category.** 188 tolls have a published tariff: 129 tolls from ANI's tariff table, which carries the date of the last change, and 59 tolls from INVÍAS's list.
- **History since 2014.** 162 tolls with the tariff charged month by month, from January 2014 to May 2026, collapsed into 18,366 periods: each period says from which month to which month a tariff held.
- **Location.** 178 with coordinates, plus the road, the sector, the road segment code and the reference post.
- **Every category.** The seven standard ones (I to VII) and the special ones each source publishes.
- **One list.** ANI and INVÍAS spell the same toll differently (`TUCURINCA` and `TUCUNICA`, `LA PINTADA` and `PINTADA`). Here each toll appears once, with both agencies' identifiers.
- **Source:** ANI and INVÍAS on [datos.gov.co](https://www.datos.gov.co/). Retrieved on 28 December 2026. ANI last updated its data on 2 September 2026 and INVÍAS on 19 December 2026.

Field names and values are in Spanish (`nombre`, `estado`, `tarifa_i`, `desde`, `hasta`). The [Spanish README](README.md#campos) describes every field. All amounts are Colombian pesos (COP).

## Files

| File | Contents |
|---|---|
| [`data/csv/peajes.csv`](data/csv/peajes.csv) | One toll per row: name, status, administrator, operator, location, coordinates and the current tariff of categories I to VII. |
| [`data/csv/tarifas_actuales.csv`](data/csv/tarifas_actuales.csv) | Current tariff per toll and category, special categories included. |
| [`data/csv/tarifas_historicas.csv`](data/csv/tarifas_historicas.csv) | History: toll, category, from (`desde`), to (`hasta`) and amount (`valor`). |
| [`data/csv/categorias.csv`](data/csv/categorias.csv) | The categories, and which vehicles each standard one covers. |
| [`data/json/peajes.json`](data/json/peajes.json) | The tolls with all their current tariffs in the `tarifas` field. |
| [`data/json/peajes_con_historial.min.json`](data/json/peajes_con_historial.min.json) | The same plus each toll's history in the `historial` field, minified. |
| [`data/json/tarifas_historicas.json`](data/json/tarifas_historicas.json) | The history as a flat list. |
| [`data/json/categorias.json`](data/json/categorias.json) | The categories. |
| [`data/sql/peajes.sql`](data/sql/peajes.sql) | Tables `peajes`, `categorias`, `tarifas_actuales` and `tarifas_historicas` with their rows. Standard SQL, tested on SQLite and PostgreSQL. |
| [`data/excel/peajes.xlsx`](data/excel/peajes.xlsx) | Four sheets. Months (`2014-01`) are stored as text so Excel does not turn them into dates. |
| [`data/geojson/peajes.geojson`](data/geojson/peajes.geojson) | One point per toll with coordinates. GitHub renders it as a map. |
| [`datapackage.json`](datapackage.json) | Description of the CSV files (Frictionless Data Package) and a summary of the figures. |

## Quick use

```js
const URL = "https://cdn.jsdelivr.net/gh/Data-And-Apis/colombia-peajes@1/data/json/peajes_con_historial.min.json";

const tolls = await fetch(URL).then((res) => res.json());
const pipiral = tolls.find((t) => t.nombre === "Pipiral");

console.log(pipiral.tarifas.I); // 29100: what a car pays today
for (const [from, to, amount] of pipiral.historial.I) {
  console.log(from, to, amount); // 2014-01 2014-10 13300 …
}
```

## How often do tariffs change?

Normally **once a year, in January**. Tariffs at INVÍAS tolls and at most ANI concessions are updated on 16 January by the previous year's inflation (CPI); a few contracts use another date. ANI's history bears this out (category I):

- 79% of the tariff changes recorded since 2014 fall in January.
- **2023 was the exception:** the government froze tariffs (Decreto 050 of 2023) and only 31 of 125 tolls changed.
- **2024 and 2025 had two rises** to recover the postponed increase: 98 of 128 tolls changed twice or more in 2024 (January and August) and 74 of 129 in 2025 (January and April).
- **2026 went back to normal:** 118 of 123 tolls changed, each of them once (data to May).

The history is monthly, so a change on 16 January shows as January.

## Things to know

- **INVÍAS's tariff can be out of date for tolls INVÍAS does not run.** For all 101 ANI tolls that appear in both lists, INVÍAS's figure differs from ANI's current tariff, so those tolls carry ANI's. INVÍAS's list is used only when a toll is not in ANI's table: 59 tolls, 24 of which INVÍAS does not run. Always read `fuente_tarifa` (`ani` or `invias`).
- **ANI's table is not live either.** It was last updated on 2 September 2026. The next general adjustment is expected on 16 January 2027.
- **The history comes from ANI only.** Of the 50 tolls INVÍAS runs, 36 have history because they are or were in ANI's data; the other 14 have none.
- **The history ends in May 2026.** ANI publishes it about every six months.
- **An amount of 0 is what ANI reported for that month:** the toll did not charge, or there was no figure. For example, 102 of the 103 tolls show zero in April 2020, when toll collection was suspended nationwide because of the pandemic.
- **Departmental and municipal tolls:** only the ones INVÍAS includes in its list. This is not a full inventory of those.
- The 25 tolls only ANI publishes have no coordinates.

## Need the toll cost of a route?

This repository lists the tolls. The [Colombia Routes and Tolls API](https://dataandapis.com/apis/colombia-routes?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) answers the next question: what the tolls cost from one city to another for a given vehicle.

- **More than 10,000 freight routes** between municipalities, with the distance by kind of terrain and each route's tolls in the order they come.
- **Total toll cost by vehicle class:** car, bus and trucks from two to six axles.
- **The Ministry of Transport's tariffs**, updated with each release by the ministry, most months.
- **Lookup of a toll by id, tolls near a coordinate and tariff history** without downloading files.

The free plan includes 500 tokens a month and each request costs one token. [Create an account](https://dataandapis.com/sign-up?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) and use the same key on every API.

## Source and licence

The data comes from three datasets published on datos.gov.co under Creative Commons Attribution-ShareAlike 4.0:

- [Tarifas de Peajes ANI](https://www.datos.gov.co/d/7gj8-j6i3), Agencia Nacional de Infraestructura (ANI): current tariff per toll and category.
- [Tráfico Vehicular ANI](https://www.datos.gov.co/d/8yi9-t44c), Agencia Nacional de Infraestructura (ANI): the source of the tariff charged each month. Traffic counts are not included.
- [Peajes](https://www.datos.gov.co/d/68qj-5xux), Instituto Nacional de Vías (INVÍAS): location, operator and tariffs of the tolls on the national road network.

Changes from the sources: ANI's and INVÍAS's records were joined into one toll; names in capitals were converted to mixed case; the monthly history was collapsed into periods; coordinates were rounded to six decimals; "Por Definir" texts were left empty; one repeated INVÍAS row (Supía) was removed; and phone numbers and links to photos and data sheets were left out (the server they point to no longer answers).

This dataset is distributed under the same licence, [CC BY-SA 4.0](LICENSE). You may use it in personal and commercial projects. If you redistribute it or publish a modified version, credit the source and keep the licence:

> Source: ANI and INVÍAS, datos.gov.co. Compiled by Data and APIs (dataandapis.com).

This repository is not an official publication of ANI or INVÍAS. Before a trip, confirm the tariff with the toll's operator.

Maintained by [Data and APIs](https://dataandapis.com?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes).
