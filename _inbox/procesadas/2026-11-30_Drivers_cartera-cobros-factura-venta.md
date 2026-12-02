# Cartera de cobros (CARTERA) y su relación con la factura de venta (CABEFACV)
- Fecha: 2026-11-30 · Origen: chat Cowork / proyecto Drivers (exportación diaria de facturas con estado de cobro) · Autor: Toni Salvadó
- Destino probable:
  - Nueva ficha `skills/a3rp-modelo-datos-sql/docs/esquema/cartera/CARTERA.md` (o en `facturacion/`).
  - Fichas nuevas `__AGRUPACIONES`, `__REMESAS`, `DOCUPAGO` / `FORMAPAG`.
  - Ampliar `facturacion/Facturas.md` y la ficha de `BANCOS` si existe.
  - Añadir el módulo cartera al catálogo de `skills/a3rp-modelo-datos-sql/SKILL.md`.
- Evidencia: SELECT sobre una BD de pruebas (empresa demo de a3ERP v15) hecho por Claude Code el 26 y el 27/11/2026, informe interno del proyecto, y lectura de las definiciones de las vistas de a3ERP con `OBJECT_DEFINITION`. Todo **verificado en una sola BD de pruebas**; falta contrastarlo con una BD de cliente real.

## Hallazgos

### Relación factura ↔ efectos
- [verificado] Los efectos de una factura de venta están en `CARTERA` con `PROCEDE='FV'` y `PROCEDEID = CABEFACV.IDFACV`. También coincide `CABEFACV.NUMCARTERA = CARTERA.NUMCARTERA` en todos los efectos de venta de la BD de pruebas. Cómo se verificó: cruce SQL de las dos claves.
- [verificado] `CARTERA` mezcla cobros y pagos. Se distinguen por `COBPAG` (`'C'` cobro, `'P'` pago; las compras vienen con `PROCEDE='FC'`). Hay que filtrar siempre `COBPAG='C'` para clientes.
- [verificado] Hay efectos de cobro sin factura (`PROCEDE=''`): anticipos y efectos manuales.
- [verificado] Las facturas al contado (`FORPAG='C'`) **también generan efectos** en cartera.
- [verificado] Las facturas en borrador (`BORRADOR=1`) y las de total 0 no tienen cartera.

### Estado del efecto
- [verificado] `PAGADO`: `'T'` cobrado (`FECHAEFECTIVA` = fecha de cobro), `'F'` pendiente, `'D'` devuelto (`FECHADEVOL`, `IMPDEVOL`).
- [verificado] **`IMPORTECOB` no es el importe cobrado.** En efectos devueltos y agrupados vale lo mismo que `IMPORTE` aunque no se haya cobrado. Para el importe cobrado de una factura hay que sumar `IMPORTE` de los efectos `'T'`, resolviendo antes las agrupaciones (ver abajo).
- [verificado] `CARTERA.IMPAGADO` (money) **no es una marca de impagado**: guarda el importe devuelto que arrastra el efecto regenerado. La marca está en `ESIMPAGADO='T'` / `FECHAIMPAGADO`, y la de dudoso cobro en `ESDUDOSOCOBRO='T'` / `FECHADUDOSOCOBRO`. Esto último se ha deducido de las vistas `DudosoCobro` y relacionadas; en la BD de pruebas no había ningún caso con datos.
- [verificado] `NUMVEN` es el nº de vencimiento dentro de la factura. Las devoluciones crean efectos con `NUMVEN` correlativo, así que para contar los vencimientos originales hay que filtrar `PADREDEV = 0`.
- [verificado, CORREGIDO 30/11 tarde] Al cobrar un efecto, `CARTERA.CODBAN` **pasa a ser el banco elegido en el diálogo de cobro** (prueba: cobro con un banco distinto del que tenía el efecto; `CODBAN` cambió y coincide con la cuenta 57x del asiento enlazado por `CARTERA.NUMAPUNTE`). La coincidencia con el banco habitual del cliente que se vio antes era casual. En los remesados, el banco sale de `__REMESAS.CODBAN`.

### Devoluciones
- [verificado] Al devolver un efecto, el original queda en `PAGADO='D'` y a3ERP crea un efecto sustituto en la misma `CARTERA` con:
  - `PADREDEV` = `NUMCARTERA` del original.
  - `PADREDEV2` = `NUMVEN` del efecto devuelto.
  - `IMPAGADO` = importe devuelto.
- [verificado] El original se queda en `'D'` aunque después se recobre el sustituto: la marca `'D'` no indica que haya algo pendiente.
- [verificado] El sustituto puede volver a devolverse, formando cadenas D → D → T. Una factura puede pasar por varias remesas por las re-remesas tras devolución.

