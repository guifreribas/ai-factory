# Convenciones del equipo

## Tickets
- Formato de clave: `PROJ-<número>` ⟨EQUIPO: verificar el prefijo real⟩.
- Un ticket afecta normalmente a una sola SPA. Si un ticket tiene subtareas en dos SPAs, cada SPA lleva su propia rama y su propia PR.

## Workspaces
Se trabaja con un workspace por SPA. Todos incluyen el repo de Playwright y la carpeta `ai-factory`.

| Workspace | SPA abierta | Ids posibles |
|---|---|---|
| `baz.code-workspace` | `baz-spa` | `baz-checkout`, `baz-catalog` |
| `foo.code-workspace` | `foo-spa` | `foo` |
| `bar.code-workspace` | `bar-spa` | `bar` |
| `all.code-workspace` | Las 3 SPAs | Todos (solo para tickets que tocan varias SPAs o para portar código entre ellas) |

## Indicar la SPA en Jira (opcional)
Si no se puede editar la descripción, añade un comentario con una línea exacta:

```
[AI-SPA] <id>
```

Ids válidos: `foo`, `bar`, `baz-checkout`, `baz-catalog`.
Alternativa sin tocar Jira: añadir `spa=<id>` al prompt inicial, por ejemplo `/feature-workflow PROJ-1234 spa=baz-checkout`.

## Ramas
- Formato: `feature/team/proj-<número>`, todo en minúsculas.
- Ejemplo: ticket `PROJ-1234` → rama `feature/team/proj-1234`.
- Se crea desde `origin/<rama base>` (rama base en `spa-map.md`) después de `git fetch origin`.
- Una rama por ticket y por repositorio. En el repo de Playwright se usa el mismo nombre de rama.

## Commits
- El agente **no hace commits**. Deja los cambios sin confirmar para que el usuario los revise y haga el commit.
- Formato del mensaje (para el usuario): ⟨EQUIPO: convención del equipo, si existe⟩.

## Pull Requests
- Una PR por repositorio modificado.
- Título: `[PROJ-<número>] <título del ticket en Jira, literal>`.
- Ejemplo: `[PROJ-1234] Cambiar texto del botón de confirmación`.
- La descripción se genera con la plantilla de la sección «PR» de `report.md`.

## Artefactos de trabajo
- Ubicación: carpeta `tasks/<CLAVE>/` dentro de la raíz del workspace llamada `ai-factory` (por ejemplo `ai-factory/tasks/PROJ-1234/`).
- Archivos: `requirements.md`, `plan.md`, `report.md`. Cada skill copia su plantilla desde su propia carpeta `templates/`.
- No se versionan (`tasks/` está en `.gitignore`).

## Acciones permitidas y no permitidas
| Acción | Permitida |
|---|---|
| Leer archivos de cualquier raíz del workspace | sí |
| `git status`, `git diff`, `git log`, `git fetch origin`, `git rev-parse` | sí |
| Crear la rama local del ticket (`git switch -c`) | sí, en la fase de implementación |
| Editar archivos de la SPA y del repo de Playwright | sí, solo después de aprobar el plan |
| Editar `.env`, `bar.env`, `package.json`, `package-lock.json`, `angular.json`, configs de Playwright | **no**, salvo que el plan aprobado lo indique explícitamente |
| `git commit`, `git push`, `git stash`, `git reset`, `git checkout -- <archivo>` | **no** |
| Crear PR, comentar o cambiar estados en Jira | **no**, sin autorización explícita del usuario en el chat para esa acción concreta |
| `npm install` | **no**. Si faltan dependencias, detente y pide al usuario que lo ejecute |
