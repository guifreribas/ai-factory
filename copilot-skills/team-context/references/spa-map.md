# Mapa de SPAs

> **Ejemplo ficticio.** Sustituye todos los valores por los de tus repos. Puedes generarlos con `ai-factory/prompts/fill-spa-map.md`.
> **Última verificación:** AAAA-MM-DD

Marcadores:
- `⟨POR RELLENAR⟩`: lo rellena Copilot leyendo los repos.
- `⟨EQUIPO⟩`: conocimiento del equipo que no está en el código.
- `NO ENCONTRADO (buscado en: …)`: Copilot no lo encontró. Lo debe revisar una persona.

---

## 1. SPAs

Ids válidos: `foo`, `bar`, `baz-checkout`, `baz-catalog`.
`baz-checkout` y `baz-catalog` comparten el repositorio `baz-spa` y se distinguen por el flujo.

| Campo | `foo` | `bar` | `baz-checkout` | `baz-catalog` |
|---|---|---|---|---|
| Nombre | Foo | Bar | Baz · Checkout | Baz · Catálogo |
| Alias | Foo, área de cliente | Bar, programa de puntos | checkout, pago | catálogo, búsqueda |
| Palabras clave | mi cuenta, perfil, datos personales | puntos, nivel, recompensas | carrito, pagar, método de pago, confirmación de compra | buscar, filtros, listado, ficha de producto |
| Ámbito habitual | sí | sí | sí | **no** (pedir confirmación) |
| Carpeta raíz en el workspace | `foo-spa` | `bar-spa` | `baz-spa` | (igual que `baz-checkout`) |
| Repo Azure DevOps | `foo-spa` | `bar-spa` | `baz-spa` | (igual que `baz-checkout`) |
| Rama base de las PR | `main` | `main` | `main` | (igual que `baz-checkout`) |
| Versión de Angular | 17.x | 17.x | 17.x | (igual que `baz-checkout`) |
| Estilo de la app | Standalone (`app.routes.ts` + `main.ts`) | Standalone (`app.routes.ts` + `main.ts`) | NgModules (`AppRoutingModule` en `app.module.ts`) | (igual que `baz-checkout`) |
| Gestor de paquetes | npm | npm | npm | (igual que `baz-checkout`) |
| Comando lint | `npm run lint` | `npm run lint` | `npm run lint` | (igual que `baz-checkout`) |
| Comando tests unitarios (una ejecución, sin watch) | `npm run test:ci` | `npm run test:ci` | `npm run test:app` (`ng test --watch=false`) | (igual que `baz-checkout`) |
| Comando build | `npm run build` | `npm run build` | `npm run build` | (igual que `baz-checkout`) |
| Comando servidor local | `npm start` | `npm start` | `npm start` | (igual que `baz-checkout`) |
| URL local de la SPA | `http://localhost:4200` | `http://localhost:4201` | `http://localhost:4202` | (igual que `baz-checkout`) |
| Archivo de rutas raíz | `src/app/app.routes.ts` | `src/app/app.routes.ts` | `src/app/app-routing.module.ts` | (igual que `baz-checkout`) |
| Rutas de primer nivel del flujo | `profile`, `settings`, `orders` | `login`, `points`, `rewards` | `checkout` (subrutas en `src/app/pages/checkout/checkout-routing.module.ts`) | `catalog` (subrutas en `src/app/pages/catalog/catalog-routing.module.ts`) |
| Carpetas de código del flujo | `src/app/views/` | `src/app/views/private/`, `src/app/views/public/` | `src/app/pages/checkout/` | `src/app/pages/catalog/` |
| Archivos i18n | `src/assets/i18n/{es-ES,en-GB}.json` | `src/assets/i18n/{es-ES,en-GB}.json` | `src/assets/i18n/{es-ES,en-GB}.json` | (igual que `baz-checkout`) |
| Proyecto Playwright (carpeta con `package.json` y config, relativa a `e2e-playwright`) | `projects/shared` | `projects/bar` | `projects/shared` | `projects/shared` |
| Carpeta E2E del flujo (relativa al proyecto Playwright) | `tests/e2e/foo` | `tests/e2e` | `tests/e2e/checkout` | `tests/e2e/catalog` |
| Specs transversales del flujo (patrón de nombre, sin distinguir mayúsculas, dentro de `tests/e2e/**`) | `*foo*` | (no aplica) | `*checkout*` | `*catalog*` |
| Page Objects del flujo (relativos al proyecto Playwright) | `pages/foo/`, `pages/common/` | `components/` | `pages/checkout/`, `pages/common/` | `pages/catalog/`, `pages/common/` |
| Script E2E del flujo | `npm run pw:foo` | `npm run pw:all` | `npm run pw:checkout` | `npm run pw:catalog` |

---

## 2. Repositorio E2E (Playwright)

| Campo | Valor |
|---|---|
| Carpeta raíz en el workspace | `e2e-playwright` (rama base `main`) |
| Archivo de configuración | Uno por proyecto: `projects/shared/playwright.config.ts` y `projects/bar/playwright.config.ts` |
| Origen del `baseURL` | Variable de entorno `BASE_URL`, cargada con `dotenv` desde el `.env` de cada proyecto |
| Cambiar el `baseURL` sin editar archivos | Definir `BASE_URL` en el propio comando. `dotenv` no sobrescribe variables ya definidas. PowerShell: `$env:BASE_URL="<url>"; npx playwright test <ruta-archivo>` |
| Proyectos definidos en la config | `chromium` |
| Helpers compartidos | `pages/common/base.page.ts`, `support/`, `fixtures/` |
| Mecanismo de login | Usuarios de prueba en variables de entorno (`TEST_USER_EMAIL`, `TEST_USER_PASSWORD`) |
| Datos de prueba | ⟨EQUIPO⟩: ¿los tests crean sus datos o usan datos fijos del entorno de QA? |
| Comando para ejecutar un archivo de test | `npx playwright test <ruta-archivo>` desde la carpeta del proyecto Playwright |
| Cómo se elige el entorno QA o PRE | Valor de `BASE_URL` en el `.env` del proyecto |
| ¿Se puede ejecutar contra localhost? | ⟨EQUIPO⟩ (sí / no / no probado) |

### Reglas para los archivos de entorno
- No modificar nunca los archivos `.env`. Para cambiar la URL, usar la variable en el comando.
- No copiar los valores de esos archivos (usuarios, contraseñas) en artefactos, informes ni PR.

---

## 3. Fuera de alcance de las skills

| Elemento | Motivo | Qué hacer |
|---|---|---|
| Librería `ui-kit` (repo propio, usada por todas las SPAs) | Cambios con impacto transversal | Registrar dependencia y bloquear esa parte (Procedimiento 2) |
| APIs de backend | Otro equipo y otro stack | Registrar dependencia y bloquear esa parte |
