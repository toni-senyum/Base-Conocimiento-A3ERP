# Coste de las órdenes de producción (CABEPROD / LINEPROD / HISTPROD)
- Fecha: 2026-12-16 · Origen: chat Cowork / listado de órdenes de producción con coste unitario · Autor: Toni
- Destino probable: `skills/a3rp-modelo-datos-sql/docs/esquema/produccion/` (fichas CABEPROD, LINEPROD, HISTPROD) + catálogo de módulos en `skills/a3rp-modelo-datos-sql/SKILL.md`

Todo lo marcado como verificado se comprobó por SQL contra una BD de pruebas, con una sola orden (un artículo raíz, tres fases, un semielaborado fabricado dentro de la orden), cruzándolo con lo que muestra la pestaña Estructura de la orden. **(Verificado en una sola prueba)**. Los tipos salen de `sys.columns`; la nulabilidad no se comprobó.

## Hallazgos

### Estructura
- [verificado] `CABEPROD` es la cabecera de la orden y su clave es `IDPROD` (money). `LINEPROD` y `HISTPROD` se enlazan a ella por `IDPROD`. — SQL.
- [verificado] `LINEPROD` guarda el árbol de la orden: una fila por nodo (artículo raíz, fases, componentes, operarios). `IDLINP` (money) identifica la línea, `IDPADRE` (money) apunta al nodo padre y es NULL o vacío en el artículo raíz, `IDFASE` (money) es la fase y `ORDLIN` (int) es el orden. — SQL. Falta confirmar si en la raíz `IDPADRE` es NULL o 0.
- [verificado] `LINEPROD.TIPLIN`: `A` para artículo (raíz, semielaborado o componente) y `O` para operario. — SQL.
- [hipótesis] `TIPLIN = 'M'` para máquinas (con `CODMAQ`). La orden de prueba no tenía máquinas.
- [verificado] Unidades en `LINEPROD` (float): `UNIDADESP` son las previstas y `UNIDADESF` las fabricadas (en la raíz coinciden con «Unidades previstas/fabricadas» de la pantalla); `UNIDADESC` son las consumidas en los componentes. En las líneas de operario, `UNIDADESP = 1` y `UNIDADESC = 0`. — SQL contra la pantalla.
- [verificado] `TIEMPOP` y `TIEMPOC` (datetime) guardan una duración como fecha a partir de 1899-12-30. Para pasarla a horas: `DATEDIFF(SECOND,'18991230',TIEMPOP)/3600.0`. — SQL; la suma de tiempos coincide con «Tiempo operarios» de la pantalla.
- [verificado] `LINEPROD.PRCMEDIO` (float) es el precio unitario en los componentes y el €/h del perfil (`PERFILPER`) en los operarios. En la línea del artículo raíz vale 0. — SQL.
- [verificado] Valores vistos en `OBTPRCCOSTE` / `OBTPRCCOSTEFAB`: `PMED`, `PEST`, `CONS`, `PTEO`. «Coste teórico orden» en pantalla corresponde a `PTEO`. Significado del resto no comprobado.

### El coste de la pantalla no se guarda en LINEPROD
- [verificado] En `LINEPROD` no existe ninguna columna con el coste total ni con el coste unitario de la orden. A3ERP los calcula al mostrar la orden. — Búsqueda del valor en todas las columnas numéricas de las tablas `%PROD%`.
- [verificado] Cálculo que reproduce la pantalla al céntimo:
  - **Coste componentes** = Σ `PRCMEDIO × UNIDADESP` de los artículos **hoja** (sin hijos). Un semielaborado que se fabrica dentro de la orden no aporta su propio `PRCMEDIO`; se sustituye por sus hijos.
  - **Coste operarios** = Σ horas(`TIEMPOP`) × `PRCMEDIO` de las líneas `TIPLIN = 'O'`.
  - **Coste total** = componentes + operarios (+ máquinas, no comprobado). **Coste unitario** = total / `UNIDADESP` de la raíz.

### HISTPROD guarda el coste real al fabricar
- [verificado] Al pulsar «Fabricar» se escribe una fila por cada movimiento de stock. Todas las filas de una misma fabricación comparten `IDLOGP` (enlaza con `LOGPROD`). — SQL.
- [verificado] `HISTPROD.SIGNO`: `C` es consumo y `F` es fabricación (entrada de stock). Un semielaborado fabricado dentro de la orden genera una fila `F` (su fabricación) y otra `C` (su consumo por el padre). — SQL.
- [verificado] En la fila `SIGNO = 'F'` del artículo raíz (la que tiene el mismo `IDLINP` que la raíz de `LINEPROD`), `PRCMEDIO` es el **coste unitario** de fabricación y `UNIDADES` las unidades fabricadas. Coincide con el coste unitario de la pantalla. — SQL.
- [verificado] Al terminar la orden se genera otro `IDLOGP` con `TERMINANDO = 'T'` (en la fabricación era `'F'`). Repite todo el árbol con `SIGNO` `C` y `F`, con `UNIDADES = 0` y `PRCMEDIO = 0`, y añade filas `TIPLIN = 'F'`, `SIGNO = 'X'` (cierre de fases). — SQL.

### Consulta para el coste por orden (orden fabricada)
- [verificado en una sola prueba] Coste a partir de `HISTPROD`, filtrando la raíz y descartando las filas sin movimiento:

```sql
OUTER APPLY (
    SELECT SUM(H.UNIDADES)              AS UnidadesFabricadas,
           SUM(H.UNIDADES * H.PRCMEDIO) AS CosteTotal
      FROM HISTPROD H WITH(NOLOCK)
      INNER JOIN LINEPROD L WITH(NOLOCK)
              ON L.IDPROD = H.IDPROD AND L.IDLINP = H.IDLINP
     WHERE H.IDPROD = Cabecera.IDPROD
       AND H.SIGNO = 'F' AND H.TIPLIN = 'A'
       AND H.UNIDADES <> 0
       AND L.IDPADRE IS NULL
) Fab
-- CosteUnitario = Fab.CosteTotal / NULLIF(Fab.UnidadesFabricadas, 0)
```

- [hipótesis] Con fabricaciones parciales hay una fila `F` por cada fabricación, y la media ponderada da el coste unitario de la orden. No comprobado.
- [hipótesis] Comportamiento de desfabricar en `HISTPROD` (si borra las filas o añade filas con unidades negativas). No comprobado.
- [hipótesis] Varios artículos raíz en una misma orden: no se ha probado.

### Método de exploración útil
- Para localizar dónde guarda a3ERP un valor de pantalla: buscar el importe (y el importe dividido entre las unidades) en todas las columnas `decimal/numeric/float/real/money` de las tablas candidatas con SQL dinámico sobre `sys.columns`. Así se encontró `HISTPROD.PRCMEDIO` en una sola pasada.
- Las tablas `T_CABEPROD`, `T_LINEPROD` y `T_ETIQPRODACABADO` parecen de trabajo o temporales (hipótesis; no exploradas).

## Correcciones a lo existente
- Ninguna conocida. No se ha revisado si ya existen fichas del módulo de producción.
