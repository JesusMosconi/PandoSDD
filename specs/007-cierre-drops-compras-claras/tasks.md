# Tasks: cierre de drops y Compras claras

**Input**: [spec.md](spec.md), [plan.md](plan.md), [research.md](research.md), [data-model.md](data-model.md), [contracts/changes.md](contracts/changes.md)

**Estado**: implementación local autorizada por el usuario el 2026-12-08. La aplicación de migraciones y cualquier operación remota requieren autorización y destino específicos.
**Tests**: las pruebas de reglas son necesarias por la constitution y el plan; escribirlas antes del comportamiento nuevo y observar rojo → verde.
**Organización**: cuatro historias independientes, cada una con comprobación propia y rutas por repositorio. `[P]` solo indica superficies separadas y dependencias ya satisfechas; no autoriza trabajo paralelo ni remoto.

**Estado de comprobación 2026-12-08**: frontend alineado con `master` remoto sin descartar cambios locales; `npm ci`, TypeScript, lint y build de producción pasaron (el build necesitó acceso de red para Google Fonts). El usuario confirmó la revisión visual del panel, sin comprobación independiente con sesión propia. Las tres migraciones 007 se aplicaron exclusivamente en la rama Neon de prueba autorizada; Prisma informó 22 migraciones al día, 5 líneas anteriores con cero falladas y ningún ingreso confirmado sin fecha real. Compras y drops enfocados pasaron 33/33. La suite backend general actual terminó con 96/158 aprobadas, 26 fallidas y 36 omitidas; predomina el corte de inventario no conciliado en fixtures, un test de pagos exige otra rama y dos aserciones de checkout requieren investigación. No hubo push, PR ni despliegue.

## Corrección de flujo 2026-12-08

- [x] T021 [US3] Separar pedido y recepción: migración aditiva de fecha esperada/fecha real opcional, validación y servicios backend, pruebas de transición y compatibilidad, sin aplicar la nueva migración en un servicio externo sin autorización específica.
- [ ] T022 [US3] Rediseñar Nuevo ingreso en etapas Pedido, Recepción y Gestiones posteriores; usar placeholders sin valores pregrabados y conservar costos unitarios obligatorios en el pedido.
- [ ] T023 [US3] Verificar pruebas backend, TypeScript, lint, build y recorrido visual; registrar pendientes antes de cerrar.
- [x] T024 [US3] Registrar unidades falladas separadas de las aptas, calcular faltantes según llegada física y contar solo aptas para importe y stock; cubrir validación, huella, migración nueva y prueba integrada.
- [ ] T025 [US3] Mostrar llegada, falladas, aptas y faltantes en revisión y detalle; diferenciar las falladas para devolver de la gestión posterior de una partida apta.

## Phase 1: Setup

**Purpose**: aislar el trabajo y aprobar las decisiones de alto riesgo antes de tocar código.

- [x] T001 Revisar y aprobar expresamente el cambio de `LineaIngreso.cantidadEsperada`, la migración aditiva y el efecto de `cantidad` recibida sobre importes en `specs/007-cierre-drops-compras-claras/spec.md` y `specs/007-cierre-drops-compras-claras/plan.md`; confirmar autorización de implementación. No ejecutar migración en este paso.
- [x] T002 Verificar estado de `backend/`, `frontend/` y raíz; crear ramas de feature propias sin sobrescribir cambios ajenos, y anotar los nombres en `specs/007-cierre-drops-compras-claras/plan.md`.

---

## Phase 2: Foundational

**Purpose**: establecer contratos y datos compartidos para la recepción, sin desplegar nada.

- [x] T003 Revisar consumidores actuales de `coleccionId`, `/drops/categorias` y las líneas de `Ingreso`; cerrar la compatibilidad de despliegue escalonado en `specs/007-cierre-drops-compras-claras/contracts/changes.md`, preservando `colecciones: []` y el respaldo `cantidadEsperada=cantidad` cuando el campo se omite.

