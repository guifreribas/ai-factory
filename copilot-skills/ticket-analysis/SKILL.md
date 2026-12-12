---
name: ticket-analysis
description: Convierte un ticket de Jira (pegado en el chat) en requirements.md con la SPA identificada, criterios de aceptación con ID, dependencias y preguntas abiertas. Úsala cuando haya que analizar un ticket antes de planificar, dentro o fuera de /feature-workflow.
---

# Análisis del ticket

## Entradas
- Clave del ticket.
- Texto del ticket pegado por el usuario: título, descripción, comentarios.
- `spa=<id>` si el usuario lo indicó.

## Salida
`ai-factory/tasks/<CLAVE>/requirements.md`, creado a partir de `templates/requirements.md` (en esta carpeta).

## Procedimiento
1. Carga la skill `team-context` (lee `../team-context/SKILL.md` y sus dos archivos de `references/`).
2. Crea la carpeta `ai-factory/tasks/<CLAVE>/` si no existe y copia la plantilla como `requirements.md`. Si el archivo ya existe, léelo y actualízalo en lugar de sobrescribirlo.
3. **Metadatos:** clave, título literal del ticket, Origen = `pegado`, fecha y hora actuales. Plantilla de negocio = `sí` si la descripción sigue secciones fijas de una plantilla (por ejemplo «Criterios de aceptación», «Contexto», «Alcance»); si no, `no`.
4. **SPA:** aplica el Procedimiento 1 de `team-context` (R0–R5). Si el resultado es «sin identificar» o un id que no está abierto en el workspace, escribe la sección con lo que tengas y detente siguiendo las instrucciones de ese procedimiento.
5. **Resumen del cambio:** 2-4 frases sobre lo que cambia para el usuario final. Sin detalles técnicos.
6. **Criterios de aceptación:**
   - Si el ticket tiene una sección de criterios: copia cada criterio de forma literal. Origen = `ticket`, Estado = `confirmado`.
   - Si hay criterios en comentarios: Origen = `comentario`, Estado = `confirmado`.
   - Si el usuario dio criterios en el chat: Origen = `prompt`, Estado = `confirmado`.
   - Si no hay criterios explícitos: dedúcelos de la descripción. Cada criterio describe **un** comportamiento observable y verificable («Al pulsar X se muestra Y»). Origen = `inferido`, Estado = `por confirmar`.
   - Numera AC-01, AC-02… en orden de aparición.
   - Un criterio por fila. Si una frase del ticket contiene dos comportamientos, sepáralos en dos criterios.
7. **Fuera de alcance:** lo que el ticket excluye explícitamente. Si no excluye nada, escribe «No indicado en el ticket».
8. **Dependencias:** aplica el Procedimiento 2 de `team-context`. Para saber si un componente pertenece a `ui-kit`, busca su selector en el código de la SPA: si el import viene de `@acme/ui-kit` (o del paquete de ui-kit que aparezca en `package.json`), pertenece a la librería.
9. **Preguntas abiertas:** añade una pregunta por cada uno de estos casos:
   - el ticket se contradice (bloqueante);
   - un criterio inferido tiene dos interpretaciones razonables con resultados distintos (bloqueante);
   - falta un texto literal necesario: copy, traducciones a otros idiomas (no bloqueante si se puede usar un marcador temporal claramente identificado; bloqueante si no);
   - la SPA tiene confianza `media` (no bloqueante).
10. **Supuestos:** cada decisión que hayas tomado sin evidencia literal en el ticket, con su motivo.

## Reglas
- No leas código más allá de lo necesario para la SPA (paso 4) y las dependencias (paso 8). El análisis técnico es de `implementation-plan`.
- No inventes textos de interfaz ni traducciones.
- Cita entre comillas «…» el texto literal del ticket cuando lo uses como evidencia.
