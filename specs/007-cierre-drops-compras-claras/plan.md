# Implementation Plan: cierre de drops y Compras claras

**Branch**: `codex/007-cierre-drops-compras-claras` en raíz, `backend/` y `frontend/` | **Date**: 2026-12-08 | **Spec**: [spec.md](spec.md)

**Input**: Spec y plan aprobados para implementación local el 2026-12-08. No se autorizó aplicar migraciones ni desplegar.

## Summary

Separar la promoción temporal del drop de la venta permanente por categoría; bloquear nuevas asignaciones a drops retirados; sustituir colecciones antiguas por newsletter; rediseñar Compras y persistir cantidades esperadas junto a las efectivamente recibidas antes de confirmar inventario.

## Technical Context

**Language/Version**: JavaScript ESM en backend y TypeScript estricto en frontend.
**Primary Dependencies**: Express 5, Prisma 7, PostgreSQL; Next.js 16 y React 19.
**Storage**: `Ingreso` y `LineaIngreso` en PostgreSQL; migración nueva y aditiva.
**Testing**: `backend/test/drops.test.js`, `backend/test/compras.test.js`, `npm.cmd test`; `npm.cmd run lint` y `npm.cmd run build` en frontend; recorrido visual móvil/escritorio. Backend carece de lint/build.
**Target Platform**: aplicación web y API existentes.
**Project Type**: repositorios separados de backend, frontend y documentación.
**Performance Goals**: conservar paginación y evitar consultas por fila.
**Constraints**: no leer `.env`, instalar dependencias, editar migraciones aplicadas ni tocar servicios externos sin autorización y destino verificado.
**Scale/Scope**: cuatro historias de la spec; el borrador funciona como pedido pendiente hasta la recepción, sin tabla ni estado de orden separados.

## Constitution Check

*Gate previo: pasa condicionado a revisión explícita de esquema y cálculo antes de implementar.*

- Las reglas de asignación, visibilidad y recepción permanecen en backend; frontend presenta y usa su capa de API/BFF existente.
- `LineaIngreso` requiere migración versionada NUEVA, sin editar migraciones anteriores. No ejecutarla sin verificar destino y autorización.
- Rutas modificadas mantienen autorización administrativa, `asyncHandler`, validación y listas explícitas de campos permitidos.
- No cambia el precio publicado ni el margen. La cantidad recibida ya alimenta el importe de compra; revisar expresamente este efecto al aprobar el plan.
- Pruebas backend para reglas nuevas; lint/build frontend; actualizar `docs/estado-actual/` con cada cambio.

## Design Decisions

1. `activo=false` significa retirado; `fechaCierre` o fecha final cumplida significa finalizado. Solo un drop verdaderamente activo puede promocionarse. `fechaActivacion` permanece como evidencia de lanzamiento histórico para la venta de productos disponibles.
2. Filtrar drops retirados del selector y rechazar asignaciones nuevas o cambios a un ID retirado en servidor, incluso al crear ficha desde Compras. Permitir editar un producto conservando su asociación histórica.
3. `/drops/categorias` entrega `destacado` solo para el activo y `colecciones: []` durante la transición compatible. La UI elimina la lista antigua y dedica su espacio al newsletter, sin perjudicar categorías.
4. `LineaIngreso.cantidad` conserva su significado de unidades recibidas, usado por importes, partidas, movimientos y stock. Agregar `cantidadEsperada` persistida. Para registros anteriores y clientes que omitan el nuevo campo, usar `cantidadEsperada=cantidad` para no inventar faltantes. Permitir cero recibido en una línea, sin crear partida ni movimiento para ella; exigir al menos una unidad recibida en el ingreso antes de confirmar. Incluir ambas cantidades en la huella del resumen; no crear seguimiento de pendientes.
5. Reordenar Compras por tarea: listado/ingreso, detalle, historial e informes. Cada hecho separa tipo, fecha, cantidad e importes aplicables; no se cambian cálculos ni filtros.
6. La corrección acordada separa pedido (fecha esperada, cantidades encargadas y costo conocido) de recepción (fecha real y cantidades recibidas). El resumen y la confirmación exigen fecha real. La migración hace opcional `fechaRecepcion`, respalda históricos y requiere desplegar frontend y backend coordinadamente. La nueva interfaz usa placeholders en vez de valores precargados; correcciones y devoluciones aparecen solo tras confirmar.
7. **Aprobada el 2026-12-11:** persistir `LineaIngreso.cantidadLlegada` mediante una migración aditiva nueva; para registros previos, inicializarla con `cantidad + cantidadFallada`, sin inventar excedentes. Mantener `cantidad` como unidades aptas incorporadas al stock y costo, con límite `min(cantidadEsperada, cantidadLlegada - cantidadFallada)`. Mostrar `max(0, cantidadLlegada - cantidadEsperada)` como excedente físico y, cuando corresponda, las unidades aptas no incorporadas. Incluir `cantidadLlegada` en la huella de revisión y validar las relaciones entre cantidades en el backend. No crear estado pendiente, flujo de aprobación, ajuste de precio ni gestión de proveedor: esa resolución es externa. Verificar el efecto en datos históricos, partidas, importes, stock e idempotencia antes de ejecutar cualquier migración; frontend y backend deben desplegarse coordinadamente.

## Constitution Re-check After Design

Sin dependencia nueva ni bypass de autorización. La migración y el efecto de cantidad recibida sobre importes son de alto riesgo: revisar spec y plan expresamente antes de implementar; ensayar migración solo en base aislada. Probar catálogo, carrito y checkout al preservar productos de drops cerrados. No se prevé nueva excepción de constitution.

## Project Structure

### Documentation (this feature)

```text
specs/007-cierre-drops-compras-claras/
├── spec.md
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
└── tasks.md                 # fase posterior
```

### Source Code (rutas previstas)

```text
backend/prisma/{schema.prisma,migrations/}
backend/src/services/{drops,compras}.js
backend/src/routes/{drops,productos,admin-compras}.routes.js
backend/test/{drops,compras}.test.js
frontend/src/app/{categorias,admin/compras}/page.tsx
frontend/src/components/{AdminProductos,AdminCompras,AdminInformes}.tsx
frontend/src/types/{drop,compra}.ts
docs/estado-actual/{02-modelo-de-datos,06-flujos-de-negocio}.md
```

**Structure Decision**: mantener los tres repositorios; `tasks.md` precisará archivos adicionales si se descubren dependencias.
