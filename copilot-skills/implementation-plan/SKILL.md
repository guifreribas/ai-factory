---
name: implementation-plan
description: Genera o revisa plan.md para un ticket con requirements.md — cambios por archivo trazados a criterios de aceptación, especificación de tests unitarios Jasmine, impacto E2E en Playwright y riesgos. Solo lectura del código. Úsala para planificar un ticket antes de implementarlo.
---

# Plan de implementación

## Entradas
- `ai-factory/tasks/<CLAVE>/requirements.md` (obligatorio; si no existe, detente y pide ejecutar `ticket-analysis`).
- Cambios pedidos por el usuario sobre una revisión anterior (opcional).

## Salida
`ai-factory/tasks/<CLAVE>/plan.md`, creado desde `templates/plan.md` (en esta carpeta).

## Restricción
Esta skill no edita el código ni cambia de rama. Solo escribe sus artefactos en `ai-factory/tasks/<CLAVE>/`; `git fetch` actualiza las referencias remotas locales.

## Procedimiento
1. Carga `team-context` (lee `../team-context/SKILL.md` y sus `references/`).
2. Lee `requirements.md` completo. Si hay preguntas bloqueantes sin respuesta, detente y avisa.
3. **Revisión:** si `plan.md` no existe, revisión = 1. Si existe, revisión = la última + 1. Al rehacer, conserva la tabla «Aprobación» con las revisiones anteriores.
4. **Cabecera:**
   - SPA y carpeta raíz: de `requirements.md` y `spa-map.md`.
   - Rama: `feature/team/proj-<número>`.
   - Rama base y commit: `git fetch origin` y después `git rev-parse origin/<rama base>`, desde la carpeta de la SPA.
   - Estado del árbol: `git status --porcelain`. Vacío → `limpio`; si no, lista los archivos.
5. **Investigación del código** (solo lectura), por cada criterio:
   1. Localiza la ruta y la carpeta del flujo en `spa-map.md`.
   2. Encuentra el componente, servicio o archivo i18n donde está el comportamiento actual.
   3. Busca en la misma SPA una implementación parecida que sirva de patrón (mismo tipo de componente, formulario, llamada a servicio). Si existe, anota su ruta en «Enfoque» y síguela.
   4. Sigue el «Estilo de la app» de `spa-map.md` (NgModules o standalone).
6. **Enfoque:** 2-4 frases. Si has descartado alternativas, di cuáles y por qué en una línea cada una.
7. **Cambios por archivo:** una fila por archivo. La columna «Cambio» es concreta: qué método, propiedad, plantilla o clave i18n cambia y cómo. Cada fila tiene al menos un AC. Si un archivo no se puede vincular a un AC, no lo incluyas.
   - Textos visibles: el cambio va en los archivos i18n de `spa-map.md`. Indica las claves y los valores para cada idioma. Si `requirements.md` no da el valor de un idioma, escribe `PENDIENTE-<idioma>` y añádelo a «Decisiones abiertas».
8. **Especificación de tests unitarios:** por cada AC, al menos un `it` en el `describe` del componente o servicio afectado. Sigue el estilo de los `.spec.ts` existentes en la misma carpeta (lee uno antes). Si el AC es solo de texto i18n, el test comprueba que la plantilla usa la clave correcta.
9. **Impacto E2E:** aplica el Procedimiento 3 de `team-context` sobre los cambios del paso 7. Rellena la tabla completa. En la columna «Validable», usa `local` solo si en `spa-map.md` la fila «¿Se puede ejecutar contra localhost?» es `sí`; si no, `tras despliegue en QA`.
10. **Riesgos:** como mínimo, evalúa:
    - componentes compartidos dentro de la SPA que usan otras pantallas (busca dónde se usa el selector);
    - claves i18n reutilizadas en otras pantallas (busca la clave);
    - cambios en `pages/common` de Playwright que afectan a otras SPAs.
11. **Decisiones abiertas:** todo lo `PENDIENTE` y cualquier criterio `por confirmar` que condicione el plan.
12. Deja la tabla «Aprobación» con una fila nueva: revisión N, decisión vacía.

## Reglas
- No propongas refactors, mejoras ni limpiezas que ningún AC pida.
- No propongas cambios en `ui-kit`, backend, `package.json`, `angular.json` ni configs de Playwright. Si son necesarios, añádelos a «Decisiones abiertas» como bloqueo.
- Si un AC no se puede cubrir sin salir del alcance, dilo en «Decisiones abiertas» en lugar de forzar una solución.
