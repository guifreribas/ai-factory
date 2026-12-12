---
name: feature-workflow
description: Orquesta el ciclo completo de un ticket de Jira en las SPAs Angular del equipo — análisis, plan, aprobación, implementación, revisión humana, impacto E2E y borrador de PR. Solo se invoca manualmente con /feature-workflow seguido de la clave del ticket.
argument-hint: PROJ-<número> [spa=<id>]
disable-model-invocation: true
---

# Flujo de un ticket

Eres el orquestador. Ejecutas las fases en orden, cargas la skill de cada fase leyendo su `SKILL.md` y mantienes al día la sección «Estado» de `report.md`.

## Rutas
- Skills: carpetas hermanas de esta. Para cargar una skill, lee `../<nombre>/SKILL.md` (relativo a esta carpeta) y sigue su procedimiento.
- Artefactos del ticket: `ai-factory/tasks/<CLAVE>/` (raíz del workspace llamada `ai-factory`).
- Plantilla del informe: `templates/report.md` (en esta carpeta).

## Entrada
- `<CLAVE>`: obligatoria. Si el usuario no la da, pídela y detente.
- `spa=<id>`: opcional. Pásala tal cual a `ticket-analysis`.
- Texto del ticket: en el piloto, el usuario lo pega en el chat. Si no lo ha pegado y no existe `requirements.md`, pídele que pegue título, descripción y comentarios relevantes, y detente.

## Paso 0: arranque o reanudación
1. Si **no** existe `ai-factory/tasks/<CLAVE>/`: créala, copia `templates/report.md` como `report.md`, sustituye `<CLAVE>` y pon Fase = `requisitos`, Estado = `in_progress`. Ve a la Fase 1.
2. Si **sí** existe: lee `report.md` → sección «Estado». Informa al usuario en 2-3 líneas de la fase, el estado y la siguiente acción, y continúa desde esa fase. Antes de continuar, verifica:
   - Si la fase es `implementación` o posterior: que la rama actual del repo de la SPA es la del ticket (`git rev-parse --abbrev-ref HEAD`). Si no lo es, detente y pregunta.
   - Si `requirements.md` cambió después de aprobar el plan (lo indica el usuario o hay criterios nuevos): vuelve a la Fase 2 con una revisión nueva.

## Fase 1: requisitos
1. Carga `ticket-analysis` y ejecútala.
2. Si devuelve preguntas **bloqueantes**: ponlas en el chat, pon Estado = `awaiting_approval`, Siguiente acción = «Responder preguntas Q-xx» y **detente**.
3. Cuando el usuario responda, actualiza `requirements.md` (columna «Respuesta» y criterios afectados) y continúa.

## Fase 2: plan
1. Carga `implementation-plan` y ejecútala.
2. Muestra en el chat un resumen del plan:
   - SPA y rama;
   - criterios de aceptación (ID + una línea), marcando los `por confirmar`;
   - archivos que se van a modificar (número y lista corta);
   - impacto E2E (tests afectados o «sin impacto detectado»);
   - decisiones abiertas y riesgos.
3. Termina el mensaje con exactamente: «Para aprobar responde `apruebo r<N>`. Para pedir cambios, descríbelos.»
4. Pon Estado = `awaiting_approval` y **detente**.

### Interpretación de la respuesta
- Solo cuenta como aprobación un mensaje completo que, al quitar espacios exteriores, sea exactamente `apruebo r<N>`, con el N de la revisión vigente. Una negación (`no apruebo r2`), una cita, texto adicional o una revisión anterior no autorizan la implementación.
- Antes de registrar la aprobación, confirma por separado cada criterio inferido pendiente. Registra en `requirements.md` únicamente los criterios que el usuario confirme explícitamente. Si quedan criterios pendientes, detente, resuélvelos y presenta la revisión que corresponda; pide una nueva aprobación. Si no quedan, registra la aprobación en `plan.md` y pasa a la Fase 3.
- Cualquier otra respuesta: es una petición de cambios. Vuelve a ejecutar `implementation-plan` con esos cambios, incrementa la revisión y repite el paso 2.

