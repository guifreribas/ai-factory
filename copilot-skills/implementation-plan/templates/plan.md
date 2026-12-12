# Plan · <CLAVE> · revisión <N>

| Campo | Valor |
|---|---|
| SPA | <id> |
| Repositorio / carpeta | <carpeta raíz> |
| Rama | `feature/team/proj-<número>` |
| Rama base y commit | `<rama base>` @ `<sha corto>` |
| Estado del árbol de trabajo antes de empezar | limpio / con cambios previos: <lista> |

## Enfoque
<2-4 frases: cómo se resuelve y por qué así. Si había alternativas, cuál se descarta y por qué.>

## Cambios por archivo
| # | Archivo | Cambio | AC |
|---|---|---|---|
| 1 | `ruta/archivo.ts` | <qué se modifica, concreto> | AC-01 |

## Especificación de tests unitarios
Un bloque por criterio. Los `it` describen el comportamiento, no la implementación.

```ts
describe('<Componente o servicio>', () => {
  // AC-01
  it('<comportamiento esperado>', () => {});
});
```

## Impacto E2E
Superficie observable que cambia (Procedimiento 3 de `team-context`):

| Elemento | Tipo (clase / texto / clave i18n / ruta / DOM) | Coincidencias en E2E (`archivo:línea`) | Acción | Validable |
|---|---|---|---|---|
| | | | adaptar test / crear test / conservar clase / sin impacto detectado | local / tras despliegue en QA |

Cambios de estructura del DOM no cubiertos por la búsqueda: <lista o «ninguno»>.

## Riesgos
| Riesgo | Mitigación |
|---|---|
| | |

## Decisiones abiertas
- <Lo que necesita respuesta del usuario antes o durante la implementación.>

## Aprobación
| Revisión | Decisión | Fecha | Comentarios |
|---|---|---|---|
| <N> | aprobado / cambios pedidos | | |
