# Datos de la farmacia interna de la Clínica San Clemente (SysFarm)

Conjunto de datos usado en la tesis «Sistema de pronóstico del consumo de medicamentos basado en regresión por mínimos cuadrados, mínimas desviaciones absolutas y de Poisson para anticipar vencimientos en la farmacia de la Clínica San Clemente» (Universidad Católica Sedes Sapientiae) y en el artículo derivado.

- **Fuente:** Clínica San Clemente S.A.C. (Lima, Perú), registros del sistema SysFarm, publicados con su autorización escrita (correo del gerente general, 4 de diciembre de 2026).
- **Licencia:** [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es). Al usarlos, cite a la Clínica San Clemente como fuente y a la tesis.
- **Origen:** respaldo de la base de producción del 4 de diciembre de 2026, del que solo se extrajeron las tablas de productos, lotes y movimientos.
- **Datos excluidos:** datos personales de pacientes y de trabajadores (usuarios, solicitantes y motivos de los movimientos), guías de salida, precios y proveedores.

## Archivos (`2026-12-03/`)

| Archivo | Filas | Columnas |
|---|---|---|
| `nombres.csv` | 514 | `producto_id`, `nombre` |
| `lotes.csv` | 526 | `producto_id`, `tipo`, `lote_id`, `fecha_ingreso`, `fecha_expiracion`, `stock_actual`, `eliminado`, `eliminado_en_utc` |
| `movimientos.csv` | 6 313 | `producto_id`, `lote_id`, `tipo`, `cantidad`, `fecha`, `fecha_hora_utc` |

## Diccionario de datos

| Columna | Descripción | Tipo |
|---|---|---|
| `producto_id` | Identificador del producto en el sistema | UUID |
| `nombre` | Nombre del producto en el catálogo | Texto |
| `tipo` (lotes) | `MEDICAMENTO` o `DISPOSITIVO_MEDICO`, según el registro del sistema | Texto |
| `lote_id` | Identificador del lote en el sistema | UUID |
| `fecha_ingreso` | Fecha de registro del lote (hora de Lima) | AAAA-MM-DD |
| `fecha_expiracion` | Fecha de vencimiento del lote | AAAA-MM-DD |
| `stock_actual` | Existencias del lote al momento del respaldo (4-12-2026) | Entero, unidades |
| `eliminado` / `eliminado_en_utc` | El lote fue dado de baja y cuándo (UTC) | `true`/`false`; fecha y hora |
| `tipo` (movimientos) | `Ingreso`, `Salida` o `Ajuste` | Texto |
| `cantidad` | Unidades del movimiento; en `Ajuste`, con signo | Entero |
| `fecha` / `fecha_hora_utc` | Fecha del movimiento (hora de Lima) y su marca de tiempo (UTC) | AAAA-MM-DD; fecha y hora |

Los movimientos van del 1 de julio al 4 de diciembre de 2026. La tesis y el artículo usan el periodo de operación continua del 26 de agosto al 3 de diciembre de 2026 (último día completo).

## Reproducir los resultados

Desde la carpeta `ml/` (Python 3.12 con numpy y matplotlib):

    FIN=2026-12-03 python confirmacion.py ../datos/2026-12-03                              # fase de confirmación
    FIN=2026-12-03 python ejecutar.py ../datos/2026-12-03 ../datos/2026-12-03/nombres.csv  # sugerencias y riesgo al 3-12-2026

## Huellas SHA-256

| Archivo | SHA-256 |
|---|---|
| `lotes.csv` | `4a336e1147ae9264cd8afe6790bbfad838c2e7b3ed4bf58269c1e7fda8067f40` |
| `movimientos.csv` | `f58124654a6505f7c4666ed79a44edc9fa426d6f717fb3b1b6488ab0a12b0080` |
| `nombres.csv` | `7d3add8a84553d0ff0e88d1fd4804d6ea55b6e77d5b013062797964e57562769` |
