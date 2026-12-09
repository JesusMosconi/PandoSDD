# Contracts: cambios previstos

## Drops y productos

- `GET /drops/categorias`: `destacado` es solo el drop activo o `null`; `colecciones` se mantiene temporalmente como `[]` hasta coordinar consumidores.
- Escrituras de producto y ficha desde Compras: nueva asignación a `Coleccion.activo=false` se rechaza sin mutación; edición que conserva la asociación histórica se permite.
- Productos de drops activados históricamente siguen disponibles por categoría si cumplen visibilidad y stock.

## Compras

- `POST /admin/compras` y `PUT /admin/compras/:id`: un pedido nuevo lleva `fechaCompra`, `fechaEsperada`, `varianteId`, `cantidadEsperada` y `costoUnitario`; no exige `fechaRecepcion` ni `cantidad` recibida hasta registrar la llegada. Entonces ambas se informan antes del resumen y la confirmación. Clientes anteriores pueden omitir `fechaEsperada` si envían `fechaRecepcion` (respaldo = fecha real).
- `GET /admin/compras/:id` y `POST /admin/compras/:id/resumen`: ambas cantidades por línea; `huellaResumen` refleja las dos. El frontend calcula y muestra la diferencia.
- `POST /admin/compras/:id/confirmacion`: conserva `claveOperacion` y `resumenAceptado`; huella obsoleta se rechaza sin mutación; reintento idéntico conserva idempotencia.
- Si un cliente omite `cantidadEsperada`, se usa el valor de `cantidad` como respaldo compatible. Una línea puede declarar cero apto; el ingreso solo se confirma si suma al menos una unidad llegada. Verificar compatibilidad antes de desplegar backend y frontend por separado.
- `cantidadFallada` es opcional en las escrituras y vale cero si se omite. `cantidad` es la cantidad apta: llegadas = `cantidad + cantidadFallada`. El costo de mercadería y el stock se calculan solo con `cantidad`; el resumen y la huella incluyen falladas. Si todas las llegadas son falladas, se puede confirmar sin partidas ni movimientos.
- Contratos de informes sin cambios; cambia solo su presentación. La nueva migración no es compatible con escrituras del backend anterior; un pedido pendiente con `fechaRecepcion=null` tampoco es compatible con el frontend anterior. Coordinar versiones antes de desplegar.

## Consumidores verificados al iniciar implementación

- `frontend/src/app/categorias/page.tsx` es el consumidor de `/drops/categorias`; se mantiene `colecciones: []` para compatibilidad mientras la página deja de representarlo.
- `frontend/src/components/AdminProductos.tsx` usa `GET /colecciones` para selector y filtro. El filtro histórico conserva todas las colecciones; solo el selector de nueva asignación excluye retirados.
- `frontend/src/components/AdminCompras.tsx` es el consumidor de las líneas de ingreso. El backend acepta solicitudes antiguas sin `cantidadEsperada` y adopta `cantidadEsperada=cantidad`, por lo que el backend puede prepararse antes de la interfaz nueva. No desplegar una interfaz que envíe el campo nuevo contra un backend que aún no lo acepte.
