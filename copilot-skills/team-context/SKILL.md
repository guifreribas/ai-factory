---
name: team-context
description: Contexto del equipo frontend. Identifica qué SPA afecta un ticket (foo, bar, baz-checkout, baz-catalog), su repo, comandos de validación, carpeta E2E de Playwright y convenciones de rama y PR. Úsala al analizar un ticket de Jira, al planificar un cambio o al buscar tests E2E afectados.
---

# Contexto del equipo

Antes de aplicar cualquier procedimiento, lee completos estos dos archivos:

- `references/spa-map.md`: SPAs, repos, comandos, rutas y carpetas E2E.
- `references/conventions.md`: formato de ticket, ramas, PR y artefactos.

Si una celda que necesitas contiene `⟨POR RELLENAR⟩`, `⟨EQUIPO⟩` o `NO ENCONTRADO`, no supongas su valor: detente y pregunta al usuario por ese dato concreto.

---

## Procedimiento 1: identificar la SPA de un ticket

**Entradas:** raíces del workspace abierto, prompt del usuario, título, descripción, comentarios y subtareas del ticket.

### R0: acotar por workspace (siempre se aplica primero)
1. Compara los nombres de las raíces del workspace con la fila `Carpeta raíz en el workspace` de `spa-map.md`. Las raíces que coinciden son las **SPAs abiertas**.
2. Los **ids candidatos** son los ids cuya carpeta raíz está abierta:
   - `foo-spa` → `foo`
   - `bar-spa` → `bar`
   - `baz-spa` → `baz-checkout`, `baz-catalog`
3. Si no hay ninguna SPA abierta: detente y pide al usuario que abra el workspace de la SPA.
4. Aplica R1–R4 **solo sobre los ids candidatos**.
5. Si R1, R2 o R3 identifican un id que **no** es candidato (su SPA no está abierta): detente e indica al usuario qué workspace debe abrir. No continúes en el workspace actual.
6. Si hay un único id candidato y R1–R4 no dan resultado, usa ese id con confianza `media`.

Después de R0, aplica las reglas en este orden. Detente en la primera que produzca un resultado.

| Regla | Condición | Resultado | Confianza |
|---|---|---|---|
| R1 | El prompt contiene `spa=<id>` con un id válido de `spa-map.md` | Ese id | alta |
| R2 | Algún comentario contiene una línea que empieza por `[AI-SPA]` seguida de un id válido. Si hay varios, usa el más reciente | Ese id | alta |
| R3 | El título o la descripción contienen el nombre o un alias (columna `Alias`) de **exactamente un** id | Ese id | alta |
| R4 | El título, la descripción o los comentarios contienen al menos una palabra clave (columna `Palabras clave`) de **exactamente un** id | Ese id | media |
| R5 | Ninguna regla anterior da un único id | Sin identificar | — |

**Acciones según el resultado:**

- **Confianza alta:** continúa.
- **Confianza media:** continúa, pero añade la SPA a la sección «Preguntas abiertas» de `requirements.md` como *no bloqueante*, para confirmarla en la aprobación del plan.
- **Sin identificar:** detente. Pregunta al usuario mostrando los ids candidatos (los que tuvieron alguna coincidencia) o todos los ids si no hubo ninguna.
- **Id con `Ámbito habitual = no`** (por ejemplo, `baz-catalog`): pide confirmación explícita al usuario antes de continuar, aunque la confianza sea alta.

**Subtareas en varias SPAs:** aplica las reglas a cada subtarea por separado y lista todos los ids resultantes.

**Salida obligatoria** en la sección «SPA» de `requirements.md`: id, regla aplicada (indica también «R0: candidatos = …»), evidencia (el texto literal que produjo la coincidencia) y confianza.

Nunca asignes una SPA por defecto.

---

## Procedimiento 2: dependencias fuera de la SPA

- Si el cambio requiere modificar la librería `ui-kit`: **no la modifiques**. Regístralo en «Dependencias» de `requirements.md` con el componente afectado y lo que haría falta cambiar. Marca la parte afectada como `blocked`.
- Si el cambio requiere un cambio de API de backend: igual que el punto anterior.
- Si el cambio requiere tocar otra SPA no identificada en el Procedimiento 1: detente y pregunta.

