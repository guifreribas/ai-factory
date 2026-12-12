> Pega este texto en el chat de Copilot (modo Agent, modelo más capaz) con el workspace `all.code-workspace` abierto y adjunta tu `spa-map.md` actual. Después revisa el borrador y cópialo sobre el `spa-map.md` de la skill.


# Rellenar spa-map.md

Tu tarea es generar `ai-factory/spa-map.draft.md` con datos leídos de los repositorios abiertos en este workspace. Usa como plantilla el `spa-map.md` actual (en `%USERPROFILE%\.copilot\skills\team-context\references\spa-map.md`), que el usuario adjuntará al chat. Abre el workspace `all.code-workspace` antes de ejecutarlo.

## Reglas
1. Solo puedes crear o modificar `ai-factory/spa-map.draft.md`. No modifiques ningún otro archivo de ningún repositorio.
2. Solo puedes ejecutar estos comandos de terminal: `git remote -v`, `git branch -a`, `git symbolic-ref refs/remotes/origin/HEAD`. Para todo lo demás, lee los archivos.
3. Sustituye únicamente las celdas que contienen `⟨POR RELLENAR⟩`. No toques las celdas con `⟨EQUIPO⟩` ni las que ya tienen valor, salvo las marcadas con «verificar», que sí debes comprobar y corregir.
4. No inventes ni deduzcas valores. Si no encuentras un dato, escribe `NO ENCONTRADO (buscado en: <archivos o patrones que revisaste>)`.
5. Escribe los comandos tal como se ejecutarían desde la carpeta raíz del repo (por ejemplo `npm run lint`).

## Dónde buscar cada dato (en cada repo Angular)
| Dato | Dónde buscar |
|---|---|
| Carpeta raíz en el workspace | Nombre de la carpeta raíz del workspace que contiene el repo |
| Repo Azure DevOps | Salida de `git remote -v` (solo el nombre del repo, sin credenciales ni tokens) |
| Rama base | `git symbolic-ref refs/remotes/origin/HEAD`. Si falla, `NO ENCONTRADO` |
| Versión de Angular | `package.json` → versión de `@angular/core` |
| Gestor de paquetes | Archivo de bloqueo presente: `package-lock.json` → npm, `yarn.lock` → yarn, `pnpm-lock.yaml` → pnpm |
| Comandos lint, test, build, servidor local | `package.json` → `scripts`. Para tests, elige el script que se ejecuta una sola vez (sin watch). Si solo existe con watch, escribe el script y añade `(revisar: watch)` |
| Archivo de rutas raíz | `app.routes.ts` o archivos `*routing*.ts` importados desde `app.config.ts` o `app.module.ts` |
| Rutas de primer nivel | Valores `path` del archivo de rutas raíz |
| Carpetas de código del flujo | Carpetas que contienen los componentes cargados por esas rutas |
| Archivos i18n | Archivos de traducción (`assets/i18n/*.json` o similares) |

Si un repo contiene varios flujos con ids distintos en `spa-map.md` (por ejemplo `baz-checkout` y `baz-catalog`), separa sus rutas y carpetas según sus nombres. Si no puedes distinguirlas, escribe `NO ENCONTRADO` y explica por qué.

## Dónde buscar cada dato (repo E2E)
| Dato | Dónde buscar |
|---|---|
| Archivo de configuración | `playwright.config.ts` o `.js` en la raíz |
| Origen del `baseURL` | `use.baseURL` en la config: indica si es un valor fijo o lee `process.env.<NOMBRE>` |
| Proyectos | `projects` en la config: nombres |
| Page Objects | Carpetas con clases cuyo nombre termina en `Page`, o carpetas llamadas `pages`, `pageObjects`, `po` |
| Login | `globalSetup`, proyectos `setup` o `storageState` en la config |
| Comando para un archivo | `package.json` → `scripts`. Si no hay script específico, escribe `npx playwright test <ruta-archivo>` y añade `(sin script propio)` |
| Entorno QA/PRE | Variables de entorno, archivos `.env*` (solo los nombres de variables, nunca sus valores) o proyectos de la config |
| Carpetas E2E por SPA | Localiza la carpeta de cada proyecto Playwright (la que contiene `package.json` y `playwright.config.*`) y, dentro, la carpeta de tests de cada flujo. Escribe las rutas exactas desde la raíz del repo |

## Al terminar
1. Actualiza «Última verificación» con la fecha de hoy.
2. Responde en el chat con una lista de las celdas que quedaron como `NO ENCONTRADO` y las celdas `⟨EQUIPO⟩` pendientes.
