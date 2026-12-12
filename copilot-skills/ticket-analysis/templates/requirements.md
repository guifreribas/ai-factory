# Requisitos · <CLAVE> · <título del ticket>

| Campo | Valor |
|---|---|
| Ticket | <CLAVE> · <enlace> |
| Origen | `jira` (lectura directa) / `pegado` (texto facilitado por el usuario) |
| Fecha de lectura | <AAAA-MM-DD HH:MM> |
| Plantilla de negocio | `sí` / `no` |

## SPA
| Id | Regla aplicada | Evidencia (texto literal) | Confianza |
|---|---|---|---|
| <id> | R1–R5 | «…» | alta / media |

## Resumen del cambio
<2-4 frases: qué cambia para el usuario final. Sin detalles de implementación.>

## Criterios de aceptación
Origen: `ticket` (literal del ticket), `comentario`, `prompt` (lo indicó el usuario) o `inferido` (deducido por la IA).
Todo criterio `inferido` queda `por confirmar` hasta que se aprueba el plan.

| ID | Criterio (comportamiento observable) | Origen | Estado |
|---|---|---|---|
| AC-01 | | | confirmado / por confirmar |

## Fuera de alcance
- <Lo que explícitamente no se hace.>

## Dependencias
| Tipo | Elemento | Qué haría falta | Bloquea |
|---|---|---|---|
| ui-kit / backend / otra SPA | | | sí / no |

## Preguntas abiertas
| # | Pregunta | Bloqueante | Respuesta |
|---|---|---|---|
| Q-01 | | sí / no | |

## Supuestos
- <Supuesto y motivo.>