---

## Procedimiento 3: localizar tests E2E afectados

Los tests de Playwright localizan elementos por **clases CSS y texto**, no por `data-testid`. Por tanto, cualquier cambio de clase o de texto visible puede romper un test sin que nada lo avise.

1. A partir del plan (o del diff, si ya existe), lista la **superficie observable** que cambia:
   - clases CSS añadidas, eliminadas o renombradas en plantillas HTML;
   - textos visibles modificados (valor final, no solo la clave i18n);
   - claves i18n modificadas o eliminadas;
   - rutas o URLs modificadas;
   - cambios de estructura del DOM (envolver, mover o eliminar elementos). Anótalos, aunque la búsqueda no pueda detectarlos.
2. Busca cada elemento dentro del **proyecto Playwright** de la SPA (fila `Proyecto Playwright` de `spa-map.md`), en este orden:
   1. **Page Objects del flujo** (fila `Page Objects del flujo`). Es donde suelen estar los selectores.
   2. **Carpeta E2E del flujo** (fila `Carpeta E2E del flujo`).
   3. **Specs transversales**: archivos de `tests/e2e/**` cuyo nombre coincide con el patrón de la fila `Specs transversales del flujo`.
   4. **Helpers compartidos** (sección 2, fila `Helpers compartidos`).

   Tipo de búsqueda:
   - clase: búsqueda exacta del nombre sin punto y también con punto (`.nombre-clase`);
   - texto: búsqueda exacta del texto anterior y del nuevo;
   - ruta: búsqueda exacta del segmento de ruta.
3. Registra cada coincidencia en la tabla «Impacto E2E» del plan: elemento, tipo, `archivo:línea` y acción.
   - Si la coincidencia está en `pages/common/` o en un helper compartido de un proyecto Playwright que usan varias SPAs, añade en la columna «Acción»: «afecta también a: <ids de las otras SPAs que comparten el proyecto>».
   - Si la coincidencia está en un Page Object, busca qué specs usan ese Page Object (búsqueda del nombre de la clase) y añádelos a la tabla.
4. Reglas de acción:
   - Clase eliminada o renombrada con coincidencias en E2E: si ningún criterio de aceptación exige renombrarla, **conserva la clase existente** en el código Angular (puedes añadir la nueva junto a ella). Si un criterio lo exige, la acción es «adaptar test».
   - Texto modificado por un criterio de aceptación con coincidencias en E2E: la acción es «adaptar test» y se actualiza el texto esperado.
   - Sin coincidencias: la acción es «sin impacto detectado por búsqueda». Indica si hubo cambios de estructura del DOM que la búsqueda no cubre.
5. Indica para cada test afectado cuándo se puede validar: `local` (si el entorno local está configurado según `spa-map.md`) o `tras despliegue en QA`.

---

## Procedimiento 4: comandos de validación

- Usa únicamente los comandos de la tabla de `spa-map.md` y ejecútalos desde la carpeta raíz indicada.
- No inventes ni deduzcas comandos. Si una celda no tiene valor, pregunta al usuario.
- Registra cada ejecución en `report.md`: carpeta, comando exacto, resultado (`passed` / `failed`) y, si falla, las primeras líneas relevantes del error.
- **Patrón Angular:** sigue el estilo de la fila `Estilo de la app`. Si es `NgModules`, declara los componentes nuevos en el módulo del flujo. Si es `standalone`, crea componentes standalone. No mezcles los dos estilos.

### Ejecución de tests E2E
1. Ejecuta siempre desde la carpeta del proyecto Playwright de la SPA (`e2e-playwright/<Proyecto Playwright>`).
2. Para un archivo concreto: `npx playwright test <ruta-archivo>`. Para todo el flujo: el `Script E2E del flujo`.
3. Para apuntar a una URL distinta de la del `.env`, define `BASE_URL` en el comando (PowerShell: `$env:BASE_URL="<url>"; npx playwright test <ruta-archivo>`). No edites nunca `.env` ni `bar.env`.
4. Registra en `report.md` la URL usada (sin credenciales) y si apuntaba a local, QA o PRE.
