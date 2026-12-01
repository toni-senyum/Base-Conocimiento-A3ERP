# Cartera de cobros: casos verificados con pruebas en a3ERP (cobro parcial, agrupación cobrada, gastos, rectificativas, remesas)
- Fecha: 2026-11-30 · Origen: chat Cowork / proyecto Drivers · Autor: Toni Salvadó
- Destino probable:
  - `skills/a3rp-modelo-datos-sql/docs/esquema/tesoreria/CARTERA.md` (correcciones y ampliación).
  - Fichas nuevas `tesoreria/__REMESAS.md` y `tesoreria/__AGRUPACIONES.md`.
  - `facturacion/Facturas.md` (rectificativas).
- Complementa la nota `2026-11-30_Drivers_cartera-cobros-factura-venta.md` (misma carpeta), cuya línea sobre `CODBAN` ya se corrigió.
- Evidencia: casos creados a mano en a3ERP v15 sobre una BD demo (desde la aplicación, nunca por SQL) y comprobados después por SELECT con Claude Code. **Cada caso es una sola prueba**, salvo donde se indica un cruce sobre toda la tabla.

## Hallazgos

### Cobro parcial
- [verificado en una sola prueba] El diálogo de cobro («Datos de la operación») tiene estos campos:
  - Fecha de operación y fecha valor.
  - Banco y cuenta de cobro (57x).
  - Cuenta de riesgo y casilla «Al descuento».
  - Importe del efecto, editable.
  - Gastos y comisiones, con sus cuentas.
  - Analítica.
  - Casilla «Repercusiones contables».
- [verificado en una sola prueba] Si se cobra solo una parte del importe, a3ERP **parte el efecto sin preguntar**:
  - La fila original queda cobrada (`PAGADO='T'`) por el importe cobrado y **conserva su `IDCARTERA` y su `NUMVEN`**.
  - Se crea una fila nueva pendiente por el resto, con `NUMVEN` correlativo, la misma fecha de vencimiento y `PADREDEV=0`.
  - `IMPACUENTA` queda a 0 en las dos filas.
  - **No hay ninguna columna que enlace la parte pendiente con el efecto del que sale.**
- [verificado sobre toda la tabla] La coincidencia de fecha de vencimiento no sirve para detectar las partes de un cobro parcial: hay facturas con dos vencimientos legítimos en la misma fecha.
- [verificado] Después del cobro parcial sigue cumpliéndose Σ `IMPORTE` de los efectos con `PAGADO<>'D'` = `CABEFACV.TOTDOC`.

### Agrupaciones
- [verificado en una sola prueba] Al cobrar una agrupación **solo cambia el efecto de la agrupación** (`PROCEDE='AG'`): pasa a `PAGADO='T'` con `FECHAEFECTIVA`. Los efectos originales no cambian: siguen en `'T'` sin `FECHAEFECTIVA`. La fecha y el banco del cobro de cada factura agrupada hay que leerlos del efecto `AG` (`PROCEDEID = PADREAGRU`).
- [verificado en una sola prueba] Una factura puede tener efectos en **agrupaciones distintas** (cada efecto lleva su propio `PADREAGRU`) y otros sueltos.
- [verificado sobre toda la tabla] `__AGRUPACIONES.IMPORTE` = Σ `IMPORTE` de los efectos con ese `PADREAGRU`. El nº visible es `NUMDOCAGR`. La única columna de fecha es `FECHA`.

### Banco, asiento, gastos y comisiones
- [verificado en una sola prueba] **CORRECCIÓN:** al cobrar, `CARTERA.CODBAN` **pasa a ser el banco elegido en el diálogo**. En la prueba, un efecto cobrado con un banco distinto del que tenía cambió de banco.
- [verificado sobre toda la tabla] `CARTERA.NUMAPUNTE` enlaza el efecto cobrado con el asiento del cobro. La cuenta 57x de ese asiento coincide con `BANCOS.CUENTA` del `CODBAN` del efecto en todos los cobros directos de la BD.
- [verificado en una sola prueba] Los **gastos** del cobro se guardan en `CARTERA.GASTOS` y las **comisiones en `CARTERA.GCOMISIONES`**. `COMISIONES` sigue a 0 en toda la tabla aunque se introduzcan comisiones.
  - En una agrupación, gastos y comisiones quedan **solo en el efecto `AG`**; los originales no reciben nada.
  - `IMPORTE` e `IMPORTECOB` siguen siendo el importe bruto del efecto.
