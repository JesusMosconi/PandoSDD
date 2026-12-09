# Data model: cierre de drops y Compras claras

## Coleccion y Producto

- Campos existentes del drop: `activo`, `fechaActivacion`, `fechaFinalizacion`, `fechaCierre`. Retirado implica `activo=false`; finalizado implica cierre o fin de fecha. Solo activo puede destacarse.
- `Producto.categoriaId` sigue siendo la navegación permanente y `coleccionId` la asociación histórica opcional. Una asignación nueva requiere drop no retirado. Una edición que conserve el ID actual es válida.
- El cierre no anula `fechaActivacion` ni altera las reglas actuales de publicación y disponibilidad.

## Ingreso y LineaIngreso

- `Ingreso`: el borrador representa un pedido pendiente con `fechaCompra` y `fechaEsperada`. `fechaRecepcion` es opcional hasta registrar la llegada y obligatoria al confirmar. La nueva migración respalda registros históricos con su fecha de recepción. Revisión y confirmación son pasos distintos.
- `LineaIngreso.cantidad`: unidades recibidas, único valor usado para importes, partidas, movimientos y stock.
- Nuevo `LineaIngreso.cantidadEsperada`: entero no negativo por variante. `cantidad` puede ser cero en una línea con faltante total; esa línea no crea partida ni movimiento. La confirmación exige al menos una unidad llegada (apta o fallada) en el ingreso completo.
- Nuevo `LineaIngreso.cantidadFallada`: entero no negativo, con cero predeterminado para registros y clientes anteriores. `cantidad` representa unidades aptas; unidades llegadas = aptas + falladas. Faltante = máximo entre cero y encargadas menos llegadas. Las falladas quedan registradas para devolución, pero no crean partidas, movimientos ni importe de mercadería. Una entrega totalmente fallada puede confirmarse sin stock nuevo.
- Registros existentes: migrar `cantidadEsperada=cantidad`, sin diferencias ficticias. La huella de resumen incluye ambas cantidades. Correcciones/devoluciones/anulación posteriores conservan sus mecanismos actuales.

## Hecho de informe

- Mantiene tipo, fecha y atributos opcionales de cantidad, importe y motivo. Sin cambio de cálculo ni persistencia; mostrar solo los presentes, sin convertir ausencia en cero.