### Agrupaciones
- [verificado] Los efectos originales agrupados llevan `PADREAGRU` = `__AGRUPACIONES.NUMAGRU`.
- [verificado] Los efectos agrupados quedan en `PAGADO='T'` **sin `FECHAEFECTIVA` aunque la agrupación no se haya cobrado.** El efecto que se cobra o se remesa es el de la agrupación: `CARTERA` con `PROCEDE='AG'` y `PROCEDEID = NUMAGRU`. Si se mira solo `PAGADO` de los efectos de la factura, la factura aparece como cobrada sin estarlo.
- [verificado] El número de agrupación que ve el usuario es `__AGRUPACIONES.NUMDOCAGR`. El importe total está en `__AGRUPACIONES.IMPORTE`.
- [hipótesis] Cómo quedan los originales cuando la agrupación se cobra (si reciben `FECHAEFECTIVA`, por ejemplo). En la BD de pruebas no había ninguna agrupación cobrada.

### Remesas
- [verificado] `CARTERA.PADREREME` = `__REMESAS.IDREMESA`. El número visible es `__REMESAS.NUMDOC`. La remesa tiene `PAGADO`, `TIPOCOBRO`, `TIPOMANDATO` y `CODBAN` (→ `BANCOS`).
- [verificado] No se ha encontrado un campo que distinga una remesa al descuento de una de gestión de cobro. `CARTERA.ENRIESGO` estaba siempre a `'F'` en la BD de pruebas (no comprobado con un banco con control de riesgo).

### Cabecera de factura (ampliación de `facturacion/Facturas.md`)
- [verificado] `BASE = Σ BASEIVA1..6`, `TOTIVA = Σ TOTIVA1..6` y `TOTDOC = TOTAPAGAR`. `BASE + TOTIVA + TOTREC − TOTIRPF` puede no coincidir con `TOTDOC` por suplidos o por redondeos de 0,01.
- [verificado] Rectificativas: `RECTIFICATIVA='T'`, `IDRECTIFICADA` → `CABEFACV.IDFACV` de la factura rectificada, `TIPORECTIFICACION` y motivo (p. ej. `R4`). Una factura con total negativo puede tener `RECTIFICATIVA='F'` y `IDRECTIFICADA` vacío (abono hecho sin la opción de rectificar). Para detectar abonos, mirar `TOTDOC < 0` **o** `RECTIFICATIVA='T'`.
- [verificado] `CABEFACV.NIFCLI` es una copia del NIF en el momento de la factura y puede diferir del NIF actual del maestro (`CLIENTES.NIFCLI`).
- [verificado] Ni `CABEFACV` ni `CARTERA` tienen campos de auditoría (fecha de modificación). `REPLOG` registra altas, modificaciones y bajas de `CABEFACV` con fecha, pero no de `CARTERA`, y solo si el log de replicación está activo.

### Maestros relacionados
- [verificado] `DOCUPAGO` es el documento o medio de pago (código + `DESCDOC`: COMP, E, L, LA, P, R, T, TR…). `FORMAPAG` es la condición de pago (`DESCFOR`: contado, 30 días, 30-60…). En la factura son `CABEFACV.DOCPAG` y `CABEFACV.FORPAG`.
- [verificado] `BANCOS` guarda el IBAN troceado. IBAN completo = `IBAN + COD2BAN + AGEBAN + DIGCONT + NUMCUE`.
- [documentado] Vistas de a3ERP útiles para entender la lógica de cartera (leídas con `OBJECT_DEFINITION`): `Cobrados`, `Cobros`, `Agrupaciones`, `Agrupados`, `RemesadosC`, `DudosoCobro`, `EfectosClientes`, `EnCartera`.
- [verificado] Los códigos `CHAR` vienen rellenados con espacios (hacer `TRIM`), y varios identificadores (`IDFACV`, `NUMDOC`…) son `money`, como ya dice `Facturas.md`.

### Sin determinar (para una próxima captura)
- [hipótesis] Cómo registra a3ERP un **cobro parcial** (si parte el efecto, si usa `IMPACUENTA` / `IMPORTECOB`). En la BD de pruebas no había casos.
- [hipótesis] Cómo se registra el **confirming**. No existía como documento de pago en la BD de pruebas.
- [hipótesis] El banco real de cobro de un efecto no remesado podría obtenerse del asiento contable del cobro (contrapartida 57x). No comprobado; falta ver si `CARTERA` guarda el enlace al asiento.

## Correcciones a lo existente
- Ninguna detectada: la base aún no tenía ficha de `CARTERA`. `facturacion/Facturas.md` no contradice nada de lo anterior; solo se amplía (relación con cartera, rectificativas, `NIFCLI` congelado, sin campo de auditoría).
