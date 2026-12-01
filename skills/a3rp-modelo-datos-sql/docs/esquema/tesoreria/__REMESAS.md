# Tabla: __REMESAS (remesas de cobro)

**Módulo A3ERP**: Tesorería
**Tipo de objeto**: TABLE (no se recogió el tipo de objeto en `INFORMATION_SCHEMA.TABLES`; sí el tipo/nulabilidad de las columnas de fecha)
**Descripción**: cabecera de una remesa. Los efectos que incluye son filas de `CARTERA` con `PADREREME` = `IDREMESA` (ver `CARTERA.md`).

Verificado por SELECT en una BD demo de a3ERP v15 (proyecto Drivers, 2026-11).

## Columnas relevantes

| Columna | Tipo | Nulo | Notas |
|---|---|---|---|
| IDREMESA | ? | ? | Clave a la que apunta `CARTERA.PADREREME` |
| NUMDOC | ? | ? | Número visible de la remesa |
| IMPORTE | ? | ? | = Σ `CARTERA.IMPORTE` de **todos** los efectos con ese `PADREREME`, incluidos los devueltos (verificado sobre toda la tabla). Puede incluir efectos sin factura |
| PAGADO, TIPOCOBRO, TIPOMANDATO | ? | ? | Estado y tipo de cobro de la remesa |
| CODBAN | ? | ? | Banco (→ `BANCOS`). Es el banco de los cobros remesados |
| FECHA | datetime | No | |
| FECHAEFECTIVA | datetime | Sí | Informada en las remesas cobradas |
| FECHAVALOR | datetime | Sí | |
| FECHAGENSM | datetime | Sí | |

## Notas / gotchas

- No se encontró un campo que distinga una remesa al descuento de una de gestión de cobro (`CARTERA.ENRIESGO` estaba siempre a `'F'` en la BD demo; no comprobado con un banco con control de riesgo).
- Dónde se guardan los gastos de una remesa: no comprobado.
- Ninguna agrupación estaba remesada en la BD demo: no se sabe cómo queda un efecto `AG` remesado.
