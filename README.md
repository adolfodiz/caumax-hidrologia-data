# caumax-hidrologia-data

Datos de apoyo de hidrología (España) usados por las apps de Adolfo Díaz
(App-CAUMAX, App-HidroMaps / visor hidrológico). Copia pública en GitHub para
eliminar la dependencia del almacenamiento Cloudflare R2.

## Contenido (19 archivos, ~29 MB)

### Vectoriales (GeoPackage)

| Archivo | Qué es |
|---|---|
| `demarcaciones_hidrograficas.gpkg` | Demarcaciones hidrográficas |
| `red10km.gpkg` | Red de ríos (malla 10 km) |
| `regiones.gpkg` | Regiones hidrológicas (TCEV) |

### Ráster (Cloud Optimized GeoTIFF, leídos por ventana vía HTTP)

| Archivo | Qué es |
|---|---|
| `mdt_COG.tif` | DEM 500 m |
| `dir_COG.tif` | Direcciones de drenaje (flowdir) |
| `i1id_COG.tif` | Índice de intensidad (I1ID) |
| `p0_COG.tif` | Umbral de escorrentía P0 |
| `t2_COG.tif` … `t500_COG.tif` | Precipitación máxima (mm) para T = 2 / 5 / 10 / 25 / 100 / 500 años |
| `q2_COG.tif` … `q500_COG.tif` | Caudal máximo (m³/s) para T = 2 / 5 / 10 / 25 / 100 / 500 años |

## Origen

Datos públicos del CEDEX (cuantiles P_T / Q_T del MOPTMA) y del IGN/CNIG,
preprocesados a formato COG para lectura por ventana. Fuente pública de
referencia: repo `samuelsl27/Caumax_v30_QGIS_4` (los gpkg son idénticos,
verificados por md5).

## Uso

URL base de descarga directa (raw):

```
https://raw.githubusercontent.com/adolfodiz/caumax-hidrologia-data/main/
```

Ejemplo:
`https://raw.githubusercontent.com/adolfodiz/caumax-hidrologia-data/main/p0_COG.tif`

Los ráster COG se leen por ventana (`/vsicurl/` de GDAL), sin descargar el
archivo entero.
