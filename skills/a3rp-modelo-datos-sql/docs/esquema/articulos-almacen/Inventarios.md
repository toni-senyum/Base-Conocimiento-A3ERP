# Tablas: CABEINVE, LINEINVE y STOCKALM (inventarios y stock por almacén)

**Módulo A3ERP**: Artículos/Almacén
**Tipo de objeto**: tablas. Nombres de tabla y columnas consultados por SELECT en una BD de pruebas (proyecto RocRoi, 2026-11). **Los tipos de datos NO se verificaron** (solo se vieron valores); no se contrastó con `INFORMATION_SCHEMA`.
**Descripción**: `CABEINVE` = cabecera de inventario (uno por almacén y fecha). `LINEINVE` = sus líneas (una por artículo). `STOCKALM` = stock resultante por almacén y artículo.

## Columnas verificadas (por nombre)

| Tabla | Columnas usadas en consultas que funcionaron | Notas |
|---|---|---|
| CABEINVE | `IDINVEN`, `CODALM`, `FECHA`, `MOTIVO`, `DEFINITIVO` | `DEFINITIVO` = `'T'` / `'F'`. `CODALM` con relleno a la izquierda a 8 (`'       2'`), como los demás códigos numéricos. `IDINVEN` se devuelve con 4 decimales (`14.0000`): numérico. |
| LINEINVE | `IDINVEN`, `IDLIN`, `CODART`, `UNIDADES`, `PRCMEDIO` | Unir con la cabecera por `IDINVEN`. `PRCMEDIO` = coste unitario cargado. |
| STOCKALM | `CODALM`, `CODART`, `UNIDADES`, `UNIDADESSTOCK` | Usar `LTRIM` en `CODALM`/`CODART` al agrupar o comparar. Columnas completas (INFORMATION_SCHEMA.COLUMNS, tipos; nulabilidad no consultada): `CODALM`, `CODART`, `CODFAMTALLAH`, `CODFAMTALLAV`, `CODTALLAH`, `CODTALLAV`, `LOTE`, `NUMSERIE`, `UBICACION` (`varchar`); `FECCADUC` (`datetime`); `ID` (`int`); `PRCMEDIO`, `UNIDADES`, `UNIDADESSTOCK` (`float`). No hay ninguna columna de reservas ni de previsto (ver abajo). Como lleva lote, talla y ubicación, puede haber varias filas por `CODART`+`CODALM` (inferido; verificado en una sola prueba: en una BD de pruebas la consulta de duplicados devolvió 3, sin conservarse la consulta, así que no se sabe si cuenta filas o pares): agrupar antes de unir con otros datos por artículo y almacén. |

## Comportamiento verificado (proyecto RocRoi, 2026-11)

- **Crear una cabecera de inventario** hace que a3ERP cree en `LINEINVE` una línea a 0 por cada artículo de `ARTICULO`.
- **Importar** (Gestión de inventarios → Importar) **mueve el stock en el momento de importar**, aunque la cabecera esté con `DEFINITIVO = 'F'`: tras importar los inventarios sin marcarlos como definitivos, `STOCKALM` coincidió artículo a artículo con los ficheros. Reimportar **sustituye**, no suma. Marcar `DEFINITIVO` **no duplicó** el stock en una única prueba con un solo almacén (**no comprobado** de forma general: no se repitió en las cargas posteriores). La importación **no genera asientos** (`APUNTES` y `__ASIENTOS` sin cambios).
- **Borrar una cabecera de inventario no borra las filas de `STOCKALM`: las deja con 0 unidades**.
- **Sustituir una carga por otra** (borrar el inventario antiguo y crear/importar uno nuevo con otra fecha): los artículos que tenían stock en el antiguo y no vienen en el nuevo quedan a 0 (comprobado con líneas del antiguo que debían quedar a 0).
- **La plantilla exportada** desde un inventario con stock **arrastra las unidades y el coste existentes** (columnas K y L en la hoja de 12 columnas). Para una recarga hay que partir de una plantilla a 0 o poner K/L a 0 antes de rellenar; si no, los artículos que ya no tienen stock conservarían la cifra vieja.
- `IDINVEN` **no equivale al número de almacén** salvo en las primeras cabeceras: las cabeceras recreadas recibieron `IDINVEN` nuevos, distintos de los de origen. No suponer la equivalencia en consultas.
- `MOVSTOCKS` **no tiene columna `FECHA`** (error de SELECT: «El nombre de columna 'FECHA' no es válido»). Para saber cuándo se cargó, `CABEINVE.FECHA` es la fecha del inventario; la fecha real de edición consta en `REPLOG` (se vieron filas con fecha-hora, usuario, `MOD`, tabla `CABEINVE` e id; nombres de columna de `REPLOG` sin verificar).

