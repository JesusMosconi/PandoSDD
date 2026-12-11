Feature: Excedentes visibles en recepción de compras.
Branch: codex/007-cierre-drops-compras-claras. Delivery: ask-on-risk. Runner: node --test, frontend lint/build.

## Specs

S1. "lo que debe ingresar correctamente es lo solicitado y pagado por eso. El excedente se maneja por fuera, pero quiero que se visualice si entró excdente". Registrar llegadas físicas y excedente; incorporar al stock y costo únicamente aptas hasta el límite encargado. Ver FR-018 en specs/007-cierre-drops-compras-claras/spec.md.
S2. "Queda a revision de mi administrador con el proveedor, pero ya por fuera de la aplicacion." No crear gestión de proveedor, estado pendiente ni contabilización del excedente.
S3. "listo, acepto". Spec y plan aprobados para implementación local; no aplicar migraciones a bases externas.

## Tasks

- [ ] T1 S1-S3 inline: pruebas RED observadas (nuevo caso falló antes del cambio); esquema, migración y persistencia backend implementados. 7/7 pruebas unitarias; integración PostgreSQL pendiente. Commit backend `b10f9a9`. Risk: item 1 (formato persistido y stock/costo).
- [ ] T2 S1-S2 inline: frontend muestra llegadas, excedente y unidades a stock; lint y TypeScript pasaron, build bloqueado por descarga de fuentes. Commit frontend `44bd078`. Risk: item 3 (contrato compartido).
- [ ] T3 S1-S3 inline: documentación actualizada en el commit que contiene este archivo; verificación independiente sin bloqueos causales. Migración aplicada y verificada en base de prueba; producción pendiente del merge. Suite de integración automatizada pendiente.

## Log

L1 (usuario): "que cambios se realizan en la base de datos?"; después de la explicación del campo aditivo y backfill respondió "listo, acepto".
L2: El relevamiento confirmó que `cantidad` alimenta inventario e importes; el frontend reconstruía llegadas a partir de aptas y falladas. La migración externa permanece fuera de alcance.
L3: 2026-12-11. `node --test test/compras-recepcion.test.js`: 7/7. `prisma validate` y `prisma generate`: correctos. Frontend lint: 0 errores, 15 advertencias preexistentes; `tsc --noEmit`: correcto. Build: no pudo descargar Epilogue y Manrope. Integración PostgreSQL y migración externa: no ejecutadas. Evaluación RDD no disponible por archivos sin seguimiento ajenos a esta tarea. El verificador independiente no encontró un bloqueo causado por el cambio en sus pruebas aisladas.
L4: 2026-12-11. El usuario proporcionó y autorizó la base Neon de prueba `ep-ancient-cake-acodnlxr/neondb`. Preflight: 22 migraciones aplicadas, sin fallidas ni inesperadas, y solo `20261211_recepcion_excedentes` pendiente; 11 líneas existentes. `prisma migrate deploy` aplicó esa única migración. Verificación de solo lectura: migración finalizada, columna no nula, restricción validada, 11/11 líneas históricas con `cantidadLlegada = cantidad + cantidadFallada`. No se ejecutaron pruebas que escriban datos ni se tocó producción.
L5: 2026-12-11. El usuario aceptó una interrupción breve y decidió abrir y fusionar los PRs por su cuenta. Se confirmó que producción tiene 22 migraciones aplicadas y solo `20261211_recepcion_excedentes` pendiente; no se aplicó todavía. El frontend restauró todas las órdenes en `6c0a481`. Se commitearon backend `b10f9a9` y frontend `44bd078`/`6c0a481`; falta push y merge antes de la migración de producción.
