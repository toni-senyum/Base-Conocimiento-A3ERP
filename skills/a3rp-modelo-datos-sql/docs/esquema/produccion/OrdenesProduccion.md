# Tablas: CABEPROD / LINEPROD / HISTPROD (órdenes de producción)

**Módulo A3ERP**: Producción
**Tipo de objeto**: TABLE (no se consultó `INFORMATION_SCHEMA.TABLES`; son tablas de la BD de empresa)
**Descripción**: Orden de producción (`CABEPROD`), su árbol de artículos/fases/operarios (`LINEPROD`) y el histórico de movimientos al fabricar (`HISTPROD`).

> Todo verificado por SQL contra una BD de pruebas con **una sola orden** (un artículo raíz, tres fases, un semielaborado fabricado dentro de la orden), cruzado con la pestaña Estructura de la orden (verificado en una sola prueba, proyecto de cliente, 2026-12). Tipos de `sys.columns`; la nulabilidad **no se comprobó**.

## Columnas relevantes

| Columna | Tabla | Tipo | Notas |
|---|---|---|---|
| IDPROD | CABEPROD | `money` | Clave de la cabecera. `LINEPROD` y `HISTPROD` se enlazan por `IDPROD`. |
| IDLINP | LINEPROD | `money` | Identifica la línea (nodo del árbol). |
| IDPADRE | LINEPROD | `money` | Nodo padre. En el artículo raíz es NULL o vacío (sin confirmar si NULL o 0; el filtro `IS NULL` de la consulta de abajo localizó la raíz). |
| IDFASE | LINEPROD | `money` | Fase. |
| ORDLIN | LINEPROD | `int` | Orden. |
| TIPLIN | LINEPROD | no consultado | `A` = artículo (raíz, semielaborado o componente); `O` = operario. `M` = máquina (con `CODMAQ`) es hipótesis: la orden de prueba no tenía máquinas. |
| UNIDADESP / UNIDADESF / UNIDADESC | LINEPROD | `float` | Previstas / fabricadas / consumidas (componentes). En la raíz coinciden con «Unidades previstas/fabricadas» de la pantalla. En líneas de operario `UNIDADESP = 1`, `UNIDADESC = 0`. |
| TIEMPOP / TIEMPOC | LINEPROD | `datetime` | Duración guardada como fecha desde 1899-12-30. Horas: `DATEDIFF(SECOND,'18991230',TIEMPOP)/3600.0`. La suma coincide con «Tiempo operarios» de la pantalla. |
| PRCMEDIO | LINEPROD | `float` | Precio unitario en componentes; €/h del perfil (`PERFILPER`) en operarios; 0 en la raíz. |
| OBTPRCCOSTE / OBTPRCCOSTEFAB | no indicada | no consultado | Valores vistos: `PMED`, `PEST`, `CONS`, `PTEO`. «Coste teórico orden» de la pantalla = `PTEO`. Significado del resto no comprobado. |
| IDLOGP | HISTPROD | no consultado | Todas las filas de una misma fabricación lo comparten (enlaza con `LOGPROD`). |
| SIGNO | HISTPROD | no consultado | `C` consumo, `F` fabricación (entrada de stock), `X` cierre de fases. |
| UNIDADES, PRCMEDIO | HISTPROD | no consultado | En la fila `SIGNO='F'` de la raíz: unidades fabricadas y **coste unitario** de fabricación (coincide con la pantalla). |
| TIPLIN | HISTPROD | no consultado | Valores vistos en una sola orden: `A` (artículo, filtrado en la consulta de coste) y `F` (fila de cierre de fases, con `SIGNO='X'`). Resto sin comprobar. |
| TERMINANDO | HISTPROD | no consultado | `'F'` en una fabricación; `'T'` en el `IDLOGP` generado al terminar la orden. |

## Relaciones

| Columna | Tabla relacionada | Tipo de relación |
|---|---|---|
| LINEPROD.IDPROD, HISTPROD.IDPROD | CABEPROD.IDPROD | Verificada con datos (una prueba) |
| HISTPROD.IDLINP | LINEPROD.IDLINP (mismo `IDPROD`) | Verificada con datos (una prueba) |
| HISTPROD.IDLOGP | LOGPROD | Indicada en la nota; `LOGPROD` no explorada (inferido) |

## Notas / gotchas

- **El coste de la pantalla no se guarda en `LINEPROD`**: no hay columna con el coste total ni unitario; a3ERP lo calcula al mostrar la orden (búsqueda del valor en todas las columnas numéricas de las tablas `%PROD%`).
- Cálculo que reproduce la pantalla al céntimo (una orden):
  - Coste componentes = Σ `PRCMEDIO × UNIDADESP` de los artículos **hoja** (sin hijos); un semielaborado fabricado dentro de la orden no aporta su `PRCMEDIO`, se sustituye por sus hijos.
  - Coste operarios = Σ horas(`TIEMPOP`) × `PRCMEDIO` de las líneas `TIPLIN='O'`.
  - Coste total = componentes + operarios (máquinas: no comprobado). Coste unitario = total / `UNIDADESP` de la raíz.
- **`HISTPROD` guarda el coste real al pulsar «Fabricar»**: una fila por movimiento de stock. Un semielaborado fabricado dentro de la orden genera una fila `F` (su fabricación) y otra `C` (su consumo por el padre).
- Al terminar la orden se genera otro `IDLOGP` (`TERMINANDO='T'`) que repite el árbol con `SIGNO` `C` y `F`, con `UNIDADES = 0` y `PRCMEDIO = 0`, y filas `TIPLIN='F'`, `SIGNO='X'`.
- Coste por orden fabricada, desde `HISTPROD` (verificado en una sola prueba):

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

- Sin comprobar: fabricaciones parciales, desfabricar, varias raíces en una orden.