**Checkpoint**: contratos explícitos y aprobación de T001 antes de iniciar cualquier historia.

---

## Phase 3: User Story 1 - Cerrar un drop sin retirar sus productos (Priority: P1) 🎯 MVP

**Goal**: solo el drop vigente se promociona; los históricos con stock siguen vendiéndose por categoría; un retirado no admite asignaciones nuevas.

**Independent Test**: finalización por fecha y manual, retiro, asignación directa, edición con asociación histórica y venta de remanentes.

- [x] T004 [US1] Escribir pruebas fallidas de selección, visibilidad histórica y rechazo de asignación a retirado en `backend/test/drops.test.js`; incluir edición sin cambio de colección y creación de ficha desde Compras.
- [x] T005 [US1] Ajustar selección promocional en `backend/src/services/drops.js` y respuesta de `backend/src/routes/drops.routes.js`, manteniendo visible el producto históricamente activado sin modificar `backend/src/utils/visibilidad-producto.js` salvo que la prueba demuestre necesidad.
- [x] T006 [US1] Validar en `backend/src/routes/productos.routes.js` y `backend/src/routes/admin-compras.routes.js` toda asignación nueva o cambio hacia `Coleccion.activo=false`; conservar asignación igual durante edición y rechazar sin mutación.
- [x] T007 [US1] Excluir retirados de nuevas opciones y mostrar sin perder el valor histórico del producto editado en `frontend/src/components/AdminProductos.tsx`; coordinar el contrato de `frontend/src/types/coleccion.ts` si cambia.
- [ ] T008 [US1] Verificar `backend/test/drops.test.js` y rutas públicas de producto, carrito y checkout con stock remanente; ejecutar `npm.cmd test` desde `backend/`, registrar resultado y actualizar `docs/estado-actual/06-flujos-de-negocio.md`.

**Checkpoint**: US1 se puede demostrar sin las otras historias.

---

## Phase 4: User Story 3 - Comprender y registrar una recepción (Priority: P1)

**Goal**: comparación persistente por variante y confirmación solo de lo recibido, sin movimientos por líneas con cero unidades.

**Independent Test**: faltante parcial y total por línea, sobrante, revisión obsoleta, confirmación, reintento y consulta histórica.

- [ ] T009 [US3] Escribir pruebas fallidas de cantidad esperada/recibida, cero en una línea, cero en todo el ingreso, huella obsoleta e idempotencia en `backend/test/compras.test.js`; comprobar importes, partidas, movimientos y stock.
- [x] T010 [US3] Preparar migración ADITIVA nueva para `LineaIngreso.cantidadEsperada` en `backend/prisma/schema.prisma` y `backend/prisma/migrations/<nueva_migracion>/migration.sql`; inicializar registros previos con `cantidadEsperada=cantidad`, no editar migraciones aplicadas y ensayar solo en una base descartable cuyo destino y autorización se hayan verificado.
- [x] T011 [US3] Ampliar validación, creación, edición, resumen y huella en `backend/src/services/compras.js` y campos permitidos en `backend/src/routes/admin-compras.routes.js`; `cantidad` sigue siendo recibida, `cantidadEsperada` es entera no negativa y, si se omite, equivale a `cantidad`; una línea con cero recibido no crea partida/movimiento y el ingreso completo requiere al menos una unidad recibida.
- [ ] T012 [US3] Añadir cantidades esperada/recibida y diferencias claras al borrador, revisión y detalle confirmado en `frontend/src/components/AdminCompras.tsx` y `frontend/src/types/compra.ts`; invalidar visualmente revisión previa tras cada cambio, sin alterar confirmación idempotente.
- [ ] T013 [US3] Ejecutar prueba enfocada y `npm.cmd test` desde `backend/`; ejecutar `npm.cmd run lint` y `npm.cmd run build` desde `frontend/`; validar en base aislada `specs/007-cierre-drops-compras-claras/quickstart.md` y actualizar `docs/estado-actual/02-modelo-de-datos.md` y `docs/estado-actual/06-flujos-de-negocio.md`. No aplicar migración en producción.
- [ ] T023 [US3, FR-018] Conservar `cantidadLlegada` con migración aditiva nueva y backfill histórico, limitar stock y costo a aptas hasta lo encargado, mostrar excedente antes y después de confirmar, probar huella e idempotencia. Implementación local realizada; integración PostgreSQL pendiente de destino autorizado. No aplicar la migración en un servicio externo sin autorización específica.

