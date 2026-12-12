# Informe · <CLAVE>

## Estado
| Campo | Valor |
|---|---|
| Fase actual | requisitos / plan / implementación / revisión / e2e / pr |
| Estado | pending / in_progress / awaiting_approval / blocked / completed |
| Siguiente acción | <qué hay que hacer a continuación y quién> |
| Bloqueos | <lista o «ninguno»> |
| Intentos de corrección en la fase actual | <n> de 3 |

---

## 1. Implementación
| Campo | Valor |
|---|---|
| Revisión del plan aplicada | <N> |
| Base / head | `<sha base>` → `<sha head>` (o «sin commit» + lista de archivos) |

Archivos modificados:
| Archivo | AC | Desviación respecto al plan |
|---|---|---|
| | | ninguna / <motivo> |

Comprobaciones:
| Carpeta | Comando | Resultado | Detalle si falla |
|---|---|---|---|
| | | passed / failed / not_run | |

## 2. Revisión
| Campo | Valor |
|---|---|
| Diff revisado | `<sha base>..<sha head>` |
| Revisor | subagente / agente revisor / humano |

| # | Gravedad (bloqueante / importante / menor) | Archivo:línea | Hallazgo | Estado |
|---|---|---|---|---|
| R-01 | | | | abierto / corregido / descartado (motivo) |

Decisión: `aprobado` / `requiere correcciones`.

## 3. E2E
| Campo | Valor |
|---|---|
| Validación | no aplica (motivo) / local / tras despliegue en QA (pendiente) / QA / PRE |
| Versión Angular probada | `<sha>` o «versión desplegada en <entorno>» |

| Test (`archivo`) | AC | Cambio realizado | Resultado | Clasificación del fallo |
|---|---|---|---|---|
| | | adaptado / creado / sin cambios | passed / failed / not_run | esperado (versión no desplegada) / regresión / test frágil / entorno |

## 4. PR (borrador)
**Repositorio:** <repo>
**Rama:** `feature/team/proj-<número>` → `<rama base>`
**Título:** `[<CLAVE>] <título del ticket en Jira>`

**Descripción:**
```markdown
## Ticket
[<CLAVE>](<enlace Jira>)

## Cambios
- <cambio> (AC-01)

## Pruebas
- Unitarias: <resultado>
- E2E: <resultado o «pendiente de despliegue en QA»>

## Riesgos y dependencias
- <lista o «ninguno»>

## PR relacionadas
- <PR del repo E2E, si existe>
```
