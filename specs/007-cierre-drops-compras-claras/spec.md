# Feature Specification: cierre de drops y Compras claras

**Feature Branch**: pendiente de crear en cada repositorio afectado
**Created**: 2026-12-08
**Status**: Aprobada para implementación local el 2026-12-08; aplicación de migración y despliegue pendientes de autorización separada
**Input**: Acuerdos del 8 de diciembre de 2026 sobre cierre de drops, página Categorías y claridad visual y control de recepción en Compras.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Cerrar un drop sin retirar sus productos (Priority: P1)

Como visitante, quiero seguir encontrando en sus categorías los productos disponibles de un drop finalizado, sin que la tienda lo presente como una campaña vigente. Como administrador, quiero que un drop retirado no se pueda elegir para asignar productos nuevos.

**Why this priority**: Evita promocionar campañas terminadas y permite vender existencias remanentes sin reutilizar un drop retirado.

**Independent Test**: Finalizar y retirar drops con productos disponibles; comprobar la presentación pública, la navegación por categorías y la asignación administrativa de colecciones.

**Acceptance Scenarios**:

1. **Given** un drop que llega a su fecha de fin o se finaliza manualmente con productos disponibles, **When** un visitante abre Inicio y Categorías, **Then** el drop no se presenta como vigente o destacado y sus productos disponibles siguen encontrándose por sus categorías habituales.
2. **Given** un drop retirado, **When** el administrador crea o edita un producto, **Then** ese drop no aparece como opción para una nueva asignación.
3. **Given** un drop retirado, **When** se intenta asignarlo a un producto por una vía distinta del selector, **Then** la operación se rechaza sin cambiar el producto.
4. **Given** un producto ya asociado a un drop que luego se retira, **When** se consulta o edita el producto sin cambiar su colección, **Then** se conserva la asociación histórica y no se bloquea su venta por categoría si cumple las reglas habituales de visibilidad y stock.

---

### User Story 2 - Presentar Categorías sin colecciones antiguas (Priority: P2)

Como visitante, quiero ver las categorías y un espacio de suscripción claro, sin una lista de drops antiguos que parezcan campañas actuales.

**Why this priority**: Reduce ruido visual y refuerza la distinción entre categorías permanentes y drops temporales.

**Independent Test**: Abrir Categorías con un drop activo, con solo drops finalizados y sin drops; revisar la composición en tamaños móvil y escritorio.

**Acceptance Scenarios**:

1. **Given** drops antiguos, **When** se abre Categorías, **Then** no aparece un listado de colecciones pasadas.
2. **Given** un drop vigente, **When** se abre Categorías, **Then** solo ese drop puede ocupar el espacio promocional de drop.
3. **Given** ningún drop vigente, **When** se abre Categorías, **Then** no aparece una tarjeta de drop finalizado, retirado o agotado como sustituto.
4. **Given** la página de Categorías, **When** se ve en móvil o escritorio, **Then** el espacio liberado por el listado anterior se utiliza para dar protagonismo al newsletter sin ocultar ni dificultar el acceso a las categorías.

---

### User Story 3 - Comprender y registrar una recepción (Priority: P1)

Como administrador, quiero ver una pantalla de Compras ordenada, comparar la cantidad esperada con la efectivamente recibida por variante y confirmar solo después de revisar el resumen. La recepción debe ser sencilla de entender antes de que modifique el stock.

**Why this priority**: La confirmación genera movimientos de inventario; una diferencia física debe ser visible antes de ejecutarla.

**Independent Test**: Preparar un ingreso con varias variantes, registrar una diferencia y revisar qué cantidad aumentaría el stock antes de confirmar.

**Acceptance Scenarios**:

1. **Given** un ingreso en borrador, **When** se cargan cantidades esperadas y recibidas por variante, **Then** se muestran ambas y se señalan claramente las diferencias antes de confirmar.
2. **Given** una diferencia entre cantidad esperada y recibida, **When** el administrador revisa el ingreso, **Then** el resumen indica las unidades que efectivamente ingresarían al stock y requiere confirmación explícita.
3. **Given** un ingreso confirmado, **When** se consulta el resultado, **Then** el stock refleja únicamente las unidades recibidas y las cantidades esperadas y las diferencias permanecen consultables.
4. **Given** un ingreso que aún no fue confirmado, **When** el administrador modifica cantidades, **Then** el resumen anterior deja de ser confirmable hasta revisar los valores vigentes.
5. **Given** un reintento de confirmación, **When** la operación ya se completó, **Then** no se duplican las unidades ni los movimientos.