**Checkpoint**: US3 se puede demostrar sin el rediseño integral de US4.

---

## Phase 5: User Story 2 - Presentar Categorías sin colecciones antiguas (Priority: P2)

**Goal**: página más clara con categorías, drop solo vigente y newsletter protagonista.

**Independent Test**: drop activo, solo históricos y ninguno; móvil/escritorio y estados del formulario.

- [x] T014 [US2] Comprobar en `backend/test/drops.test.js` que el contrato ya implementado en US1 entrega destacado solo activo y lista compatible vacía; agregar un caso faltante si es necesario, sin duplicar pruebas de US1.
- [x] T015 [US2] Eliminar lista de colecciones antiguas, reubicar newsletter y evitar tarjeta de histórico en `frontend/src/app/categorias/page.tsx`; ajustar `frontend/src/types/drop.ts` solo si cambia el contrato coordinado.
- [ ] T016 [US2] Comprobar newsletter, categorías y composición móvil/escritorio; ejecutar `npm.cmd run lint` y `npm.cmd run build` desde `frontend/`, y actualizar `docs/estado-actual/06-flujos-de-negocio.md`.

**Checkpoint**: US2 se puede demostrar independientemente del rediseño de Compras.

---

## Phase 6: User Story 4 - Consultar Compras e informes con claridad (Priority: P2)

**Goal**: tareas, filtros y hechos legibles sin cambiar resultados ni operaciones.

**Independent Test**: recorrer Ingresos, Historial, Informes y Detalle de hechos con datos de tipos distintos, estados vacíos/error, móvil y teclado.

- [ ] T017 [US4] Reordenar listado, ingreso, detalle y acciones por jerarquía de tareas en `frontend/src/components/AdminCompras.tsx` y encabezado de `frontend/src/app/admin/compras/page.tsx`, manteniendo la comparación visible de US3.
- [ ] T018 [US4] Separar filtros, resumen y eventos; mostrar en cada hecho solo fecha, tipo, cantidad e importes aplicables con etiquetas comprensibles en `frontend/src/components/AdminInformes.tsx`, sin cambiar consultas ni cálculos.
- [ ] T019 [US4] Verificar manualmente datos de todos los tipos de `frontend/src/types/informe.ts`, paginación, filtros, vacíos, errores y acceso por teclado en móvil/escritorio; ejecutar `npm.cmd run lint` y `npm.cmd run build` desde `frontend/` y actualizar `docs/estado-actual/06-flujos-de-negocio.md`.

**Checkpoint**: US4 conserva resultados previos y mejora comprensión de las vistas.

---

## Final Phase: Polish & Cross-Cutting Concerns

- [ ] T020 Verificar la spec completa con `specs/007-cierre-drops-compras-claras/quickstart.md`: pruebas backend, lint/build frontend, documentación de `docs/estado-actual/`, estado de los tres repositorios, migración solo en entorno autorizado y ninguna regresión en productos históricos, inventario o informes; registrar fallas, omisiones y pruebas pendientes antes de cierre.

---

## Dependencies & Execution Order

