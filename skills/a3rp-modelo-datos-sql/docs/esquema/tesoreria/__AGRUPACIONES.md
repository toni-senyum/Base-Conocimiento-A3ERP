# Tabla: __AGRUPACIONES (agrupaciones de efectos)

**Módulo A3ERP**: Tesorería
**Tipo de objeto**: TABLE (tipo de objeto, tipos y nulabilidad de columnas no recogidos)
**Descripción**: cabecera de una agrupación de efectos de cobro. Los efectos originales llevan `CARTERA.PADREAGRU` = `NUMAGRU`; a3ERP crea además un efecto propio de la agrupación (`CARTERA` con `PROCEDE='AG'` y `PROCEDEID` = `NUMAGRU`), que es el que se cobra o se remesa (ver `CARTERA.md`).

Verificado por SELECT en una BD demo de a3ERP v15 (proyecto Drivers, 2026-11).

## Columnas relevantes

| Columna | Notas |
|---|---|
| NUMAGRU | Clave a la que apunta `CARTERA.PADREAGRU` y `PROCEDEID` del efecto `AG` |
| NUMDOCAGR | Número de agrupación que ve el usuario |
| IMPORTE | = Σ `CARTERA.IMPORTE` de los efectos con ese `PADREAGRU` (verificado sobre toda la tabla, que en la BD demo tiene muy pocas agrupaciones: muestra pequeña) |
| FECHA | Es la **única** columna de fecha. La fecha de cobro está en el efecto `AG` de `CARTERA` |

## Notas / gotchas

- Al cobrar la agrupación solo cambia el efecto `AG`; los efectos originales siguen en `PAGADO='T'` sin `FECHAEFECTIVA` (una prueba, ver `CARTERA.md`).
- Una factura puede tener efectos en agrupaciones distintas.
- Cómo queda un efecto `AG` remesado: no comprobado (ninguna agrupación remesada en la BD demo).
