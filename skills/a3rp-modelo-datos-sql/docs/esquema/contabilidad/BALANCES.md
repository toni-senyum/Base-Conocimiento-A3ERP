# Tabla: __BALANCES (balances definibles) y sus líneas

**Módulo A3ERP**: Contabilidad / Editor de balances definibles
**Tipo de objeto**: TABLE. Tipos y longitudes de `__BALANCES` verificados con `sys.columns` y `sys.types`; tipos, longitudes y nulabilidad de las cuatro tablas, además, con `INFORMATION_SCHEMA.COLUMNS` en una copia de la BD (proyecto FMMC, 2026-12).
**Descripción**: catálogo de balances/cuentas de resultados definibles (PyG normal, abreviada, asociaciones, balance de situación…). Una fila = un balance; sus líneas cuelgan de `__LINEBALANCES`.

Fuente: verificado en proyecto FMMC, 2026-12 (consultas SQL contra dos copias de una BD de cliente).

## `__BALANCES`

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| ID | `int` | No | Identificador interno. **No coincide con el código que ve el usuario** |
| CODIGO | `varchar(8)` | No | Código que se ve en «Editor de balances definibles» (Cód. balance, según el usuario). **Texto con espacios a la izquierda** (`'      20'`): comparar como texto y recortando (`LTRIM`/`RTRIM`). Único en las dos copias consultadas |
| DESCRIPCION | `varchar(200)` | Sí | Nombre del balance |
| APARECEENLISTA, DEFINIDO, EDITABLE, INVERTIRSIGNORES, SALDOENMON | `varchar(1)` | Sí | Indicadores (significado sin comprobar) |

En esas dos copias ID y CODIGO no coinciden (p. ej. ID 28 ↔ CODIGO `20` «Pérdidas y ganancias normal (asociaciones)»; ID 15 ↔ CODIGO `7` «Balance de situación normal»). No asumas que el código sea el ID: resuelve el ID con `SELECT ID, DESCRIPCION FROM __BALANCES WHERE LTRIM(RTRIM(CODIGO)) = ?`.

## Líneas

| Tabla | Columnas vistas en consultas que funcionaron | Notas |
|---|---|---|
| `__LINEBALANCES` | ID, IDBALANCE, NUMLIN, TEXTO, TIPOCALCULO | `IDBALANCE` = `__BALANCES.ID`. `TIPOCALCULO`: `C` = línea de cuentas, `L` = línea calculada con otras líneas (se vieron también valores vacíos/NULL) |
| `__LINEBALANCECUENTAS` | IDLINEABALANCE, IDBALANCE, CUENTADESDE, SIGNO | `IDLINEABALANCE` = `__LINEBALANCES.ID`. `CUENTADESDE` es un **prefijo** de cuenta (inferido: los valores vistos son de 3 dígitos, p. ej. `706`, y se compararon con `LIKE`; se usó con `LTRIM`/`RTRIM`). **No existe la columna `CUENTAHASTA`** (error 207, verificado en una sola prueba) |
| `__LINEBALANCEOP` | IDLINEABALANCE, IDLINEABALANCEREF, SIGNO | Operandos de las líneas `L`: `SIGNO` y `IDLINEABALANCEREF` → `__LINEBALANCES.ID` de la línea referenciada, de la que se toma su `NUMLIN` |

Tipos y nulabilidad de las tablas de líneas (`INFORMATION_SCHEMA.COLUMNS`; `varchar(1)` salvo indicación; `Sí` = admite NULL):

| Tabla | No admiten NULL | Admiten NULL |
|---|---|---|
| `__LINEBALANCES` | `ID` int, `IDBALANCE` int | `IDPARENT` int, `NUMLIN` int, `INDENTACION` int, `NUMERADOR` varchar(20), `TEXTO` varchar(150), `TIPOCALCULO`, `SIGNO`, `CUENTAS` varchar(300), `OPERACION` varchar(300), `FUENTE` varchar(100), `NOTAS` text, `IMPORTE1`/`IMPORTE2` money, `EVITARDESGLOSE`, `MOSTRARSIEMPRE`, `ORIENTACIONTEXTO`, `SALTOPAGINA` |
| `__LINEBALANCECUENTAS` | `ID`, `IDBALANCE`, `IDLINEABALANCE` (int); `CUENTADESDE` varchar(12); `SIGNO` | `CONDICION` (se vio el valor `S`; significado sin comprobar) |
| `__LINEBALANCEOP` | `ID`, `IDBALANCE`, `IDLINEABALANCE`, `IDLINEABALANCEREF` (int); `SIGNO` | — |

## Relaciones (declaradas o inferidas)

| Columna | Tabla relacionada | Tipo de relación |
|---|---|---|
| `__LINEBALANCES.IDBALANCE` | `__BALANCES.ID` | Inferida (JOIN que funcionó) |
| `__LINEBALANCECUENTAS.IDLINEABALANCE` | `__LINEBALANCES.ID` | Inferida |
| `__LINEBALANCEOP.IDLINEABALANCE` / `IDLINEABALANCEREF` | `__LINEBALANCES.ID` | Inferida |

## Notas / gotchas

- Para saber si un balance es una cuenta de resultados **no basta** con «tiene alguna línea `C` con prefijo 6 o 7»: el balance de situación también tiene una línea `C` («Resultado del ejercicio») con prefijos 6 y 7, y lo mismo ocurre en otros balances de situación.