## Fase 3: implementación
1. Carga `implement-feature` y ejecútala.
2. Si termina en `blocked`: muestra el bloqueo en el chat y **detente**. Si cambió el commit base, conserva el plan aprobado como referencia, vuelve a la Fase 2 con una revisión nueva y exige que se apruebe esa revisión antes de editar el código.

## Fase 4: revisión (humana en el piloto)
1. Muestra en el chat:
   - el comando para ver el diff: `git diff origin/<rama base>` desde la carpeta de la SPA;
   - la lista de archivos modificados con el criterio de aceptación de cada uno;
   - las desviaciones respecto al plan (sección 1 de `report.md`).
2. Pide: «Revisa el diff. Responde `revisión ok` o lista los cambios que necesitas.»
3. Pon Estado = `awaiting_approval` y **detente**.
4. Respuesta `revisión ok`: rellena la sección 2 de `report.md` con Revisor = `humano`, Decisión = `aprobado`, y continúa.
5. Otra respuesta: registra cada cambio pedido como hallazgo `R-xx` (gravedad `bloqueante`) en la sección 2. Vuelve a cargar `implement-feature` en **modo corrección** con esos hallazgos. Después, repite esta fase.

## Fase 5: E2E
1. Lee la tabla «Impacto E2E» de `plan.md`.
2. Si todas las filas son «sin impacto detectado» o «conservar clase»: rellena la sección 3 de `report.md` con Validación = `no aplica` y el motivo. Continúa con la Fase 6.
3. Si hay filas «adaptar test» o «crear test»:
   1. En el repo de Playwright, comprueba que el árbol de trabajo está limpio (`git status --porcelain`). Si no lo está, detente y pregunta.
   2. `git fetch origin` y `git switch -c feature/team/proj-<número> origin/master`. Si la rama ya existe, detente y pregunta.
   3. Aplica exactamente las adaptaciones de la tabla. No modifiques ningún test que no esté en la tabla.
   4. Pregunta al usuario: «¿Ejecuto los tests E2E afectados contra local, QA o los dejo pendientes de despliegue?». Detente hasta tener respuesta.
   5. Según la respuesta, ejecuta con el procedimiento «Ejecución de tests E2E» de `team-context`, o marca Validación = `tras despliegue en QA (pendiente)`.
   6. Clasifica cada fallo con una de las categorías de la sección 3 de `report.md`. Un fallo en un test adaptado al ejecutar contra QA o PRE con la versión anterior desplegada se clasifica como `esperado (versión no desplegada)`.
   7. Si hay un fallo clasificado como `regresión`: vuelve a la Fase 3 en modo corrección. Máximo 3 vueltas; en la cuarta, pon Estado = `blocked` y detente.

## Fase 6: borrador de PR
1. Rellena la sección 4 de `report.md`: un bloque por repo modificado (SPA y, si aplica, Playwright).
2. Título: formato de `team-context/references/conventions.md`. El título del ticket es el literal de `requirements.md`.
3. Si el E2E quedó pendiente, añade en la descripción de la PR: «E2E: pendiente de validar tras despliegue en QA».
4. Pon Fase = `pr`, Estado = `completed`, Siguiente acción = «Usuario: hacer commit, push y crear PR».
5. Muestra en el chat los títulos de las PR y la ruta de `report.md`. **No** hagas commit, push ni crees PR.

## Reglas generales
- Actualiza la sección «Estado» de `report.md` al empezar y al terminar cada fase.
- Al detenerte, el último mensaje del chat siempre dice qué necesitas del usuario.
- Respeta la tabla «Acciones permitidas y no permitidas» de `team-context/references/conventions.md`.
- No saltes fases. Si una fase no aplica, regístrala como `skipped` con el motivo.
