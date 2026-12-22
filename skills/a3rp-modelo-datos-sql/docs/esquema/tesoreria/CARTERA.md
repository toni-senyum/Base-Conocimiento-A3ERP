# Tabla: CARTERA (vencimientos/efectos) y su relación con facturas, agrupaciones y remesas

**Módulo A3ERP**: Tesorería
**Tipo de objeto**: TABLE (`BASE TABLE`, confirmado en `INFORMATION_SCHEMA.TABLES`). Tipos y nulabilidad: solo los que figuran en la tabla de columnas (el resto no se recogió).
**Descripción**: una fila por efecto (vencimiento) de cobro o pago. Una factura de venta genera uno o varios.

Verificado por SELECT en una BD demo de a3ERP (proyecto Drivers, 2026-11). Es una BD de demostración con pocos datos. Los casos cobro parcial, cobro de agrupación (con gastos y comisiones), varias agrupaciones por factura, confirming y abono por «rectificar» se crearon a mano desde a3ERP v15 y se comprobaron por SELECT, **una sola prueba de cada uno** (verificado en proyecto Drivers, 2026-11). Siguen **sin comprobar** el impagado y la remesa al descuento.

## Columnas relevantes

| Columna | Notas |
|---|---|
| IDCARTERA | Clave primaria (`PK_CARTERA`, `money`, no nulable, verificado en `sys.indexes` e `INFORMATION_SCHEMA`) |
| COBPAG | `C` cobro (clientes) / `P` pago (proveedores): la tabla mezcla ambos |
| PROCEDE / PROCEDEID | Origen del efecto. `FV` = factura de venta (`PROCEDEID` = `CABEFACV.IDFACV`), `FC` = factura de compra (inferido de la documentación del proyecto, no consultado), `AG` = efecto propio de una agrupación (`PROCEDEID` = `__AGRUPACIONES.NUMAGRU`). Había también filas con `PROCEDE` vacío |
| NUMCARTERA / NUMVEN | Nº de cartera de la factura (común a todos sus efectos) y nº de vencimiento dentro de ella |
| PAGADO | `T` cobrado, `F` pendiente, `D` devuelto |
| FECHA / FECHAEFECTIVA | Fecha de vencimiento / fecha de cobro |
| IMPORTE / IMPORTECOB | Importe del efecto / importe cobrado (ver gotchas) |
| PADREAGRU | → `__AGRUPACIONES.NUMAGRU` (el efecto está agrupado) |
| PADREREME / NUMREME | `PADREREME` → `__REMESAS.IDREMESA`; el nº visible de la remesa es `__REMESAS.NUMDOC` |
| PADREDEV / PADREDEV2 | Cadena de devoluciones (ver gotchas) |
| IMPDEVOL / FECHADEVOL / TIPODEVOL | Datos de la devolución |
| ESIMPAGADO / ESDUDOSOCOBRO | Marcas `T`/`F`. En la BD demo `ESIMPAGADO` era `F` en todos los efectos |
| DOCPAG / CODBAN | Documento de pago y banco. Al cobrar, `CODBAN` pasa a ser el banco elegido en el diálogo de cobro (ver gotchas) |
| NUMAPUNTE | Asiento del cobro. Su cuenta 57x coincidió con `BANCOS.CUENTA` del `CODBAN` del efecto en todos los cobros directos de la BD demo |
| GASTOS / GCOMISIONES | `money`, nulables. Gastos y comisiones introducidos en el cobro. **Las comisiones van en `GCOMISIONES`**: `COMISIONES` (`money`, nulable) siguió a 0 en toda la tabla aunque se introdujeran comisiones |
| IMPACUENTA | `money`, nulable. Quedó a 0 en el cobro parcial probado. En anticipos es el «A cuenta» de la ficha e incluye lo devuelto (ver «Anticipos de proveedor») |
| ANTICIPO | `A` = anticipo (visto en anticipos de proveedor) |
| IMPORTEDEVANT | En anticipos, el «Devuelto» de la ficha |