---

### User Story 4 - Consultar Compras e informes con claridad (Priority: P2)

Como administrador, quiero distinguir rápidamente Ingresos, Historial e Informes, y comprender los hechos consultados sin descifrar una línea densa de códigos, fechas e importes.

**Why this priority**: La información existente pierde utilidad si el recorrido y el detalle son difíciles de interpretar.

**Independent Test**: Recorrer listado, ingreso, historial, filtros, resultados y detalle de hechos en móvil y escritorio, con registros de distintos tipos.

**Acceptance Scenarios**:

1. **Given** la sección Compras, **When** el administrador entra, **Then** distingue dónde registrar un ingreso, dónde revisar ingresos anteriores y dónde consultar informes.
2. **Given** un ingreso en edición o confirmado, **When** se abre su detalle, **Then** proveedor, fechas, variantes, cantidades, importes, estado y acciones se presentan en grupos con jerarquía legible.
3. **Given** una consulta con resultados, **When** se muestra el Detalle de hechos, **Then** cada hecho distingue tipo, fecha, cantidad e importes aplicables con etiquetas comprensibles, sin mezclar conceptos en una sola línea.
4. **Given** filtros sin resultados, error o carga en curso, **When** se consulta un informe, **Then** el estado y la acción siguiente son comprensibles.
5. **Given** las mismas consultas antes y después del rediseño, **When** se comparan resultados y operaciones, **Then** se conservan filtros, paginación, cálculos y acciones existentes.

### Edge Cases

- La finalización de un drop y su retiro administrativo son estados distintos; ambos dejan de promocionarse, pero la prohibición de nueva asignación solicitada se aplica al retirado.
- Un drop puede finalizar con stock remanente; ese stock no se elimina ni se oculta de categorías por el solo cierre.
- Un producto ya asociado a un drop retirado debe poder editar otros datos sin exigir reasignación.
- Una cantidad recibida inferior o superior a la esperada debe quedar claramente señalada antes de confirmar.
- Si llegan más unidades que las encargadas, el excedente físico debe quedar visible en la revisión y en el detalle confirmado, sin incorporarse al stock ni al costo; su resolución con el proveedor sucede fuera de la aplicación.
- Una línea puede registrar cero unidades recibidas para dejar constancia de un faltante completo; no se confirma un ingreso si todas sus líneas tienen cero unidades recibidas. El sistema explica qué debe corregirse.
- El newsletter conserva su función y su comportamiento de error y éxito al cambiar su ubicación.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST dejar de promocionar como vigente o destacado un drop finalizado por fecha, finalizado manualmente o retirado.
- **FR-002**: El sistema MUST mantener visibles en sus categorías habituales los productos de drops finalizados o retirados que cumplan las reglas existentes de publicación y disponibilidad.
- **FR-003**: La administración MUST excluir drops retirados del selector de colección para nuevas asignaciones y MUST rechazar la asignación aunque se intente fuera del selector.
- **FR-004**: La administración MUST preservar asociaciones históricas al editar un producto sin cambiar su colección.
- **FR-005**: Categorías MUST omitir el listado de colecciones antiguas y MUST destacar únicamente un drop vigente, si existe.
- **FR-006**: Categorías MUST usar el espacio liberado para una presentación clara del newsletter en móvil y escritorio.
- **FR-007**: Compras MUST mostrar una navegación y jerarquía visual que distingan registro de ingresos, ingresos anteriores, historial e informes.
- **FR-008**: Antes de confirmar un ingreso, la administración MUST poder registrar cantidad esperada y cantidad efectivamente recibida por variante, ver las diferencias y revisar el total que ingresará al stock.
- **FR-009**: La confirmación MUST aumentar el stock solo por las cantidades recibidas válidas, conservar la comparación esperada/recibida y mantener la protección contra confirmaciones duplicadas.
- **FR-010**: Cualquier cambio al borrador MUST invalidar un resumen previamente revisado hasta que el administrador vea los valores actuales.
- **FR-011**: El Detalle de hechos MUST presentar los datos aplicables de cada hecho en unidades visuales legibles con etiquetas comprensibles, sin alterar el significado ni los resultados de las consultas.
- **FR-012**: El rediseño MUST conservar las acciones, filtros, cálculos, paginación y estados de error existentes, salvo cambios explícitos de esta spec.
- **FR-013**: El pedido al proveedor MUST registrar fecha del pedido, fecha esperada de llegada, variantes, cantidades encargadas y costo unitario conocido sin exigir fecha real ni cantidades recibidas. La fecha de recepción y las cantidades recibidas se registran al llegar la mercadería, antes de confirmar el stock.
- **FR-014**: Nuevo ingreso MUST separar visualmente pedido, recepción y gestiones posteriores. Las referencias de cantidades y costo se muestran como placeholders, no como valores precargados que haya que borrar.
- **FR-015**: Los faltantes se corrigen durante la revisión previa a confirmar; las gestiones posteriores sobre partidas ya confirmadas MUST quedar visualmente separadas y conservar sus límites actuales. Las unidades falladas detectadas al recibir se registran para devolver sin entrar al stock.
- **FR-016**: Durante la revisión de llegada, la administración MUST registrar por variante unidades llegadas y unidades falladas para devolver, mostrar el faltante respecto del pedido y calcular unidades aptas como llegadas menos falladas. Las falladas no ingresan al stock.
- **FR-017**: El importe de mercadería MUST calcularse solo con las unidades aptas. La confirmación MUST conservar encargadas, llegadas, falladas y aptas en el detalle sin crear movimientos de inventario para las falladas.
- **FR-018 (aprobada el 2026-12-11)**: La administración MUST conservar la cantidad total llegada y mostrar explícitamente el excedente sobre la cantidad encargada antes y después de confirmar. Solo las unidades aptas hasta el límite encargado MUST ingresar al stock y al importe de mercadería; las unidades aptas que superen ese límite no generan partida ni movimiento. No se implementa una decisión posterior con el proveedor dentro de la aplicación.

