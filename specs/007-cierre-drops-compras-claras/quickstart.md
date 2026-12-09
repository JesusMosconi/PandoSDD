# Quickstart: validación prevista

## Prerrequisitos

- Ramas de feature en backend y frontend; preservar cambios locales ajenos.
- Base aislada y descartable, con destino autorizado, antes de ensayar migración. Nunca usar producción para ensayo.
- Sin agregar dependencias.

## Recorridos

1. Finalizar drops por fecha y manualmente: dejan de destacarse; sus productos disponibles siguen por categoría, carrito y checkout. Retirar otro: no puede asignarse ni por selector ni por solicitud directa; una edición con asociación previa sigue funcionando.
2. Categorías con drop activo, solo históricos y ningún drop: no hay listado antiguo, solo el vigente puede destacarse; newsletter y categorías se usan en móvil y escritorio.
3. En base aislada, crear un pedido con fecha esperada, cantidad encargada y costo unitario, sin fecha real ni cantidad recibida. Comprobar que no aumenta stock. Al llegar, completar fecha real y cantidad recibida distinta de la encargada; revisar, confirmar y reintentar. Separar llegadas y falladas; solo la cantidad apta aumenta stock y cuenta en el importe de mercadería. Probar una entrega completamente fallada sin stock nuevo. La diferencia queda consultable. Editar borrador tras revisar: huella anterior falla sin escritura.
4. Recorrer Pedidos e ingresos con más de diez registros y comprobar la paginación. Crear un pedido con la fecha local actual precargada, elegir variantes mediante búsqueda y comprobar talle y color. Durante la recepción, verificar que proveedor, fechas, cantidad encargada y costo se lean como datos hasta pulsar «Editar pedido»; la fecha real inicia con el día actual. Guardar la revisión y comprobar que el resumen aparece en un modal con opción de volver sin confirmar. Confirmar y revisar que la vista final sea breve. Abrir y cerrar Historial e informes; en Compras solo deben aparecer filtros de fechas y proveedor, sin filtros de producto, variante, canal ni comparación. Comprobar vacíos, errores, teclado y móvil/escritorio.

## Comandos de cierre tras implementar

```text
backend/: npm.cmd test
frontend/: npm.cmd run lint
frontend/: npm.cmd run build
```

Backend no declara scripts de lint ni build. Este documento no autoriza ejecutar migraciones ni servicios externos.