## Relaciones

| Columna | Tabla relacionada | Tipo de relación |
|---|---|---|
| PROCEDEID (con `PROCEDE='FV'`) | `CABEFACV.IDFACV` | Inferida; enlazó todos los efectos de factura de la BD demo. `IDFACV` y `NUMCARTERA` **no** son el mismo valor, pero enlazar por `CABEFACV.NUMCARTERA = CARTERA.NUMCARTERA` da la misma factura que por `PROCEDEID` en todos los efectos de factura |
| PADREAGRU | `__AGRUPACIONES.NUMAGRU` | Confirmada por los importes en la BD demo (cada agrupación suma los efectos que la tienen en `PADREAGRU`); las vistas de a3ERP confirman solo el efecto `AG` |
| PADREREME | `__REMESAS.IDREMESA` | Confirmada por las vistas de a3ERP (`EfectosClientes`, `Cobrados`) |

Vistas de a3ERP sobre `CARTERA` (su `CREATE`/definición se puede leer y sirve de especificación): `EfectosClientes` (cobros sin remesa ni tesorería), `Cobrados`, `Cobros`, `Agrupados`, `Agrupaciones`, `EnCartera`, `RemesablesC`, `RemesadosC`, `DudosoCobro`. P. ej. `Cobrados` = `COBPAG='C' AND PAGADO='T'` con `ANTICIPO` vacío o `C`, sin remesa (`ISNULL(NUMREME,0)=0`), sin agrupación (`ISNULL(PADREAGRU,0)=0`), `ISNULL(TESORERIA,'F')<>'T'` y `ISNULL(ESIMPAGADO,'F')='F'`.

## Notas / gotchas

