# Preparación de publicación 007

Este documento es una lista de comprobación local. No autoriza push, despliegue ni operaciones sobre producción.

## Estado verificado el 2026-12-08

- El usuario confirmó que revisó visualmente el panel de administración; no se repitió esa comprobación con una sesión propia.
- Las pruebas enfocadas de Compras y drops pasaron 33/33 en la rama Neon de prueba autorizada.
- La suite backend completa terminó con 96 aprobadas, 26 fallidas y 36 omitidas. Predominan errores de corte de inventario en fixtures heredados; un test de pagos exige otra rama Neon y dos aserciones de checkout requieren investigación. No se considera una suite aprobada.
- TypeScript, lint y build de producción del frontend pasaron al ejecutar el build con acceso de red para descargar las fuentes.
- Backend: commits locales `22466c1` (drops) y `d8bf4a9` (pedido/recepción); frontend: `eb072b2` (categorías y selector) y `ce8e6fc` (Compras e informes). La documentación se registra en un commit local separado. No hubo push.

## Antes de publicar

- Conjunto candidato para los PR, sujeto a revisión final:
  - Documentación (`PandoSDD`): `docs/estado-actual/02-modelo-de-datos.md`, `docs/estado-actual/06-flujos-de-negocio.md` y `specs/007-cierre-drops-compras-claras/`.
  - Backend (`PandoCbaV2`): `prisma/schema.prisma`, las tres migraciones `20261208_*`, `src/routes/admin-compras.routes.js`, `src/routes/drops.routes.js`, `src/routes/productos.routes.js`, `src/services/compras.js`, `src/services/drops.js`, `test/compras.test.js`, `test/compras-recepcion.test.js`, `test/drops.test.js` y `test/soporte/escenario.js`.
  - Frontend (`PandoCbaFrontend`): `src/app/admin/compras/page.tsx`, `src/app/categorias/page.tsx`, `src/components/AdminCompras.tsx`, `src/components/AdminInformes.tsx`, `src/components/AdminProductos.tsx` y `src/types/compra.ts`.
  - Excluir los cambios preexistentes de `backend/src/jobs/`, `.codex-006/`, `specs/003-*`, archivos de respaldo y documentos ajenos a 007.
- [x] Separar los cambios 007 de los archivos ajenos en backend y frontend; `git diff --cached --check` pasó antes de cada commit. La documentación se separa en su propio commit. No se incluyeron credenciales en los archivos candidatos revisados.
- [ ] Cerrar la suite backend completa o documentar y aislar cada falla heredada en una base adecuada; completar los recorridos funcionales de drops, pedidos, recepción e informes. El build frontend pasó y el usuario confirmó su revisión visual.
- [ ] Publicar ramas de feature y revisar PR independientes para backend, frontend y documentación. Confirmar las ramas base y los despliegues automáticos reales antes de fusionar.
- [ ] Probar la versión candidata completa contra una base de prueba con el mismo historial de migraciones que producción.
- [ ] Verificar el destino y estado de migraciones de Neon producción; obtener un respaldo recuperable inmediatamente antes de la ventana de cambio.

## Ventana coordinada de producción

Las migraciones `20261208_pedido_fecha_esperada` y `20261208_recepcion_cantidad_esperada` agregan columnas obligatorias sin valores por defecto para nuevas escrituras. El backend anterior no las envía; el backend nuevo las necesita. Por eso no debe quedar atendiendo escrituras una versión anterior después de migrar ni una versión nueva antes de migrar.

1. Confirmar autorización separada de la migración y del despliegue, incluidos destino, credencial y ventana.
2. Suspender temporalmente las escrituras de compras y comprobar el respaldo y el historial de migraciones.
3. Aplicar las tres migraciones 007 en orden y verificar el estado final.
4. Desplegar el backend compatible y comprobar salud, acceso administrativo y creación/recepción de un pedido de prueba controlado.
5. Desplegar el frontend y recorrer drops, Compras e informes en producción sin modificar datos reales innecesariamente.
6. Rehabilitar las escrituras y supervisar errores. Si falla, detener las escrituras y decidir recuperación con el respaldo; no revertir migraciones a ciegas.
