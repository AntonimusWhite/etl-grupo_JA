# Trabajos 1 y 2 · Pipeline de ingesta, calidad del dato y modelo dimensional

**Extracción, Transformación y Carga (ETL)** · Máster Universitario en Ciencia de Datos e IA · CUNEF 2026-27
**Grupo:** Juan Jaime Llosa Miguel-Romero · Ariel Nájera Peso

## Dominio y preguntas

Energía, precios y divisas en España entre enero de 2023 y octubre de 2026. Integramos el precio de la electricidad, la demanda eléctrica, el IPC y los tipos de cambio, y los cruzamos por mes (`anio_mes`). Las preguntas se responden en el Trabajo 2 (`10_preguntas_negocio`):

1. ¿Se mueve el IPC del grupo «Vivienda, agua, electricidad, gas y otros combustibles» con el precio medio mensual de la luz (PVPC y spot)?
2. ¿Cómo evoluciona la demanda eléctrica mensual frente al IPC general?
3. ¿Hay relación entre el tipo EUR/USD y el precio spot de la electricidad?
4. ¿Cuántas horas con precio negativo hay cada mes y cómo coinciden con el PVPC?
5. ¿Qué comunidades autónomas tienen más inflación energética en los meses de precio alto?

## Fuentes y licencias

| Fuente | Qué usamos | Formato | Acceso | Licencia / condiciones |
|---|---|---|---|---|
| Red Eléctrica · REData | Precios del mercado (PVPC y spot) y demanda diaria | API REST · JSON | `https://apidatos.ree.es/es/datos/...` (sin clave) · [documentación](https://www.ree.es/es/apidatos) | Datos públicos de REE; se cita la fuente |
| Frankfurter (tipos de referencia del BCE) | Tipos de cambio diarios con base EUR y maestro de monedas | API REST · JSON | `https://api.frankfurter.dev/v1/...` (sin clave) · [documentación](https://frankfurter.dev) | Código bajo licencia MIT; tipos de referencia públicos ([licencia](https://frankfurter.dev/license/)) |
| INE · tabla 76136 | IPC base 2025 por comunidades autónomas y grupos ECOICOP | CSV (`;`) | `https://www.ine.es/jaxiT3/files/t/es/csv_bdsc/76136.csv` | Reutilización permitida citando la fuente ([aviso legal](https://ine.es/dyngs/AYU/index.htm?cid=125)) |

Ninguna fuente necesita credenciales: no hay secretos en el repositorio.

## Cómo ejecutar

1. **Entorno:** Databricks Free Edition, cómputo **Serverless**. Clonar este repositorio como *Git folder* (Workspace → Create → Git folder).
2. **Configuración:** abrir `00_config` y pulsar **Run all**. Crea el esquema `workspace.etl_t1` y los volúmenes `raw` y `ops`. La última celda fallará indicando que faltan los respaldos: es lo esperado.
3. **Respaldos (fallback):** descomprimir `muestras/ETL_T1_respaldos.zip` (3,3 MB) y subir los 5 ficheros, sin cambiarles el nombre, a `/Volumes/workspace/etl_t1/raw/backup/` (Catalog → workspace → etl_t1 → Volumes → raw → backup → Upload to this volume):
   - `ree_precios_mercado_horario_2023-01_2026-10.json`
   - `ree_demanda_diaria_2023-01_2026-10.json`
   - `frankfurter_tipos_cambio_EUR_2023-01_2026-10.json`
   - `ine_ipc_ccaa_grupos_ecoicop_v2_76136.csv`
   - `frankfurter_currencies.json`
4. Volver a ejecutar la última celda de `00_config`: debe mostrar «00_config correcto».
5. Ejecutar en orden, con **Run all**:
   1. `01_extraccion_bronze` (dos veces: la segunda comprueba la idempotencia)
   2. `02_perfilado`
   3. `03_transformacion_silver`
   4. `04_metricas_calidad` (debe terminar con «Todos los controles de calidad superados»)

Si Databricks no tiene salida a Internet, los notebooks usan automáticamente los respaldos y lo registran en la columna `origen = 'fallback'`.

## Parámetros (`00_config`)

| Parámetro | Valor | Para qué sirve |
|---|---|---|
| `CATALOG`, `SCHEMA` | `workspace`, `etl_t1` | Dónde se crean las tablas |
| `FECHA_INI`, `FECHA_FIN` | `2023-01-01`, `2026-10-31` | Periodo que se extrae |
| `USAR_API` | `False` | Carga inicial congelada: lee la foto del T1 desde `raw/backup` (corte 31/10/2026). Con `True` llama a las APIs |

## Estructura del repositorio

```
00_config.ipynb                parámetros, volúmenes y funciones comunes
01_extraccion_bronze.ipynb     APIs y CSV → 5 tablas bronze
02_perfilado.ipynb             perfilado y problemas de calidad
03_transformacion_silver.ipynb 14 reglas, cuarentenas, restricciones y comentarios
04_metricas_calidad.ipynb      métricas antes/después y controles assert
05_config_gold.ipynb           T2 · parámetros del Job, colores y funciones comunes de gold
06_gold_dimensiones.ipynb      T2 · 5 dimensiones (dim_serie_precio como SCD tipo 2)
07_gold_hechos.ipynb           T2 · 4 tablas de hechos y la vista gold_mensual
08_gold_incremental.ipynb      T2 · carga incremental por watermark y MERGE, con prueba de idempotencia
09_calidad_gold.ipynb          T2 · 20 comprobaciones de gold (hace fallar el Job si algo no cuadra)
10_preguntas_negocio.ipynb     T2 · las 5 preguntas en SQL, con gráficos e interpretación
muestras/                      ETL_T1_respaldos.zip (los 5 ficheros de respaldo, < 5 MB)
                               frankfurter_currencies.json (respaldo del maestro de monedas)
docs/                          memorias, diagrama de arquitectura y evidencias del Job
```

## Tablas que genera (`workspace.etl_t1`)

- **Bronze:** `bronze_ree_precios` (115.368), `bronze_ree_demanda` (1.400), `bronze_tipos_cambio` (29.278), `bronze_monedas` (30), `bronze_ipc` (334.880)
- **Silver:** `silver_ree_precios` (67.200), `silver_ree_demanda` (1.400), `silver_tipos_cambio` (40.571), `silver_monedas` (30), `silver_ipc` (83.441)
- **Cuarentena:** `silver_tipos_cambio_cuarentena` (799), `silver_ipc_cuarentena` (1.118), `silver_ree_precios_cuarentena` (0)
- **Calidad:** `perfilado_bronze`, `problemas_calidad`, `calidad_metricas`

Resultado: la calidad media, medida con 9 métricas, pasa del **74,1 %** (bronze) al **99,99 %** (silver).

## Trabajo 2 · Capa gold y orquestación

### Cómo ejecutar

Con bronze y silver ya creados (pasos anteriores), ejecutar en orden con **Run all**: `06_gold_dimensiones` → `07_gold_hechos` → `08_gold_incremental` → `09_calidad_gold` → `10_preguntas_negocio`. `05_config_gold` no se ejecuta solo: lo cargan los demás con `%run`.

### Carga inicial congelada e incremental

Al repetir la carga del T1 vimos que las fuentes cambian con el tiempo (el INE publicó el IPC de noviembre, que antes llegaba vacío). Para que el resultado sea reproducible, la carga inicial usa la foto del T1 (`USAR_API = False`, corte 31/10/2026). Solo `08_gold_incremental` llama a la API: calcula el watermark (última hora cargada), pide a REData el mes siguiente (noviembre de 2026) y lo integra con `MERGE` en bronze, silver y gold. La segunda pasada del mismo lote no inserta ni actualiza nada.

### Modelo dimensional (`workspace.etl_t1`)

- **Dimensiones:** `dim_fecha` (1.461, conformada), `dim_serie_precio` (4, SCD tipo 2 sobre la granularidad de origen), `dim_moneda` (31), `dim_territorio` (21), `dim_grupo_ecoicop` (15). Claves subrogadas `xxhash64` y miembro desconocido `-1`.
- **Hechos:** `fact_precio_electricidad` (68.640, grano serie y hora), `fact_demanda_diaria` (1.400), `fact_tipo_cambio` (40.571), `fact_ipc` (12.880)
- **Vista mensual:** `gold_mensual` (47 meses)

### Job

Job `etl_t2_energia` (serverless), 6 tareas: `01_extraccion_bronze` → `03_transformacion_silver` → `06_gold_dimensiones` → `07_gold_hechos` → `08_gold_incremental` → `09_calidad_gold`.
Parámetros: `catalogo` (`workspace`), `esquema` (`etl_t1`) y `mes_proceso` (vacío = mes siguiente al último cargado).
Definición en `docs/job_t2.yaml`; evidencias en `docs/job_grafo.png`, `docs/job_ejecucion.png` y `docs/describe_history.png`. Diagrama: `docs/arquitectura.png`.

## Entrega

- Trabajo 1: etiqueta `entrega-t1`.
- Trabajo 2: etiqueta `entrega-t2`.

Memorias en `docs/` y en Canvas.