## Reservas y Previsto de la ficha de artículo (proyecto RocRoi, 2026-12)

- `STOCKALM` **no guarda** Reservas ni Previsto: se calculan. a3ERP trae la vista `Reservas` (definición leída en una BD de pruebas), con una fila por línea de pedido pendiente y las columnas `Compras`, `Ventas`, `Ordenes` y `Externas`. `StockPrevisto` une `Reservas` con `StockActTallas` (sin comprobar el tipo de unión).
- La parte de pedidos de `Reservas` lee `LINEPEDI` (compras y ventas en la misma tabla, `COMVEN` = `'C'` / `'V'`) con cabecera `CABEPEDC` / `CABEPEDV`. Filtro: `SITUACION = 'A'`, `ESKIT = 'F'` y `ARTICULO.AFESTOCK = 'T'`. Almacén en la línea (`LINEPEDI.CODALM`). Pendiente = `UNIDADESSTOCK - UNISERVIDA - UNIANULADA` (la vista usa `UNIDADESSTOCK`, no `UNIDADES`). `SITUACION` tomó los valores `A` y `S` (esta última con líneas servidas).
- Con un artículo con una sola línea de pedido de venta pendiente, Reservas = compras pendientes − ventas pendientes y Previsto = stock + Reservas coincidieron con la ficha. Una sola prueba. La vista también suma órdenes de producción (`LINEPROD`) y reservas externas (`LINERESS`), que no se probaron (no comprobado si la ficha las incluye en Reservas).

```sql
-- Reservas y Previsto por CODART+CODALM (LEFT JOIN agrupado; solo compras y ventas).
-- Simplificado, no probado tal cual: la consulta probada partía de ARTICULO a JOIN STOCKALM s (daba -20 y 80).
SELECT s.CODART, s.CODALM, s.UNIDADESSTOCK,
       ISNULL(r.RESERVAS, 0) AS RESERVAS, s.UNIDADESSTOCK + ISNULL(r.RESERVAS, 0) AS PREVISTO
FROM STOCKALM s
LEFT JOIN (
    SELECT L.CODART, L.CODALM,
           SUM(CASE L.COMVEN WHEN 'C' THEN 1 ELSE -1 END * (L.UNIDADESSTOCK - L.UNISERVIDA - L.UNIANULADA)) AS RESERVAS
    FROM LINEPEDI L JOIN ARTICULO A ON A.CODART = L.CODART
    WHERE L.SITUACION = 'A' AND L.ESKIT = 'F' AND L.COMVEN IN ('C','V') AND A.AFESTOCK = 'T'
    GROUP BY L.CODART, L.CODALM
) r ON r.CODART = s.CODART AND r.CODALM = s.CODALM;
```

Si `STOCKALM` tiene varias filas por `CODART`+`CODALM`, las reservas se repiten en cada una: sumar antes `UNIDADESSTOCK` agrupando por `CODART`, `CODALM`.

## Consulta de cuadre (patrón que funcionó)

```sql
-- Por almacén: líneas con unidades en su inventario
SELECT c.CODALM, COUNT(l.IDLIN) AS lineas, ISNULL(SUM(l.UNIDADES),0) AS uds,
       ISNULL(SUM(l.UNIDADES * l.PRCMEDIO),0) AS importe
FROM CABEINVE c LEFT JOIN LINEINVE l ON l.IDINVEN = c.IDINVEN AND l.UNIDADES <> 0
GROUP BY c.CODALM;
```

## Relaciones

`LINEINVE.IDINVEN` → `CABEINVE.IDINVEN`; `LINEINVE.CODART` → `ARTICULO.CODART`; `CABEINVE.CODALM` / `STOCKALM.CODALM` → `ALMACEN.CODALM` (inferidas por nombre; no se comprobó si hay FK declarada).
