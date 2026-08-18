# caumax-hidrologia-data

Datos de apoyo de hidrología (España) usados por las apps de Adolfo Díaz
(App-CAUMAX, App-HidroMaps / visor hidrológico, app_IDF). Copia pública en
GitHub para eliminar la dependencia del almacenamiento Cloudflare R2.

## Contenido (25 archivos, ~118 MB)

### Vectoriales (GeoPackage)

| Archivo | Qué es |
|---|---|
| `demarcaciones_hidrograficas.gpkg` | Demarcaciones hidrográficas |
| `red10km.gpkg` | Red de ríos (malla 10 km) |
| `regiones.gpkg` | Regiones hidrológicas (TCEV) |
| `estaciones_Z.gpkg` | Estaciones AEMET Z (63) con parámetros IDF locales |

### Ráster (Cloud Optimized GeoTIFF, leídos por ventana vía HTTP)

| Archivo | Qué es |
|---|---|
| `mdt_COG.tif` | DEM 500 m |
| `dir_COG.tif` | Direcciones de drenaje (flowdir) |
| `i1id_COG.tif` | Índice de intensidad (I1ID) |
| `p0_COG.tif` | Umbral de escorrentía P0 (zonas comunes caumax) |
| `po_extended.tif` | Umbral de escorrentía P0 extendido a toda España (usa la app_IDF) |
| `t2_COG.tif` … `t500_COG.tif` | Precipitación máxima (mm) para T = 2 / 5 / 10 / 25 / 100 / 500 años |
| `q2_COG.tif` … `q500_COG.tif` | Caudal máximo (m³/s) para T = 2 / 5 / 10 / 25 / 100 / 500 años |

### Rásters propios de la app_IDF (modelo local Moncho/Belda/Caselles)

Método de interpolación geográfica de los parámetros locales `n_med` e
`I(to,po)` de la formulación IDF. Se leen por punto (no por ventana completa).

| Archivo | Qué es |
|---|---|
| `nmed_ked_COG.tif` | Exponente n local interpolado por Kriging con Deriva Externa (KED) — punto a > 1 km de estación |
| `itopo_ked_COG.tif` | Intensidad local I(to,po) interpolada por KED |
| `nmed_idw_COG.tif` | Exponente n local interpolado por IDW — punto a < 1 km de estación |
| `itopo_idw_COG.tif` | Intensidad local I(to,po) interpolada por IDW |

Todos los rásters están en ETRS89 / UTM huso 30N (EPSG:25830), tiled, con
compresión DEFLATE y overviews internos (COG-compliant).

## Origen

Datos públicos del CEDEX (cuantiles P_T / Q_T del MOPTMA), del IGN/CNIG (DEM,
flowdir) y de las estaciones AEMET Z. Los rásters KED/IDW de la app_IDF son
interpolaciones derivadas de las estaciones, según el artículo:

> DISTRIBUCIÓN GEOGRÁFICA DEL EXPONENTE n DE LAS CURVAS IDF. APLICACIÓN PARA
> LA PENÍNSULA IBÉRICA — Roberto Moncho, Fernando Belda y Vicente Caselles
> (Universitat de València / AEMET).

Fuente pública de referencia del resto: repo `samuelsl27/Caumax_v30_QGIS_4`
(los gpkg son idénticos, verificados por md5).

## Uso

URL base de descarga directa (raw):

```
https://raw.githubusercontent.com/adolfodiz/caumax-hidrologia-data/main/
```

Ejemplo:
`https://raw.githubusercontent.com/adolfodiz/caumax-hidrologia-data/main/p0_COG.tif`

Los ráster COG se leen por ventana (`/vsicurl/` de GDAL), sin descargar el
archivo entero.
