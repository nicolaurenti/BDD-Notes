# UI mobile para entrevistas Senior y de arquitectura

Temario ordenado por problemas técnicos. Android y Jetpack Compose sirven para implementar y demostrar las decisiones. Para desarrollar cada punto, partí de un fallo o requisito concreto, seguí el recorrido del código y cerrá con una comprobación observable.

## Senior Android

1. **Diagnóstico de una UI lenta.** Un feed se traba durante el scroll. Tomá una traza y distinguí trabajo en el hilo principal, composición, layout, dibujo y carga de imágenes. Usá Perfetto y Macrobenchmark para localizar el costo y comparar tiempos de frame antes y después en el mismo dispositivo. [[Composición, identidad y recomposición|Mecanismos de Compose]]
2. **Estado y concurrencia de una pantalla.** Al cambiar de cuenta llega una respuesta de la cuenta anterior. Diseñá el contrato entre UI, `ViewModel` y repositorio. Mostrá cómo se publica un estado consistente, se cancela o invalida la respuesta vieja y se evita enviar dos veces una acción. [[Modelado y propiedad del estado|Modelo de estado]] · [[Efectos y concurrencia de UI|Efectos y cancelación]]
3. **Navegación y recuperación de una tarea.** Un enlace abre el detalle de un pedido en arranque en frío. Diseñá el back stack, pasá el ID del pedido, resolvé la carga del destino y definí qué se restaura al recrear el proceso. Comprobá apertura en frío, volver atrás y recuperación de estado. [[Ciclo de vida y restauración|Restauración y ciclo de vida]]
4. **Feeds, paginación e imágenes.** Un catálogo debe mantener el scroll fluido con red lenta. Explicá el flujo desde caché y red hasta Paging, la identidad de los ítems y el tamaño al que se decodifican las imágenes. Un fallo al pedir otra página debe permitir reintentar y conservar las filas visibles.
5. **Componentes con interacciones complejas.** Implementá un formulario en un *bottom sheet* sobre una lista. Definí quién controla el borrador y el cierre, cómo se coordinan teclado, foco, scroll y Atrás, y cómo se expone la interacción por semántica para TalkBack. Probalo con texto ampliado y teclado abierto.
6. **Pruebas de flujos críticos de UI.** Elegí qué verificar en el modelo de estado, qué necesita una prueba de integración con navegación y qué merece un recorrido instrumentado. Usá un formulario que falla al guardar, conserva el borrador y permite reintentar. Hacé reproducible el fallo con un repositorio controlado.

## Arquitectura mobile

7. **Diseño de pantallas que operan offline.** Diseñá el cliente de una app que permite cambiar el estado de un pedido sin conexión. Definí la fuente de verdad local, qué muestra la UI durante la sincronización y qué ocurre ante un rechazo remoto. Compará aplicar el cambio de inmediato con esperar confirmación, y demostrá qué ve la persona si se cierra y reabre la app.
8. **Límites de módulos y navegación entre equipos.** Diseñá cómo carrito, pago y cuenta se abren entre sí sin depender de los detalles internos de cada módulo. Definí quién posee las rutas, qué exponen las *features* y dónde vive el estado compartido del flujo. Mostrá cómo se puede cambiar una pantalla o probar una *feature* de forma aislada.
9. **Componentes compartidos y evolución del design system.** Diseñá el contrato de un campo de formulario usado por varios equipos. Elegí qué permite personalizar, qué comportamiento y semántica garantiza y cómo se distribuye y versiona un cambio. Mostrá cómo migrar consumidores sin generar variantes incompatibles.
10. **Migración de UI y decisiones multiplataforma.** Planificá una migración gradual de Views a Compose en una app que sigue entregando funcionalidades. Compará compartir el estado y la lógica entre plataformas con compartir también la UI. Definí el primer módulo a migrar, el límite de interoperabilidad, el criterio de éxito y cómo revertir el despliegue.
11. **Calidad y observabilidad de UI en producción.** Diseñá cómo detectar si una nueva pantalla empeora el arranque, el scroll o la tasa de fallos. Elegí métricas, recorridos para comparar, dispositivos representativos y señales de producción disponibles. Justificá con qué evidencia ampliarías, frenarías o revertirías un despliegue.

## Orden de preparación

- **Senior:** empezá por **1, 2 y 3**. Prepará una traza de rendimiento, un ejemplo de estado con fallos controlados y un flujo de navegación que se pueda restaurar.
- **Arquitectura:** empezá por **7, 8 y 10**. Prepará un diagrama del cliente, dos alternativas de diseño y una estrategia incremental. Usá **11** para explicar cómo comprobarías sus resultados en producción.

Fuentes consultadas el 8 de diciembre de 2026. [Arquitectura Android](https://developer.android.com/topic/architecture/recommendations) · [Rendimiento de renderizado](https://developer.android.com/topic/performance/issues/render) · [Arquitectura offline-first](https://developer.android.com/topic/architecture/data-layer/offline-first) · [Modularización](https://developer.android.com/topic/modularization/patterns) · [Migración a Compose](https://developer.android.com/develop/ui/compose/migrate/strategy) · [Ejemplo público de proceso de entrevista Senior](https://www.foreachtech.com/en/careers/android-developer-senior)