- [verificado en una sola prueba] Asiento del cobro con «Repercusiones contables»:
  - 430 al haber por el importe.
  - 57x al debe por el importe.
  - 57x al haber por los gastos y otra línea por las comisiones.
  - Las cuentas de gastos y de comisiones al debe.
  
  Es decir, el neto en el banco es el saldo de las líneas 57x, no una sola línea. Las cuentas de gastos y comisiones son las que propone el diálogo; no se ha comprobado de dónde salen.
- [verificado sobre toda la tabla] **Neto ingresado** = `IMPORTECOB − ISNULL(GASTOS,0) − ISNULL(GCOMISIONES,0)`. Coincide con el saldo 57x del asiento en todos los cobros directos y efectos `AG` cobrados de la BD (pocos con gastos o comisiones distintos de 0).
- [hipótesis] Qué guardan `COMISIONES`, `OTROS` e `INTERESES`, y dónde se guardan los gastos de una remesa: no comprobado.

### Fechas
- [verificado] **Gotcha:** hay efectos **pendientes** con `FECHAEFECTIVA` informada, heredada del efecto anterior (vistos en efectos de una remesa pendiente tras una re-remesa). No usar `FECHAEFECTIVA` como fecha de cobro sin comprobar `PAGADO` y el estado de la remesa o agrupación.

### Remesas
- [verificado sobre toda la tabla] `__REMESAS.IMPORTE` = Σ `IMPORTE` de todos los efectos con ese `PADREREME`, incluidos los devueltos. Puede incluir efectos sin factura.
- [verificado, `INFORMATION_SCHEMA`] Columnas de fecha de `__REMESAS`: `FECHA` (no nulable), y `FECHAEFECTIVA`, `FECHAVALOR` y `FECHAGENSM` (nulables). `FECHAEFECTIVA` está informada en las remesas cobradas.
- [verificado en la BD demo] Ninguna agrupación estaba remesada: no se sabe cómo queda un efecto `AG` remesado.

### Clave de CARTERA
- [verificado, `sys.indexes`] La PK de `CARTERA` es `IDCARTERA` (tipo `money`, como otros identificadores). `NUMCARTERA`+`NUMVEN` también es único (índice).
- [verificado] `PADREDEV` del efecto sustituto de una devolución = `NUMCARTERA` del devuelto, y `PADREDEV2` = su `NUMVEN`. Comprobado por SQL en la exploración; corrige el «no está claro» de la ficha.

### Confirming
- [verificado en una sola prueba] Un documento de pago de confirming creado en a3ERP (Maestros › Documentos de pago) **no tiene ninguna opción especial**. En cartera es un efecto normal y solo se distingue por el código de `DOCPAG`.

### Rectificativas y abonos (`facturacion/Facturas.md`)
- [verificado en una sola prueba] Un abono creado con la opción «rectificar» desde la factura queda con `RECTIFICATIVA='T'`, `TIPORECTIFICATIVA='FACTURA'`, `TIPORECTIFICACION='A'` y `IDRECTIFICADA` = `IDFACV` de la original. Un abono hecho a mano (factura con importe negativo) no marca nada.
- [verificado en una sola prueba] a3ERP **no compensa** el abono con la factura rectificada: el abono genera su propio efecto negativo pendiente y la factura conserva su pendiente.

## Correcciones a lo existente (`tesoreria/CARTERA.md`)
- Cabecera: «cobro parcial, confirming, varias agrupaciones por factura **no están comprobados**» → ahora sí están comprobados, una prueba de cada (ver arriba). Siguen sin comprobar el impagado y la remesa al descuento.
- Gotcha «Efectos agrupados … no probado cobrando la agrupación» → comprobado: al cobrar la agrupación solo cambia el efecto `AG`.
- Gotcha «`CARTERA.CODBAN` y el banco de cobro (no comprobado)» → `CODBAN` pasa a ser el banco elegido al cobrar, y `NUMAPUNTE` enlaza con el asiento (57x = `BANCOS.CUENTA`).
- Gotcha «Devoluciones … a qué columna enlaza `PADREDEV` no está claro» → `PADREDEV` = `NUMCARTERA` del devuelto.
- Tabla de columnas: añadir `GASTOS`, `GCOMISIONES` (y que `COMISIONES` no se usa en la prueba), `NUMAPUNTE` e `IMPACUENTA`. Indicar que `IDCARTERA` es la PK.
