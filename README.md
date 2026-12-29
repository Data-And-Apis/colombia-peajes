# Peajes de Colombia con tarifas por categoría de vehículo

**203 peajes** de Colombia con su ubicación, su operador y la tarifa vigente por categoría de vehículo, más el **historial de tarifas desde 2014**, en **CSV, JSON, SQL, Excel y GeoJSON**. Los datos son de la ANI y de INVÍAS; aquí están unidos, limpios y listos para usar.

[English version](README.en.md)

- **Tarifa vigente por categoría.** 188 peajes tienen tarifa publicada: 129 peajes con la tabla de tarifas de la ANI, que trae la fecha del último cambio, y 59 peajes con la lista de INVÍAS.
- **Historial desde 2014.** 162 peajes con la tarifa cobrada mes a mes, de enero de 2014 a mayo de 2026. Las 149.944 filas de la fuente quedan resumidas en 18.366 periodos: cada periodo dice desde qué mes y hasta qué mes rigió una tarifa.
- **Ubicación.** 178 con coordenadas, además de la vía, el sector, el código del tramo y el poste de referencia.
- **Todas las categorías.** Las siete estándar (I a VII) y las especiales que publica cada fuente (IE, IIE, EA, EG y otras 48).
- **Un solo listado.** La ANI e INVÍAS nombran distinto el mismo peaje (`TUCURINCA` y `TUCUNICA`, `LA PINTADA` y `PINTADA`). Aquí cada peaje aparece una vez, con el identificador de las dos entidades.
- **Fuente:** ANI e INVÍAS en [datos.gov.co](https://www.datos.gov.co/). Descargado el 28 de diciembre de 2026. La ANI actualizó sus datos el 2 de septiembre de 2026 e INVÍAS el 19 de diciembre de 2026.

## Archivos

| Archivo | Contenido |
|---|---|
| [`data/csv/peajes.csv`](data/csv/peajes.csv) | Un peaje por fila: nombre, estado, administrador, operador, ubicación, coordenadas y tarifa vigente de las categorías I a VII. |
| [`data/csv/tarifas_actuales.csv`](data/csv/tarifas_actuales.csv) | Tarifa vigente por peaje y categoría, incluidas las categorías especiales. |
| [`data/csv/tarifas_historicas.csv`](data/csv/tarifas_historicas.csv) | Historial: peaje, categoría, desde, hasta y valor. |
| [`data/csv/categorias.csv`](data/csv/categorias.csv) | Las categorías y qué vehículos cubre cada una de las estándar. |
| [`data/json/peajes.json`](data/json/peajes.json) | Los peajes con todas sus tarifas vigentes en el campo `tarifas`. |
| [`data/json/peajes_con_historial.min.json`](data/json/peajes_con_historial.min.json) | Lo mismo más el historial de cada peaje en el campo `historial`, sin espacios. |
| [`data/json/tarifas_historicas.json`](data/json/tarifas_historicas.json) | El historial como lista plana. |
| [`data/json/categorias.json`](data/json/categorias.json) | Las categorías. |
| [`data/sql/peajes.sql`](data/sql/peajes.sql) | Tablas `peajes`, `categorias`, `tarifas_actuales` y `tarifas_historicas` con sus datos. SQL estándar. |
| [`data/excel/peajes.xlsx`](data/excel/peajes.xlsx) | Cuatro hojas. Los meses (`2014-01`) van como texto para que Excel no los convierta en fechas. |
| [`data/geojson/peajes.geojson`](data/geojson/peajes.geojson) | Un punto por peaje con coordenadas. GitHub lo muestra como mapa. |
| [`datapackage.json`](datapackage.json) | Descripción de los archivos CSV (Frictionless Data Package) y resumen de cifras. |

Todos los valores están en pesos colombianos (COP).

## Uso rápido

### JavaScript

```js
const URL = "https://cdn.jsdelivr.net/gh/Data-And-Apis/colombia-peajes@1/data/json/peajes_con_historial.min.json";

const peajes = await fetch(URL).then((res) => res.json());
const pipiral = peajes.find((p) => p.nombre === "Pipiral");

console.log(pipiral.tarifas.I); // 29100: lo que paga hoy un automóvil
for (const [desde, hasta, valor] of pipiral.historial.I) {
  console.log(desde, hasta, valor); // 2014-01 2014-10 13300 …
}
```

### Python

```python
import pandas as pd

BASE = "https://raw.githubusercontent.com/Data-And-Apis/colombia-peajes/main/data/csv/"

peajes = pd.read_csv(BASE + "peajes.csv")
historia = pd.read_csv(BASE + "tarifas_historicas.csv")

# Tarifa de un automóvil (categoría I) en agosto de 2024, peaje por peaje
mes = "2024-08"
vigente = historia[(historia["categoria"] == "I") & (historia["desde"] <= mes) & (historia["hasta"] >= mes)]
print(vigente.merge(peajes[["id", "nombre"]], left_on="id_peaje", right_on="id")[["nombre", "valor"]].sort_values("valor"))
```

### SQL

```bash
# PostgreSQL
psql -d mi_base -f data/sql/peajes.sql

# MySQL / MariaDB
mysql --default-character-set=utf8mb4 mi_base < data/sql/peajes.sql

# SQLite
sqlite3 mi_base.db < data/sql/peajes.sql
```

```sql
-- Cómo ha cambiado la tarifa de un automóvil en el peaje Pipiral
SELECT desde, hasta, valor
FROM tarifas_historicas
WHERE id_peaje = 'ani-21' AND categoria = 'I'
ORDER BY desde;

-- Los diez peajes más caros hoy para un automóvil
SELECT nombre, tarifa_i, fuente_tarifa, fecha_ultimo_cambio
FROM peajes
WHERE tarifa_i IS NOT NULL
ORDER BY tarifa_i DESC
LIMIT 10;
```

El archivo se probó en SQLite y en PostgreSQL. Solo usa SQL estándar (`CHAR`, `VARCHAR`, `INTEGER`, `DECIMAL`, llaves foráneas), que MySQL y MariaDB también aceptan.

## ¿Cada cuánto cambian las tarifas?

Lo normal es **un ajuste al año, en enero**. Las tarifas de los peajes de INVÍAS y de la mayoría de las concesiones de la ANI se actualizan el 16 de enero con la inflación (IPC) del año anterior; algunos contratos tienen otra fecha. El historial de la ANI lo confirma (categoría I):

- El 79 % de los cambios de tarifa registrados desde 2014 cae en enero.
- **2023 fue la excepción:** el Gobierno congeló las tarifas (Decreto 050 de 2023) y solo cambiaron 31 de 125 peajes.
- **2024 y 2025 tuvieron dos ajustes** para recuperar el aumento aplazado: 98 de 128 peajes cambiaron dos o más veces en 2024 (enero y agosto) y 74 de 129 en 2025 (enero y abril).
- **2026 volvió a lo normal:** 118 de 123 peajes cambiaron, todos una sola vez (datos hasta mayo).

El historial es mensual: un cambio del 16 de enero aparece en enero. Más contexto en las notas de la ANI sobre [el ajuste del 16 de enero de 2026](https://www.ani.gov.co/w/tarifas-de-peajes-a-cargo-de-la-ani-ser%C3%A1n-actualizadas-a-partir-del-16-de-enero-de-2026) y [el reajuste de 1,8 % por el Decreto 050](https://www.ani.gov.co/w/dando-cumplimiento-al-decreto-050-de-2023-hoy-se-reajustan-en-1-8-tarifas-de-los-peajes).

## Campos

### Peajes

| Campo | Ejemplo | Descripción |
|---|---|---|
| `id` | `ani-21` | Identificador de este conjunto de datos: `ani-` y el id de la ANI, o `invias-` y el código de INVÍAS cuando el peaje no está en los datos de la ANI. |
| `nombre` | `Pipiral` | Nombre del peaje. |
| `estado` | `vigente` | `vigente` (tiene tarifa publicada), `sin_tarifa` (INVÍAS lo lista sin tarifa), `no_operativo` (INVÍAS lo marca como no operativo o siniestrado) o `historico` (solo aparece en el historial de la ANI). |
| `administrador` | `ani` | `invias`, `ani`, `departamento`, `municipio` o `distrito`, según INVÍAS. Los peajes que solo publica la ANI llevan `ani`. |
| `operador` | `COVIANDINA S.A.S.` | Responsable del peaje, texto de INVÍAS. |
| `id_ani`, `codigo_invias` | `21`, `58` | Identificador del peaje en cada fuente. |
| `nombre_ani`, `nombre_invias` | `PIPIRAL`, `PIPIRAL` | El nombre tal como lo publica cada fuente. |
| `ubicacion` | `Vía Villavicencio – Puente Susumuco Km 78+020` | Vía y kilómetro, texto de INVÍAS. |
| `sector` | `Bogotá (El Portal) - Villavicencio` | Sector de la vía, texto de INVÍAS. |
| `sentido` | `Occidente` | Sentido de cobro, texto de INVÍAS. |
| `codigo_tramo` | `4006` | Código del tramo de la red vial nacional. |
| `poste_referencia` | `72+040` | Poste de referencia y metros. |
| `territorial` | `Meta` | Dirección territorial de INVÍAS a la que pertenece. |
| `latitud`, `longitud` | `4.200048`, `-73.72142` | Coordenadas en grados decimales. |
| `esquema_categorias` | `siete` | `siete`, `cinco` u `otro`: cuántas de las categorías I a VII cobra el peaje. |
| `tarifa_i` … `tarifa_vii` | `29100` … `147000` | Tarifa vigente de cada categoría. Vacío si el peaje no tiene esa categoría. |
| `fuente_tarifa` | `ani` | `ani` o `invias`: de dónde sale la tarifa vigente. |
| `fecha_ultimo_cambio` | `2026-01-16` | Último cambio de las categorías I a VII según la ANI. Vacío cuando la tarifa viene de INVÍAS. |
| `historia_desde`, `historia_hasta` | `2014-01`, `2026-05` | Primer y último mes con historial. |

En los archivos JSON las tarifas vigentes van en el objeto `tarifas` (`{ "I": 29100, "II": 57000, … }`), con las categorías especiales incluidas.

### Tarifas actuales

| Campo | Ejemplo | Descripción |
|---|---|---|
| `id_peaje` | `ani-21` | Peaje. |
| `categoria` | `IE` | Categoría tal como la publica la fuente. |
| `valor` | `5400` | Tarifa vigente. |
| `fecha_cambio` | `2025-11-16` | Último cambio de esa tarifa según la ANI. Las categorías especiales suelen tener una fecha distinta de las estándar. |
| `fuente` | `ani` | `ani` o `invias`. |

### Tarifas históricas

| Campo | Ejemplo | Descripción |
|---|---|---|
| `id_peaje` | `ani-21` | Peaje. |
| `categoria` | `I` | Categoría tal como la publica la ANI. |
| `desde` | `2024-08` | Primer mes del periodo, `AAAA-MM`. |
| `hasta` | `2024-12` | Último mes del periodo, `AAAA-MM`. |
| `valor` | `24000` | Tarifa durante el periodo. |

### Categorías

Los peajes colombianos usan dos tablas de categorías. El campo `esquema_categorias` de cada peaje dice cuál aplica.

| Categoría | Peajes con siete categorías | Peajes con cinco categorías |
|---|---|---|
| I | Automóviles, camperos y camionetas | Automóviles, camperos y camionetas |
| II | Buses | Buses y camiones de dos ejes |
| III | Camiones pequeños de dos ejes | Camiones de tres y cuatro ejes |
| IV | Camiones grandes de dos ejes | Camiones de cinco ejes |
| V | Camiones de tres y cuatro ejes | Camiones de seis ejes |
| VI | Camiones de cinco ejes | |
| VII | Camiones de seis ejes | |

Es la correspondencia habitual; cada peaje define sus categorías en su propia resolución, y los que tienen `otro` no siguen ninguna de las dos tablas. Las categorías especiales (las tarifas diferenciales de cada peaje) van con el código que publica la fuente y sin descripción, porque las fuentes no la traen. `EJE ADICIONAL`, `EJE ADICIONAL R` y `EJE GRUA` son columnas de INVÍAS.

## Detalles que conviene saber

- **La tarifa de INVÍAS puede estar desactualizada en los peajes que INVÍAS no administra.** En 101 de los 101 peajes de la ANI que aparecen en las dos listas, la cifra de INVÍAS no coincide con la tarifa vigente de la ANI. Por eso aquí la tarifa de esos peajes es la de la ANI. La lista de INVÍAS se usa solo cuando el peaje no está en la tabla de la ANI: 59 peajes. A 24 de esos 59 no los administra INVÍAS, así que su tarifa puede ser anterior a la vigente. Mira siempre `fuente_tarifa`.
- **La tabla de la ANI tampoco es de hoy.** Se actualizó el 2 de septiembre de 2026 y 121 de los 129 peajes tienen su último cambio en 2026. El siguiente ajuste general se espera para el 16 de enero de 2027.
- **El historial solo viene de la ANI.** De los 50 peajes que administra INVÍAS, 36 tienen historial porque están o estuvieron en los datos de la ANI; los otros 14 no tienen. Las tarifas anteriores de esos peajes están en las resoluciones de INVÍAS, no en datos abiertos.
- **El historial termina en mayo de 2026.** La ANI lo publica más o menos cada seis meses.
- **Un valor 0 es lo que reportó la ANI ese mes:** el peaje no cobró o no hubo dato. Por ejemplo, 102 de los 103 peajes figuran en cero en abril de 2020, cuando el cobro estuvo suspendido en todo el país por la pandemia.
- **Si falta un mes, el periodo se corta.** Un peaje puede tener dos periodos seguidos con el mismo valor separados por meses sin dato.
- **9 peajes son `historico`:** dejaron de aparecer en los datos de la ANI y no están en la lista de INVÍAS. Se conservan por su historial.
- **Peajes departamentales y municipales:** solo están los que INVÍAS incluye en su lista. No es un inventario completo de esos peajes.
- **Los 25 peajes que solo publica la ANI no tienen coordenadas.**
- Los textos de `ubicacion`, `sector`, `sentido` y `operador` van como los escribe INVÍAS.

## ¿Necesitas el costo de peajes de una ruta?

Este repositorio trae los peajes. La [API de Rutas y Peajes de Colombia](https://dataandapis.com/es/apis/colombia-routes?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) responde la pregunta que sigue: cuánto cuesta en peajes ir de una ciudad a otra en un vehículo dado.

- **Más de 10.000 rutas de carga** entre municipios, con la distancia por tipo de terreno y los peajes de cada ruta en el orden en que aparecen.
- **Costo total de peajes por clase de vehículo:** automóvil, bus y camiones de dos a seis ejes.
- **Tarifas del Ministerio de Transporte**, actualizadas con cada publicación del Ministerio, casi todos los meses.
- **Consulta de un peaje por id, peajes cercanos a una coordenada e historial de tarifas** sin descargar archivos.

```bash
curl "https://api-colombia-routes.dataandapis.com/v1/routes?origin=Bogot%C3%A1&destination=Medell%C3%ADn" \
  -H "x-api-key: TU_API_KEY"
```

El plan gratis incluye 500 tokens al mes y cada consulta cuesta un token. [Crea tu cuenta](https://dataandapis.com/sign-up?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) y usa la misma llave en todas las APIs.

### Más datos de Colombia por API

| API | Para qué sirve |
|---|---|
| [Precios de Combustibles](https://dataandapis.com/es/apis/colombia-fuel-prices?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) | Precio de referencia de la gasolina corriente y el ACPM en las principales ciudades. |
| [Geografía de Colombia](https://dataandapis.com/es/apis/colombia-geography?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) | Departamentos, municipios, códigos postales y centros poblados. |
| [Empresas de Colombia](https://dataandapis.com/es/apis/colombia-companies?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) | Consultar una empresa por NIT o por nombre. |
| [Indicadores Económicos](https://dataandapis.com/es/apis/colombia-indicators?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes) | TRM, UVR, IBR, IPC, tasa de usura y más. |

## Fuente y licencia

Los datos provienen de tres conjuntos publicados en datos.gov.co bajo la licencia Creative Commons Atribución-CompartirIgual 4.0:

- [Tarifas de Peajes ANI](https://www.datos.gov.co/d/7gj8-j6i3), Agencia Nacional de Infraestructura (ANI): tarifa vigente por peaje y categoría.
- [Tráfico Vehicular ANI](https://www.datos.gov.co/d/8yi9-t44c), Agencia Nacional de Infraestructura (ANI): de aquí sale la tarifa cobrada cada mes. Las cifras de tráfico no se incluyen.
- [Peajes](https://www.datos.gov.co/d/68qj-5xux), Instituto Nacional de Vías (INVÍAS): ubicación, operador y tarifas de los peajes de la red vial nacional.

Cambios frente a las fuentes: los registros de la ANI y de INVÍAS se unieron en un solo peaje; los nombres en mayúsculas se pasaron a mayúsculas y minúsculas; el historial mensual se resumió en periodos; las coordenadas se redondearon a seis decimales; los textos «Por Definir» se dejaron vacíos; se quitó una fila repetida de INVÍAS (Supía) y no se incluyeron los teléfonos ni los enlaces a fotos y fichas (el servidor al que apuntan ya no responde).

Este conjunto de datos se distribuye bajo la misma licencia, [CC BY-SA 4.0](LICENSE). Puedes usarlo en proyectos personales y comerciales. Si lo redistribuyes o publicas una versión modificada, cita la fuente y conserva la licencia:

> Fuente: ANI e INVÍAS, datos.gov.co. Compilado por Data and APIs (dataandapis.com).

Este repositorio no es una publicación oficial de la ANI ni de INVÍAS. Antes de un viaje, confirma la tarifa con el operador del peaje.

## Versión

**1.0.0** (28 de diciembre de 2026). ¿Encontraste un dato desactualizado o un error? Abre un issue.

Mantenido por [Data and APIs](https://dataandapis.com/es?utm_source=github&utm_medium=dataset&utm_campaign=colombia-peajes).