- **Estado de cobro de una factura** = agregado de sus efectos; no hay un campo en `CABEFACV`.
- **Efectos agrupados**: el efecto original aparece con `PAGADO='T'` e `IMPORTECOB = IMPORTE` y sin `FECHAEFECTIVA`, aunque lo que se cobre sea la agrupación. **CORRIGE (probado cobrando una agrupación, una prueba)**: al cobrarla solo cambia el efecto `AG` (`PAGADO='T'` con `FECHAEFECTIVA`); los originales siguen igual, sin `FECHAEFECTIVA`. La fecha y el banco del cobro de cada factura agrupada se leen del efecto `AG` (`PROCEDEID = PADREAGRU`). Una factura puede tener efectos en agrupaciones distintas (cada efecto con su `PADREAGRU`) y otros sueltos.
- **Cobro parcial** (una prueba): si se cobra solo parte del importe, a3ERP **parte el efecto sin preguntar**. La fila original queda `PAGADO='T'` por el importe cobrado, conservando `IDCARTERA` y `NUMVEN`; se crea una fila nueva pendiente por el resto, con `NUMVEN` correlativo, la misma fecha de vencimiento y `PADREDEV=0`. **Ninguna columna enlaza la parte pendiente con el efecto del que sale.** La fecha de vencimiento no sirve para detectarlo: hay facturas con dos vencimientos legítimos en la misma fecha (verificado sobre toda la tabla). Tras el cobro parcial, Σ `IMPORTE` de los efectos con `PADREDEV=0` sigue igualando `CABEFACV.TOTDOC` en todas las facturas de la BD demo (comprobación hecha después del parcial); con `PAGADO<>'D'` se había comprobado la misma igualdad antes del parcial.
- **Diálogo de cobro («Datos de la operación»)**: fecha de operación y fecha valor, banco y cuenta de cobro (57x), cuenta de riesgo y casilla «Al descuento», importe del efecto (editable), gastos y comisiones con sus cuentas, analítica y casilla «Repercusiones contables».
- **Gastos y comisiones del cobro** (una prueba): `IMPORTE` e `IMPORTECOB` siguen siendo el bruto. En una agrupación, gastos y comisiones quedan solo en el efecto `AG`. Con «Repercusiones contables» el asiento lleva 430 al haber por el importe, 57x al debe por el importe, 57x al haber por los gastos y otra línea 57x al haber por las comisiones, con las cuentas de gastos y comisiones al debe; el neto en el banco es el saldo de las líneas 57x. De dónde salen esas cuentas no se ha comprobado.
- **Neto ingresado** = `IMPORTECOB − ISNULL(GASTOS,0) − ISNULL(GCOMISIONES,0)`: coincide con el saldo 57x del asiento en todos los cobros directos y efectos `AG` cobrados de la BD demo, pero solo dos cobros tenían gastos o comisiones distintos de 0 (un cobro directo con gastos y un efecto `AG` con gastos y comisiones); en el resto la coincidencia no prueba la resta. Qué guardan `OTROS` e `INTERESES` y dónde se guardan los gastos de una remesa: no comprobado.
- **`FECHAEFECTIVA` no es fiable por sí sola**: hay efectos **pendientes** con `FECHAEFECTIVA` informada (vistos, entre otros, en efectos de una remesa pendiente). Que la hereden del efecto anterior tras una re-remesa es una suposición (inferido, no comprobado). Comprobar `PAGADO` y el estado de la remesa o agrupación antes de usarla como fecha de cobro.
- **Confirming** (una prueba): un documento de pago de confirming creado en Maestros › Documentos de pago no tiene ninguna opción especial; en cartera es un efecto normal que solo se distingue por el código de `DOCPAG`.
- **`IMPORTECOB` no equivale a «cobrado»**: en efectos devueltos (`D`) y agrupados vale lo mismo que `IMPORTE`.
- **Devoluciones**: el efecto original queda en `PAGADO='D'` y a3ERP crea efectos nuevos de la misma factura (con `PADREDEV` y `PADREDEV2` apuntando al efecto sustituido). `PADREDEV` es el `NUMCARTERA` de la factura (común a todos sus efectos, también al propio hijo; **no** coincide con ningún `IDCARTERA`) y el efecto devuelto lo identifica el par (`PADREDEV`, `PADREDEV2`) = (`NUMCARTERA`, `NUMVEN`) del efecto con `PAGADO='D'` (verificado en proyecto Drivers, 2026-12; ver «Consulta de verificación»). Por eso el nº de efectos de una factura crece con cada devolución. En la BD demo todos los efectos `D` tenían un sustituto.
- **`CARTERA.CODBAN` y el banco de cobro** — **CORRIGE** lo anterior («banco habitual del cliente», la coincidencia era casual): al cobrar, `CODBAN` **pasa a ser el banco elegido en el diálogo de cobro** (una prueba: un efecto cobrado con un banco distinto del que tenía cambió de banco). `NUMAPUNTE` enlaza con el asiento del cobro y su cuenta 57x coincide con `BANCOS.CUENTA` de ese `CODBAN` en los cobros directos de la BD demo. El banco de un cobro remesado sale de la remesa (`__REMESAS.CODBAN`).
- **`IMPAGADO`** es un importe: en la BD demo es 0 en los efectos originales devueltos y distinto de 0 en efectos con `PADREDEV>0` (sustitutos, tengan `D`, `T` o `F`). La marca de impagado sería `ESIMPAGADO` (no comprobado: valía `F` en todos los efectos y no hay impagados en la BD demo).
- Los borradores (`CABEFACV.BORRADOR=1`) no tenían efectos en la BD demo.
- No se encontraron columnas de auditoría (usuario/fecha de modificación) en `CARTERA` ni en `CABEFACV` (búsqueda por nombre de columna).

## Anticipos de proveedor (provisión de fondos)

Ventana «Edición de Provisión fondos». Un único caso real en una BD de cliente, a3ERP 15.0.0.0 (A-18), no repetido en otra BD (verificado en soporte cartera, 2026-12). Anticipos de cliente (`COBPAG='C'`): no comprobado que se comporten igual.

Se guardan en `CARTERA` con `ANTICIPO='A'` y `COBPAG='P'`. Correspondencia comprobada por SQL contra la ficha en pantalla (un registro):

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

