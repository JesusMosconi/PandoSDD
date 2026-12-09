# Research: cierre de drops y Compras claras

## Cierre y visibilidad

**Decision**: promoción según estado activo; visibilidad de productos según activación histórica y reglas habituales.
**Rationale**: `backend/src/services/drops.js` calcula el estado; `backend/src/utils/visibilidad-producto.js` exige `fechaActivacion` para productos asociados. El cierre no debe ocultar remanentes.
**Alternatives considered**: desasociar productos (pierde historia), ocultarlos (inmoviliza stock), seguir promocionando un histórico (contradice el cierre).

## Asignación administrativa

**Decision**: filtro visual más validación de servidor; preservar el ID histórico al editar otros campos.
**Rationale**: `AdminProductos.tsx` muestra todas las colecciones; `productos.routes.js` y la creación de ficha en `admin-compras.routes.js` aceptan `coleccionId` sin verificar `activo`.
**Alternatives considered**: solo filtrar selector (se evita por solicitud directa); quitar asociación previa (modifica historia sin necesidad).

## Recepción

**Decision**: persistir `cantidadEsperada` por línea y mantener `cantidad` como recibida; incluir ambas en resumen y huella.
**Rationale**: `cantidad` ya alimenta importes, partidas, movimientos y stock. Guardar la esperada permite ver la diferencia después; los registros previos toman esperada=recibida.
**Alternatives considered**: comparación solo en navegador (no persiste), entidad de pedido (fuera del alcance), reinterpretar `cantidad` (rompe contrato).

## Presentación y migración

**Decision**: reorganizar las vistas existentes y usar migración aditiva nueva, ensayada en base descartable autorizada.
**Rationale**: `AdminInformes.tsx` concatena atributos de hechos en una línea; la constitution prohíbe editar migraciones aplicadas.
**Alternatives considered**: solo cambiar colores (no mejora comprensión), rehacer informes (duplica flujos), modificar migración antigua (prohibido).
