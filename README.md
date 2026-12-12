# ai-factory · De ticket de Jira a PR con un agente generalista y skills

Flujo de trabajo para GitHub Copilot en VS Code que lleva un ticket de Jira desde el análisis hasta el borrador de pull request en SPAs Angular con tests E2E en Playwright.

> **Estado:** diseño piloto. Este repositorio documenta el flujo y sus controles. No incluye una aplicación ejecutable ni afirma que el flujo esté desplegado. Los ejemplos son ficticios.

## Caso práctico: del ticket a una regresión comprobable

Un formulario de checkout muestra el mismo aviso al dejar un campo vacío y al superar el máximo de caracteres. El objetivo es que cada caso muestre su mensaje correcto, sin tocar otros formularios.

1. [Requisitos](examples/PROJ-1234/requirements.md): separamos las dos situaciones observables y les damos un identificador.
2. [Plan](examples/PROJ-1234/plan.md): el primer planteamiento tocaba un validador compartido; en la revisión se limita el cambio al formulario y se identifica el test E2E afectado.
3. [Informe](examples/PROJ-1234/report.md): se distingue lo que debe comprobarse de lo que ya se ha ejecutado. En este ejemplo ilustrativo no se ejecutaron pruebas.

El agente se detiene para que una persona apruebe la revisión vigente y vuelve a detenerse para que revise el diff. Si cambia el commit base, el plan se revisa antes de implementar. El agente no hace commit ni push.

## La idea

En lugar de mantener un agente especializado por tarea (planificador, implementador, revisor…), se usa **un solo agente generalista** que carga **skills** bajo demanda:

- **El agente** pone el razonamiento y las herramientas.
- **Las skills** ponen el procedimiento: qué hacer, en qué orden, qué entregar y cuándo parar.
- **Los artefactos** (`requirements.md`, `plan.md`, `report.md`) son el contrato entre fases y permiten retomar un ticket en cualquier momento.

Ventajas frente a varios agentes especializados:
- una skill se puede usar sola (por ejemplo, planificar sin implementar);
- cambiar una convención se hace en un único sitio;
- el contexto del agente solo carga la skill de la fase en curso.

## El flujo

```mermaid
flowchart TD
    A["Ticket de Jira"] --> B["ticket-analysis<br/>requirements.md"]
    B -->|Preguntas bloqueantes| H1{{"Humano responde"}}
    H1 --> B
    B --> C["implementation-plan<br/>plan.md"]
    C --> H2{{"Humano: apruebo r&lt;N&gt;"}}
    H2 -->|Cambios| C
    H2 -->|Aprobado| D["implement-feature<br/>lint → tests → build (máx. 3 intentos)"]
    D --> H3{{"Humano revisa el diff"}}
    H3 -->|Cambios| D
    H3 -->|revisión ok| E["E2E: adaptar tests afectados<br/>y ejecutar en local / QA / pendiente"]
    E -->|Regresión| D
    E --> F["Borrador de PR en report.md"]
    F --> G["Humano: commit, push y PR"]
```

Principios:
1. **Dos paradas humanas que no se pueden saltar:** aprobar el plan y revisar el diff.
2. **Trazabilidad:** cada criterio de aceptación (`AC-01`…) se enlaza con su cambio, su test unitario y su test E2E.
3. **Tests antes que código:** el plan incluye la especificación Jasmine (`describe/it`) derivada de los criterios.
4. **Impacto E2E en el plan, no al final:** antes de implementar, el agente busca en el repo de Playwright las clases CSS, textos y rutas que van a cambiar.
5. **El agente no hace commit ni push.** Deja los cambios en la rama local para revisión humana.
6. **Criterios inferidos ≠ criterios del ticket.** Lo que el agente deduce queda marcado como «por confirmar» hasta la aprobación.

## Skills

| Skill | Responsabilidad | Escribe código |
|---|---|---|
| `feature-workflow` | Orquesta las fases, gestiona aprobaciones y reanudación. Solo se invoca a mano | No |
| `team-context` | Contexto del equipo: mapa de SPAs, comandos, carpetas E2E, convenciones y reglas para localizar tests afectados | No |
| `ticket-analysis` | Ticket → `requirements.md` con SPA identificada, criterios con ID y preguntas | No |
| `implementation-plan` | `requirements.md` → `plan.md` con cambios por archivo, spec de tests e impacto E2E | No |
| `implement-feature` | Aplica el plan aprobado y pasa lint, tests y build | Sí |

## Estructura

```
copilot-skills/            → copiar a %USERPROFILE%\.copilot\skills\
├── feature-workflow/      (SKILL.md + templates/report.md)
├── team-context/          (SKILL.md + references/spa-map.md, conventions.md)
├── ticket-analysis/       (SKILL.md + templates/requirements.md)
├── implementation-plan/   (SKILL.md + templates/plan.md)
└── implement-feature/     (SKILL.md)

ai-factory/                → carpeta al mismo nivel que los repos
├── workspaces/            un .code-workspace por SPA (+ uno con todas)
├── prompts/               prompt para generar spa-map.md desde los repos
└── tasks/<TICKET>/        artefactos de cada ticket (no versionado)
```

Se usa **un workspace por SPA** (SPA + repo de Playwright + `ai-factory`). Así el agente no mezcla resultados de búsqueda ni patrones entre SPAs, y la SPA del ticket se deduce del workspace abierto.

Las skills van en la carpeta personal de Copilot porque la detección de skills dentro de workspaces multi-root no es fiable.

## Puesta en marcha

1. Copia `copilot-skills/*` en `%USERPROFILE%\.copilot\skills\`.
2. Coloca `ai-factory/` junto a tus repos y ajusta las rutas de `workspaces/*.code-workspace`.
3. Genera tu `spa-map.md`: abre `all.code-workspace` y pega `ai-factory/prompts/fill-spa-map.md` en el chat de Copilot (modo Agent). Revisa el resultado y completa a mano las celdas `⟨EQUIPO⟩`.
4. Adapta `team-context/references/conventions.md` (formato de ticket, ramas, PR).
5. Abre el workspace de una SPA y lanza:

```
/feature-workflow PROJ-1234 spa=baz-checkout
<pega título, descripción y comentarios del ticket>
```

| Cuando el agente se detiene | Responde |
|---|---|
| Preguntas bloqueantes | Las respuestas |
| Plan listo | `apruebo r<N>` o los cambios |
| Implementación lista | `revisión ok` o los cambios |
| Tests E2E afectados | `local`, `QA` o `pendiente` |

Para retomar un ticket, vuelve a lanzar `/feature-workflow PROJ-1234`. Recomendación: abre un chat nuevo en cada parada para no acumular contexto.

## Requisitos
- VS Code y GitHub Copilot con soporte de Agent Skills.
- SPAs Angular con scripts de lint, tests unitarios en una sola ejecución y build.
- Repositorio de Playwright con `baseURL` configurable por variable de entorno.

## Próximos pasos
- `code-review`: revisión del diff en un contexto limpio (subagente o agente de solo lectura).
- `playwright-sync`: skill propia para E2E con documento de traspaso entre sesiones.
- Lectura directa de Jira (MCP o API).
- Validador del estado de `report.md` para no depender solo de las instrucciones.
