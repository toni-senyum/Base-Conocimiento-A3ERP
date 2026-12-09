# Tabla: EXPERBAL y BALANCES (capítulos oficiales de balance y PyG)

**Módulo A3ERP**: Contabilidad
**Tipo de objeto**: TABLE (`EXPERBAL`: `BASE TABLE`). Tipos y nulabilidad de las dos tablas con `INFORMATION_SCHEMA.COLUMNS`.
**Descripción**: `BALANCES` es el catálogo de capítulos de los balances y cuentas de resultados oficiales (no confundir con `__BALANCES`, los balances definibles: `BALANCES.md`). `EXPERBAL` relaciona cada capítulo con prefijos de cuenta.

Fuente: verificado en proyecto FMMC, 2026-12 (consultas SQL y definición de la vista contra una copia de una BD de cliente con plan `NPGC`).

## `BALANCES`

| Columna | Tipo | Nulo |
|---|---|---|
| TIPBAL | `varchar(4)` | No |
| CODIGO | `varchar(10)` | No |
| ACTPAS | `varchar(1)` | No |
| TITULO | `varchar(100)` | Sí |
| PREFIJO | `varchar(8)` | Sí |
| INDENTA | `tinyint` | Sí |
| CFCAPITULO, CFTIPO, FORMA, TRATAMIEN | `varchar(1)` | Sí |
| CFGRUPO, CFSUBGRUPO | `int` | Sí |
| CODREG | `varchar(6)` | Sí |
| TODOS | `varchar(255)` | Sí |

Significado de las columnas no comentado: sin comprobar. Se vio que `CODIGO` + `TIPBAL` identifican un capítulo (p. ej. `NPGA` / `A.01`, `NPGN` / `A.05.2`) y que `CUENTAS.NPGA/NPGN/NPGP` guardan ese `CODIGO` (ver `CUENTAS.md`). `CODIGO` + `TIPBAL` único: no comprobado con índice.

## `EXPERBAL`

| Columna | Tipo | Nulo |
|---|---|---|
| TIPBAL | `varchar(4)` | No |
| PLACON | `varchar(4)` | No |
| CUENTA | `varchar(12)` | No |
| ACTPAS | `varchar(1)` | No |
| CODIGO | `varchar(10)` | Sí |
| CODIGOHABER | `varchar(10)` | Sí |

- `CUENTA` es un **prefijo** de cuenta (p. ej. `71`, `73`, `75` para `CODIGO` `A.02`, `A.03`, `A.05`), no una cuenta de detalle.
- Combinaciones `TIPBAL`/`PLACON` vistas: con `PLACON` `PGC`: `BSA`, `BSN`, `BSS`, `PGA`, `PGAN`, `PGN`, `PGS`; con `NPGC`: `NBSA`, `NBSN`, `NBSP`, `NPGA`, `NPGN`, `NPGP`.
- Tiene un trigger `ONINSERTEXPERBAL` (AFTER INSERT); no se estudió su cuerpo.

## Vista `Ape_Estructura_PYG` (definición leída)

- Primera rama: `BALANCES` con `TIPBAL = 'NPGN'` unida a `EXPERBAL` por `CODIGO`, `TIPBAL` y `PLACON = 'NPGC'`, descartando los prefijos que tienen otro más largo dentro de `EXPERBAL`.
- Rama `NOASIG` («Cuentas no asignadas a ningún capítulo»): cuentas de `CUENTAS` con `PLACON = 'NPGC'`, `DETALLE = 'F'`, longitud >= 4 y `CUENTA` entre `'6'` y `'8'` que **ningún prefijo `NPGN` de `EXPERBAL`** cubre (`LIKE`).
- Esta vista no mira `CUENTAS.NPGN`: usa `EXPERBAL`. Hay por tanto dos mecanismos paralelos de «asignación» a capítulos (columnas `NPG*` de `CUENTAS` y prefijos de `EXPERBAL`). Existe también una vista `Ape_Estructura_Balance` con el mismo tipo de rama (solo se vio su nombre).
- Cuál de los dos mecanismos genera el aviso de a3ERP «Cuentas con saldo y sin asignación…» **no está comprobado**.
