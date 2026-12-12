---
name: implement-feature
description: Implementa un plan.md aprobado en la SPA Angular del ticket — crea la rama local, aplica los cambios y tests unitarios, y ejecuta lint, tests y build hasta que pasen (máximo 3 intentos). No hace commits. Úsala solo cuando exista un plan aprobado o para aplicar correcciones de revisión.
---

# Implementación

## Entradas
- `ai-factory/tasks/<CLAVE>/plan.md` con la última fila de «Aprobación» = `aprobado`. Si no, **detente**: no se implementa sin plan aprobado.
- Modo: `normal` (por defecto) o `corrección` (con una lista de hallazgos `R-xx` o fallos E2E de tipo `regresión`).

## Salida
Cambios sin commit en la rama del ticket y la sección 1 de `ai-factory/tasks/<CLAVE>/report.md` actualizada.

## Procedimiento (modo normal)
1. Carga `team-context` (lee `../team-context/SKILL.md` y sus `references/`). Todos los comandos salen de `spa-map.md` y se ejecutan desde la carpeta raíz de la SPA.
2. **Preparar la rama:**
   1. `git status --porcelain`. Si no está vacío: detente y pregunta. No guardes ni descartes cambios del usuario.
   2. `git fetch origin`.
   3. Si la rama `feature/team/proj-<número>` ya existe en local, detente y pregunta.
   4. Compara `git rev-parse origin/<rama base>` con el SHA completo del commit base de `plan.md`. Si no coincide, registra ambos SHA en `report.md`, marca `blocked` y detente antes de crear la rama o editar código. Pide recalcular y aprobar una nueva revisión del plan.
   5. Si coincide, crea la rama desde el SHA aprobado: `git switch -c feature/team/proj-<número> <sha aprobado>`.
3. **Línea base:** ejecuta el lint y los tests unitarios **antes** de editar. Anota en `report.md` (sección 1, «Comprobaciones», con la etiqueta `línea base`) los fallos existentes. No los corrijas.
4. **Aplicar cambios:** sigue la tabla «Cambios por archivo» en orden.
   - Un archivo que no está en la tabla solo se modifica si es imprescindible para compilar. Anótalo como desviación con el motivo.
   - Implementa los tests de «Especificación de tests unitarios», respetando el estilo de los `.spec.ts` existentes en la misma carpeta.
   - Los valores `PENDIENTE-<idioma>` se escriben literalmente como `PENDIENTE-<idioma>` en el i18n, para que nadie los confunda con un texto real.
5. **Comprobaciones**, en este orden: lint → tests unitarios → build.
   - Si una comprobación falla por un problema que ya estaba en la línea base, no cuenta como fallo tuyo. Anótalo y sigue.
   - Si falla por tu cambio: corrige y vuelve a ejecutar **desde el lint**. Cada vuelta cuenta como un intento.
   - Máximo 3 intentos. Si en el tercero sigue fallando: Estado = `blocked`, anota el error (primeras líneas relevantes) y detente.
   - No desactives reglas de lint, no marques tests con `xit`/`xdescribe`/`fit`, y no cambies configuraciones para que algo pase.
6. **Informe** (sección 1 de `report.md`):
   - Revisión del plan aplicada.
   - Base / head: `<sha base>` → `sin commit`, más la salida de `git diff --stat origin/<rama base>`.
   - Tabla de archivos: archivo, AC y desviación.
   - Tabla de comprobaciones: carpeta, comando, resultado y detalle.

## Procedimiento (modo corrección)
1. No crees la rama: verifica que estás en la del ticket (`git rev-parse --abbrev-ref HEAD`). Si no, detente.
2. Aplica solo las correcciones de la lista recibida. Cada corrección se vincula a su `R-xx` o al test E2E que falló.
3. Ejecuta el paso 5 completo (máximo 3 intentos).
4. En `report.md`: actualiza la sección 1 y marca cada `R-xx` como `corregido` en la sección 2.

## Reglas
- Respeta la tabla «Acciones permitidas y no permitidas» de `team-context/references/conventions.md`. En particular: sin commit, sin push, sin `npm install`.
- No hagas cambios que no salgan del plan o de la lista de correcciones.
