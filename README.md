# Feria Andina

Aplicación web *mobile-first* de gestión de catálogo, pedidos, stock y ventas para cooperativas artesanales de la Quebrada y la Puna. Desarrollada como MVP en equipo por **Cardón Software** para la cooperativa **«Manos de la Quebrada»**.

> **Repositorio de caso de estudio (Módulo 11):** copia personal con historial íntegro del [repositorio colaborativo original](https://github.com/FlorNV/feria-andina-integrador) (4 integrantes, sprints con GitHub Projects, code reviews y CI bloqueante).

---

## Caso de estudio · Mi aporte al proyecto

### El problema

Las cooperativas artesanales registraban pedidos, stock y ventas en cuadernos y por WhatsApp. Eso generaba pedidos perdidos, promesas de venta sin stock disponible y ninguna visibilidad consolidada de ventas por producto o por mes. Necesitaban una aplicación simple, operable desde el celular y sin depender de infraestructura costosa para correrla.

### Mi rol

Fui responsable de **Frontend y Bitácora de IA** dentro de un equipo de 4 personas (`Cardón Software`), y también participé en el desarrollo del **Backend (Sprint 1)** y en revisiones de código de la API:

- **Frontend *mobile-first* (`web/`):** construí la base en React 18, TypeScript estricto, Redux Toolkit, Vite y CSS Modules, y desarrollé las vistas completas del MVP: login accesible por rol (`#14`), catálogo público con indicadores de stock (`#16`), ABM de productos con validación local (`#17`), carrito con límite de stock y recuperación ante conflicto `409` (`#23` y fix `#50`/`#51`), gestión de estados de pedido con historial (`#24`) y panel de ventas con filtros de fecha (`#25`).
- **Backend (`api/`):** implementé el sistema de autenticación con hashing `scrypt` + `timingSafeEqual` y control de acceso por rol/cooperativa (`#13`), el catálogo público y ABM de productos con validación de *ownership* y baja lógica/física (`#15`), además de la depuración y refactorización de reglas de negocio (`#26`).
- **Calidad, revisiones y documentación:** revisé y aprobé PRs de backend (`#39`–`#41`), documenté la bitácora verificable de uso de IA, la medición de impacto y los acuerdos de retrospectiva (`#28`, `#52`, `#54`).

### Decisiones técnicas

- **Sincronización de stock en el carrito tras conflicto `HTTP 409` sin sobreingeniería:** cuando una cooperativa reduce el stock mientras un comprador está armando su pedido, la API rechaza `POST /pedidos` con `409` de manera atómica sin descontar stock. En el frontend decidí recargar automáticamente el catálogo y sincronizar `stockDisponible`, `precioUnitario` y `nombre` en `carritoSlice` —manteniendo visible la cantidad elegida para que el comprador decida bajarla o quitar el ítem—, descartando agregar *polling* o WebSockets por estar fuera del alcance del MVP (cubierto con test de regresión en [`PanelCarrito.test.tsx`](web/src/componentes/PanelCarrito.test.tsx)).
- **Contrato único OpenAPI 3 + TypeScript estricto (`0 any`):** alinear [`web/src/tipos/api.ts`](web/src/tipos/api.ts) 1 a 1 con [`docs/openapi.yaml`](docs/openapi.yaml) permitió detectar descalces reales en code review (como un `404` vs `403` en `POST /productos`) antes del cierre del sprint.
- **Persistencia JSON tipada + separación `vite.config.ts` / `vitest.config.ts`:** permitió levantar todo el proyecto en carpeta limpia usando solo Node.js 20+ (sin motor de base de datos externo), aislar los tests en memoria sin ensuciar `api/data/datos.json` y resolver un conflicto de tipos entre Vite 6 y Vitest 2.

### Cómo usamos la IA

Usé IA (`Antigravity`, en coordinación con el equipo usando `opencode` y `GitHub Copilot`) con validación humana obligatoria y registro cronológico de cada propuesta (**`aceptado`**, **`ajustado`** o **`descartado`**) en [`docs/bitacora.md`](docs/bitacora.md) y [`docs/bitacora-m7.md`](docs/bitacora-m7.md):

- **Validación técnica antes de aceptar:** antes de escribir el login (`RF1`), probé con `node -e` contra el seed real que el salt de `scrypt` requería `Buffer.from(saltHex, 'hex')`; aceptar el borrador inicial como *string* habría provocado errores `401` con las credenciales demo.
- **Descarte con criterio de alcance:** descartamos una propuesta inicial con PostgreSQL y caché de `npm` sin lockfile (que rompía GitHub Actions), y en el issue `#50` descarté la sugerencia de la IA de implementar actualización en tiempo real previa a confirmar porque excedía el alcance acordado del MVP.
- **Depuración y refactor guiados por tests:** ante un bug real en `RepositorioJson` (que reescribía `datos.json` durante operaciones de lectura), primero escribí un test en rojo en [`api/tests/repositorio.test.ts`](api/tests/repositorio.test.ts), apliqué el fix mínimo y luego extraje funciones puras en [`api/src/servicios/pedidos.servicio.ts`](api/src/servicios/pedidos.servicio.ts) manteniendo todos los tests en verde.

### Impacto

- **Velocidad medida (~6,9×):** pasamos de **~26,5 h estimadas sin IA** a **~3,8 h netas con IA** (~45 min de retrabajo total) para entregar RF1–RF5 completos ([`docs/impacto.md`](docs/impacto.md)).
- **Calidad verificable:** **98 tests automáticos** al cierre del MVP (`66` en `api/` + `32` en `web/`), ampliados a **99 tests** tras el fix de regresión `#51`, con **0 `any`** y CI bloqueante (`lint-y-tests`) en verde de principio a fin.
- **Detección temprana de defectos:** **10 hallazgos reales** detectados y resueltos antes del cierre (8 discrepancias de contrato previas al código, ajuste `404 → 403`, salto de línea en móvil `360px` y mutación espuria en `RepositorioJson`).
- **Usabilidad móvil verificada:** recorrido completo `publicar → pedir → estados → ventas` validado en emulación de iPhone (`375×812`) y Android (`360×800`) sin errores en consola, sin *overflow* horizontal y con áreas táctiles `≥ 44px`.

### Demo y Pitch

- [Ver Demo del proyecto (YouTube)](https://youtu.be/zto6WSlznwU) · [Ver Pitch del Módulo 8 (YouTube)](https://youtu.be/WiAV_7f8i6g)

---

## Documentación técnica del proyecto

### Funcionalidades del MVP

- **RF1 · Roles y login simple:** dos roles, `cooperativa` y `comprador`.
- **RF2 · ABM de productos con stock:** alta, baja y modificación de productos.
- **RF3 · Pedidos con límite de stock:** el comprador arma y confirma un pedido; no se puede pedir más que el stock disponible (`409`).
- **RF4 · Estados del pedido:** la cooperativa cambia el estado `recibido → preparado → entregado`.
- **RF5 · Panel de ventas:** ventas por producto y por mes.

## Stack

- **Front (`web/`):** React, TypeScript, Redux Toolkit, Vitest y Testing Library.
- **Back (`api/`):** Node.js, Express y persistencia en archivo JSON `api/data/datos.json` mediante una capa de repositorio tipada en TypeScript estricto.
- **CI:** GitHub Actions (lint + tests en cada PR).
- **Contrato de API:** [`docs/openapi.yaml`](docs/openapi.yaml).

## Estructura

- `web/` frontend.
- `api/` backend; la persistencia es `api/data/datos.json` (seed inicial versionado).
- `docs/` documentación, contrato de API y plan de trabajo.

## Puesta en marcha (carpeta limpia)

Requisitos: **Node.js 20+** (sin motor de base de datos externo). No se necesitan servicios adicionales.

```bash
git clone https://github.com/Leo-apu/feria-andina-T11.git
cd feria-andina-T11
```

### Instalar dependencias

```bash
cd api && npm install
cd ../web && npm install
```

### Levantar la aplicación

En dos terminales separadas:

```bash
# Terminal 1 · API (http://localhost:3000)
cd api
npm run dev
```

```bash
# Terminal 2 · Web (http://localhost:5173)
cd web
npm run dev
```

### Lint, tipos, tests y build

```bash
# API
cd api
npm run lint
npm run typecheck
npm test
npm run build   # opcional: compila a dist/

# Web
cd web
npm run lint
npm run typecheck
npm test
npm run build
```

> Los tests corren sobre un store en memoria o un archivo temporal y nunca modifican `api/data/datos.json`.

## Credenciales demo (seed)

El seed versionado en `api/data/datos.json` incluye estas cuentas de prueba (contraseña para todas: `demo1234`):

| Rol | Nombre | Email | Cooperativa |
|---|---|---|---|
| `cooperativa` | Rosa Vilte | `rosa@manosdelaquebrada.com` | Manos de la Quebrada |
| `cooperativa` | Marta Quispe | `marta@tejedorasdelnorte.com` | Tejedoras del Norte |
| `comprador` | Lucía Gómez | `lucia@comprador.com` | — |

## Documentación

- [`docs/openapi.yaml`](docs/openapi.yaml) · contrato oficial de la API (OpenAPI 3).
- [`docs/plan.md`](docs/plan.md) · equipo, roles, backlog y sprints.
- [`docs/qa-matriz.md`](docs/qa-matriz.md) · matriz de pruebas y auditoría QA.
- [`docs/bitacora.md`](docs/bitacora.md) · bitácora de uso de IA.
- [`docs/bitacora-m7.md`](docs/bitacora-m7.md) · bitácora de comunicación técnica y no técnica (Issue `#50`, PR `#51` y mensaje a cooperativa).
- [`docs/impacto.md`](docs/impacto.md) · medición de impacto.
- [`docs/retro-sprint.md`](docs/retro-sprint.md) · retrospectiva del sprint y acuerdos de acción.
- [`docs/acuerdos.md`](docs/acuerdos.md) · acuerdos de trabajo remoto del equipo.
- [`docs/cheatsheet.md`](docs/cheatsheet.md) · guía rápida del proyecto.
- [`CHANGELOG.md`](CHANGELOG.md) · cambios relevantes.

## Integración continua y protección de `main`

- **Workflow de CI:** [`.github/workflows/ci.yml`](.github/workflows/ci.yml) ejecuta el job requerido **`lint-y-tests`** en Node 20 sobre `push` a `main` y en cada `pull_request`. El job instala dependencias y corre `npm run lint` y `npm test` en `api/` y `web/` (omite una carpeta si aún no tiene `package.json`).
- **Protección activa de `main`:** requiere el check `lint-y-tests` en estado estricto (`strict: true`), exige **1 aprobación** de PR, aplica `enforce_admins` y no permite push directo ni force-push sobre `main`.
- **Flujo de PRs:** trabajar en ramas `feature/<issue>-<nombre>`, abrir PR hacia `main` referenciando la issue con `Closes #<issue>`, esperar la aprobación obligatoria y el check `lint-y-tests` en verde antes de mergear. Commits con **Conventional Commits** (`feat:`, `fix:`, `docs:`, `test:`, `chore:`).

## Equipo y flujo de trabajo

El equipo, roles, backlog priorizado y sprints están en [`docs/plan.md`](docs/plan.md).

## Próximos pasos (fuera del MVP)

- Pagos en línea.
- Envíos con seguimiento.
- Notificaciones.
- App nativa.