- T001 → T002 → T003 antes de código; T001 es una compuerta de revisión y autorización, no un permiso implícito.
- T004–T008 (US1) y T009–T013 (US3) son las historias P1; pueden planificarse separadamente, pero cada una conserva sus pruebas y documentación junto al comportamiento.
- T014–T016 (US2) dependen del contrato de destacado de US1; T017–T019 (US4) dependen de la comparación de US3.
- T020 depende de las cuatro historias terminadas. Cada repo se verifica y documenta por separado; no hay push, PR, despliegue ni migración externa implícitos.

## Parallel Execution Examples

- Tras T003, US1 en `backend/src/services/drops.js` y `frontend/src/components/AdminProductos.tsx` puede planificarse junto con US3 en `backend/src/services/compras.js` y `frontend/src/components/AdminCompras.tsx`, pero `backend/src/routes/admin-compras.routes.js` y las comprobaciones integradas requieren un único responsable coordinador.
- US2 no comienza su contrato público antes de T005. US4 no modifica `AdminCompras.tsx` simultáneamente con T012; se ejecuta después para evitar sobreescrituras.

## Implementation Strategy

MVP: US1. Después US3, US2 y US4, con comprobación independiente al cerrar cada historia. Esta estrategia no autoriza iniciar implementación: exige primero la aprobación de T001.

## Log de aclaraciones

L7 (usuario, 2026-12-11): "Que queden pendiente a decision con proveedor". Aclaración posterior: "Queda a revision de mi administrador con el proveedor, pero ya por fuera de la aplicacion. Porque depende de cada proveedor, lo que debe ingresar correctamente es lo solicitado y pagado por eso. El excedente se maneja por fuera, pero quiero que se visualice si entró excdente". La propuesta de FR-018 y la decisión 7 del plan esperan aprobación explícita antes de implementar o modificar el esquema.
L8 (usuario, 2026-12-11): "listo, acepto". Aprobó expresamente FR-018 y la decisión 7 del plan. Autorizó usar un modelo disponible para el relevamiento; la migración no se aplicará a ningún servicio externo sin autorización específica.
L9 (usuario, 2026-12-11): Proporcionó la URL de la base de prueba usada el 8/12 para aplicar la migración. Se verificó el destino `ep-ancient-cake-acodnlxr/neondb`, con 22 migraciones aplicadas y únicamente `20261211_recepcion_excedentes` pendiente. `prisma migrate deploy` aplicó esa migración; 11 líneas históricas conservaron `cantidadLlegada = cantidad + cantidadFallada`, la columna quedó no nula y la restricción validada. No se aplicó en producción ni se hicieron pruebas con escrituras de negocio.
L10 (usuario, 2026-12-11): Aceptó una interrupción breve para el despliegue de tesis. Autorizó commits y push de las ramas; abrirá y fusionará los PRs personalmente. Backend `b10f9a9`; frontend `44bd078` (excedentes) y `6c0a481` (órdenes). La migración de producción permanece pendiente hasta después del merge/despliegue.

L2 (usuario, 2026-12-08): Tiene una fecha esperada, que no me molesta que esté. El tema es que la fecha de recepcion se marca recien cuando llega la mercaderia.
L3 (usuario, 2026-12-08): El costo unitario ya se conoce y deberia cargarse.
L4 (usuario, 2026-12-08): Corregir deberia utilizarse en caso de que cuando se realiza la revision de que haya llegado todo en orden se detecta faltantes y devolver en caso de que unidades vengan falladas
L5 (usuario, 2026-12-08): Que cuente las aptas
L6 (usuario, 2026-12-09): Autorizó commits locales de la feature 007 sin push, manteniendo documentadas las fallas de la suite general. Backend: `22466c1` (drops) y `d8bf4a9` (pedido y recepción). Frontend: `eb072b2` (Categorías y selector) y `ce8e6fc` (Compras e informes). Las pruebas enfocadas pasaron 33/33 y el build frontend pasó con acceso de red; la suite general permanece 96 aprobadas, 26 fallidas y 36 omitidas.
