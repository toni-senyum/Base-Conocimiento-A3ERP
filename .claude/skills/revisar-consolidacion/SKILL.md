---
name: revisar-consolidacion
description: Revisa y fusiona las propuestas pendientes de la consolidación diaria de la base de conocimiento a3ERP (rama consolidacion de C:\SENYUM\base-conocimiento). Usar cuando Toni diga "revisa la consolidación", "propuestas pendientes", "revisa las propuestas de conocimiento" o /revisar-consolidacion.
---

# Revisar la consolidación pendiente

Repo: `C:\SENYUM\base-conocimiento` (rama `main` = producción; las skills `a3rp-*` se cargan desde aquí).
Rama de propuestas: `consolidacion`, worktree `C:\SENYUM\base-conocimiento-consolidacion`.
Procedimiento de referencia: `consolidacion/README.md` ("Revisar una propuesta"). Reglas de contenido: reglas 6 y 9 y
"Paso 3b. Autoverificación" de `consolidacion/prompt-consolidador.md`.

Dos fases con una parada obligatoria en medio: **revisar → Toni decide → aplicar y fusionar**. Nunca fusionar sin su decisión.

## Reglas fijas

- Nunca descartar cambios sin commit en `main`. Si los hay:
  - si son ficheros de `consolidacion/` o de documentación tocados desde Cowork, enseñar el diff, resumirlo y preguntar si se commitea;
  - si no se sabe de dónde vienen, parar y preguntar.
- Nunca `git push --force` ni borrar/recrear la rama `consolidacion` o su worktree: tras fusionar se avanza con
  `git -C C:\SENYUM\base-conocimiento-consolidacion merge --ff-only main`.
- Las propuestas no se reescriben: el resultado se añade al final como sección "Resultado de la revisión".

## Fase 1. Revisar (sin tocar nada)

1. **Estado.**
   - `git status` de main y del worktree.
   - `git log main..consolidacion` (propuestas pendientes).
   - Última línea de cada log de `consolidacion/logs/` desde la última fusión.
   - Si no hay nada pendiente, decirlo y terminar.
   - Señalar cualquier AVISO de los logs (histórico de fuentes no conservado, push fallido, autenticación…).
2. **Fuentes.**
   - Para cada propuesta, localizar sus fuentes en `consolidacion/trabajo-historico/<fecha_hhmm>/` (sesiones `<id8>.txt` e `inventario.json`) y en `_inbox/procesadas/`.
   - Si el histórico está vacío, usar el `.jsonl` original de `%USERPROFILE%\.claude\projects` y avisarlo.
3. **Tabla de cambios.** Columnas: `# | fichero | tipo (AÑADE/AMPLÍA/CORRIGE) | resumen | fuente (sesión + consulta/salida) | ¿se sostiene? (sí/parcial/no) | recomendación (aceptar / retocar / rechazar / mover a dudosos) | motivo`.
4. **Comprobaciones por cambio:**
   - afirmaciones que la propia traza no contiene o contradice;
   - herramientas o vistas citadas distintas de las de la traza (INFORMATION_SCHEMA vs sys.columns, etc.);
   - recuentos de un solo grupo, de una muestra uniforme o de un `COUNT` sobre JOIN presentados como regla;
   - pruebas únicas sin "(verificado en una sola prueba)", deducciones sin "(inferido)", lo dicho por el usuario sin "(según el usuario)";
   - efectos de nuestros scripts presentados como comportamiento de a3ERP;
   - algo que figure en Dudosos/Descartados y a la vez se afirme en la ficha;
   - datos que ya estaban en la ficha (duplicados) o que figuran en `consolidacion/propuestas/rechazados.md`;
   - **CORRIGE que contradiga algo ya revisado y fusionado: enseñar la evidencia (consulta + resultado) y, si hace falta, repetir la comprobación con solo SELECT antes de recomendar aceptarlo**;
   - regla 6: nombres de BD (también demo/pruebas), servidor, cliente o persona, y recuentos del cliente en el texto aplicado.
5. **Notas procesadas.** Deben estar en `_inbox/procesadas/` de la rama, nunca en `_inbox/`.
6. **Dudosos y Descartados.** Listarlos agrupados y decir si están bien clasificados.
7. **Parar** y preguntar a Toni qué acepta, retoca o rechaza. Proponer una decisión por defecto (las recomendaciones de la tabla).

## Fase 2. Aplicar la decisión y fusionar

1. Commitear en main, si Toni lo aprueba, los cambios pendientes de Cowork vistos en la fase 1.
2. En el worktree de la rama:
   - aplicar retoques y rechazos;
   - anotar lo rechazado en `consolidacion/propuestas/rechazados.md` con el motivo;
   - añadir "Resultado de la revisión" al final de cada propuesta revisada: aceptados, retocados, rechazados, movidos a dudosos;
   - commit `Revisión <fechas de las propuestas>`.
3. `git merge --no-ff consolidacion` en main con mensaje `Fusiona consolidacion: propuestas <fechas> (revisadas)`.
4. Avanzar la rama: `git -C C:\SENYUM\base-conocimiento-consolidacion merge --ff-only main`.
5. Borrar de `_inbox/` de main las notas sin seguimiento que ya estén en `_inbox/procesadas/`, tras comprobar que son idénticas salvo el fin de línea.
6. `git push origin main consolidacion` (sin `--force`).
7. Resumen final:
   - `git show --stat` del merge;
   - estado de main/consolidacion frente a origin;
   - avisos pendientes (histórico, dudosos que convenga verificar).