- **Devolución parcial** (una prueba): el importe devuelto se sumó también en `IMPACUENTA` y el listado mostraba «Anticipo (Parcialmente consumido)». Los dos importes coincidían, pero no se descartó por SQL que hubiera además un consumo real. Para el pendiente, `IMPORTE - IMPACUENTA`, sin restar además `IMPORTEDEVANT`.
- En los anticipos de proveedor sin consumir revisados en esa BD, `IMPACUENTA`, `IMPACUENTAMON` e `IMPORTEDEVANT` valían `0`; `FECHADEVANT` estaba vacía en todos menos en uno.

### «327: El asiento no existe» al pulsar «Anular devolución»

Visto una vez, en un anticipo con «Repercusiones contables» desmarcado (captura de a3ERP). La causa no se trazó.

🔴 La solución aplicada escribe directamente en `CARTERA`; se ha probado **una sola vez**:

1. Comprobar que lo «a cuenta» corresponde solo a la devolución (`IMPACUENTA = IMPORTEDEVANT`) y que no hay efectos que consuman el anticipo, buscando los enlaces **por `NUMCARTERA` además de por `IDCARTERA`** (`PADREDEV` guarda el `NUMCARTERA`).
2. En transacción y con copia del registro, sobre ese `IDCARTERA`: `IMPACUENTA = 0`, `IMPACUENTAMON = 0`, `IMPORTEDEVANT = 0`, `FECHADEVANT = NULL`.
3. En a3ERP, actualizar la provisión con «Repercusiones contables» marcado: genera el asiento del anticipo. El `UPDATE` por sí solo no lo genera (según el usuario).
4. Consumir el anticipo en la factura; el mayor quedó cuadrado.

## Consulta de verificación: a qué apunta `PADREDEV`

Una fila por efecto hijo (`PADREDEV>0`), sobre una BD demo de a3ERP v15 (verificado en proyecto Drivers, 2026-12). Solo SELECT.
Un `COUNT(*)` sobre un doble `LEFT JOIN` cuenta filas del join, no efectos (dio «590» y «57 distintos» y se leyó mal como «57 de 590»); por eso se hace con `EXISTS` dentro de una CTE.

```sql
WITH h AS (
 SELECT c.IDCARTERA,
  CASE WHEN EXISTS(SELECT 1 FROM CARTERA p WHERE p.IDCARTERA=c.PADREDEV) THEN 1 ELSE 0 END f_id,
  CASE WHEN EXISTS(SELECT 1 FROM CARTERA p WHERE p.NUMCARTERA=c.PADREDEV) THEN 1 ELSE 0 END f_num,
  CASE WHEN EXISTS(SELECT 1 FROM CARTERA p WHERE p.NUMCARTERA=c.PADREDEV AND p.NUMVEN=c.PADREDEV2) THEN 1 ELSE 0 END f_num_ven,
  CASE WHEN EXISTS(SELECT 1 FROM CARTERA p WHERE p.NUMCARTERA=c.PADREDEV AND p.NUMVEN=c.PADREDEV2 AND p.PAGADO='D') THEN 1 ELSE 0 END f_dev,
  CASE WHEN c.PADREDEV=c.NUMCARTERA THEN 1 ELSE 0 END f_mismo
 FROM CARTERA c WHERE c.PADREDEV>0)
SELECT COUNT(*) hijos, SUM(f_id) es_IDCARTERA, SUM(f_num) es_NUMCARTERA,
       SUM(f_num_ven) es_NUMCARTERA_y_NUMVEN, SUM(f_dev) devuelto_D, SUM(f_mismo) mismo_NUMCARTERA_que_el_hijo
FROM h;
```

| hijos | es_IDCARTERA | es_NUMCARTERA | es_NUMCARTERA_y_NUMVEN | devuelto_D | mismo_NUMCARTERA_que_el_hijo |
|---|---|---|---|---|---|
| 124 | 0 | 124 | 124 | 124 | 124 |