### Key Entities

- **Drop**: campaña temporal con estado vigente, finalizado o retirado y productos históricamente asociados.
- **Producto**: artículo vendible que pertenece a una categoría y puede conservar una asociación histórica con un drop.
- **Ingreso**: registro administrativo de recepción, inicialmente borrador y luego confirmado.
- **Línea de ingreso**: variante con cantidad esperada, cantidad efectivamente recibida y diferencia visible.
- **Hecho de informe**: suceso consultable con tipo, fecha y datos aplicables de cantidad o importe.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En todos los escenarios de cierre probados, ningún drop finalizado o retirado aparece promocionado como vigente; sus productos elegibles siguen accesibles por categoría.
- **SC-002**: En móvil y escritorio, la página Categorías presenta cero entradas de colecciones antiguas y mantiene accesibles las categorías y el formulario de newsletter.
- **SC-003**: En todas las pruebas de asignación, un drop retirado no puede asignarse a un producto nuevo ni sustituir la colección de uno existente; editar otros datos de un producto ya asociado sigue siendo posible.
- **SC-004**: En las pruebas de recepción con diferencias, el administrador puede identificar antes de confirmar las cantidades esperada, recibida y a ingresar al stock para cada variante, sin consultar otra pantalla.
- **SC-005**: En las pruebas de confirmación y reintento, el stock aumenta exactamente una vez por las unidades recibidas y la diferencia queda disponible para consulta posterior.
- **SC-006**: En una revisión guiada de los recorridos de Compras en móvil y escritorio, el administrador puede localizar Ingresos, Historial e Informes y explicar cada dato mostrado en el Detalle de hechos sin depender de códigos internos.

## Assumptions

- La nueva comparación esperada/recibida no crea por sí sola órdenes de compra ni seguimiento de cantidades pendientes; registra la diferencia en el ingreso. Confirmado por el usuario el 2026-12-08. La aclaración del 2026-12-11 exige conservar y mostrar el excedente físico, pero mantiene fuera de la aplicación su resolución con el proveedor.
- La edición visual de Compras no cambia fórmulas de costos, precios, márgenes ni reglas de movimientos existentes.
- Los productos siguen sujetos a las reglas actuales de publicación, visibilidad y stock; el cierre del drop no las sustituye.
- La spec requiere cambios coordinados en `backend/`, `frontend/` y `docs/estado-actual/`; el plan identificará las rutas y archivos exactos. No se modifica el esquema ni se ejecutan migraciones hasta revisar expresamente la spec y el plan.
