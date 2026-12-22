# Anticipos (provisión de fondos) en CARTERA y error 327 al anular su devolución

- Fecha: 2026-12-22 · Origen: chat Cowork / soporte cartera · Autor: Toni
- Destino probable: `skills/a3rp-modelo-datos-sql/docs/esquema/tesoreria/CARTERA.md`
- Versión: a3ERP 15.0.0.0 (A-18)
- Alcance: un único caso real, un anticipo de **proveedor** en una BD de cliente. No repetido en otra BD.

## Hallazgos

### Dónde está el anticipo y qué campo es cada dato de la ficha

- [verificado] Los anticipos de proveedor (ventana "Edición de Provisión fondos") se guardan en `CARTERA`, con `ANTICIPO = 'A'` y `COBPAG = 'P'` — cómo se verificó: SQL sobre el registro, comparado con la ficha en pantalla (un solo registro).
- [verificado] Correspondencia ficha → columna — cómo se verificó: misma comparación:

| Ficha / listado | Columna |
|---|---|
| Proveedor | `CODPRO` (alineado a la derecha con espacios: comparar con `LTRIM(RTRIM())`) |
| Importe | `IMPORTE` / `IMPORTEMON` |
| A cuenta | `IMPACUENTA` / `IMPACUENTAMON` |
| Devuelto | `IMPORTEDEVANT` |
| Consumido | `CONSUMIDO` (`T`/`F`) |
| Referencia | `REFERENCIA` |
| Observaciones | `OBSERVACIONES` |
| Doc. pago | `DOCPAG` |
| Última columna del listado de cartera | `NUMCARTERA` |

- [hipótesis] `FECHADEVANT` es la fecha de la devolución del anticipo — deducido del nombre y de que estaba informada en el anticipo devuelto; la fecha no aparece en la ficha.
- [verificado en una sola prueba] La devolución parcial sumó el importe devuelto también en `IMPACUENTA`, y el listado mostraba "Anticipo (Parcialmente consumido)". Que no hubiera además un consumo real no quedó demostrado por SQL (ver Dudosos), aunque los dos importes coincidían. Al calcular el pendiente (`IMPORTE - IMPACUENTA`) no hay que restar además `IMPORTEDEVANT`.
- [verificado] En 7 anticipos de proveedor sin consumir de esa BD, `IMPACUENTA`, `IMPACUENTAMON` e `IMPORTEDEVANT` valen `0`; `FECHADEVANT` está vacía en 6 y con fecha en 1 — cómo se verificó: SQL. Que esa fecha venga de una devolución anulada desde el programa es [hipótesis].

### Error "327: El asiento no existe" al pulsar "Anular devolución"

- [verificado en una sola prueba] Síntoma: el botón "Anular devolución" falla con el error 327 en un anticipo con "Repercusiones contables" desmarcado — cómo se verificó: captura de pantalla en a3ERP.
- [hipótesis] Causa: a3ERP intenta borrar un asiento que no se generó por estar desmarcadas las repercusiones contables. Coherente con la solución, pero no trazado con Profiler.
- [verificado en una sola prueba] Solución aplicada:
  1. Comprobar que lo "a cuenta" corresponde solo a la devolución (`IMPACUENTA = IMPORTEDEVANT`) y que no hay efectos que consuman el anticipo. **Buscar los enlaces por `NUMCARTERA` además de por `IDCARTERA`** (ver Dudosos).
  2. En transacción y con copia del registro, sobre ese `IDCARTERA`: `IMPACUENTA = 0`, `IMPACUENTAMON = 0`, `IMPORTEDEVANT = 0`, `FECHADEVANT = NULL`.
  3. En a3ERP, actualizar la provisión con "Repercusiones contables" marcado: genera el asiento del anticipo.
  4. Consumir el anticipo en la factura; el mayor quedó cuadrado.
- [verificado en una sola prueba] El paso 3 fue necesario: el `UPDATE` por sí solo no genera el asiento del anticipo — cómo se verificó: lo confirmó Toni tras resolverlo en a3ERP.

## Dudosos (no aplicar sin comprobar)

- **Enlaces del anticipo:** en el caso se buscó el `IDCARTERA` del anticipo en `PADREANTI`, `PADREDEV`, `PADREDEV2` e `IDANTICIPOORIGEN`, y no salió nada. Esa búsqueda no es concluyente: según la ficha, `PADREDEV` guarda el `NUMCARTERA`, no el `IDCARTERA`. A qué apunta `PADREANTI`: no comprobado (se puede ver en un anticipo ya consumido).
- `NUMAPUNTE` estaba vacío en el anticipo sin asiento. La ficha lo documenta como asiento del cobro; que en un anticipo sea el asiento del pago, y que se rellene al activar las repercusiones: no comprobado.
- `APUCON` estaba informado en el anticipo antes de activar las repercusiones contables, aunque faltaba el asiento. No se comprobó si ese número existía en el diario ni qué valor tomó después. **`APUCON` con valor no prueba que exista el asiento.**
- `PAGADO = 'T'` con `CONSUMIDO = 'F'`: parece indicar que el anticipo está pagado al proveedor, no consumido (no comprobado).
- Anticipos de cliente (`COBPAG = 'C'`): no comprobado que se comporten igual.

## Correcciones a lo existente

- `CARTERA.md`, fila `IMPACUENTA`: hoy solo dice que quedó a 0 en el cobro parcial. Ampliar: en anticipos es el importe "A cuenta" de la ficha e incluye lo devuelto (una sola prueba).
- `CARTERA.md`, tabla de columnas: añadir `ANTICIPO = 'A'` (anticipo) e `IMPORTEDEVANT`, que no figuran.
- Sin contradicciones con lo ya escrito.
