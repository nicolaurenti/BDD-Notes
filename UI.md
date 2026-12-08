# Jetpack Compose para Senior Android y arquitectura mobile

## Estado y actualización de la UI

1. **Estado observable y flujo unidireccional (UDF).** `State`, `MutableState`, `StateFlow` y `collectAsStateWithLifecycle`. Cómo se publica un cambio, cómo lo observa Compose y cómo se separan los valores que muestra la pantalla de las acciones que recibe. Modelado de carga, resultados y errores. [[Modelado y propiedad del estado]]
2. **Propiedad, ciclo de vida y restauración del estado.** Estado de componente y de pantalla, *state hoisting*, `ViewModel`, `remember`, `rememberSaveable` y `SavedStateHandle`. Qué se conserva al recomponer, navegar, rotar o recrear el proceso. [[Ciclo de vida y restauración]]
3. **Recomposición e identidad.** Composición, layout y dibujo, ámbitos de recomposición, sistema de *snapshots*, `key` y estabilidad. Qué trabajo invalida una lectura, cuándo se puede omitir la ejecución de un composable y cuándo usar `derivedStateOf` para observar un valor que cambia con menor frecuencia que sus entradas. [[Composición, identidad y recomposición]]
4. **Efectos y concurrencia en Compose.** `LaunchedEffect`, `DisposableEffect`, `rememberUpdatedState`, `rememberCoroutineScope` y `snapshotFlow`. Qué inicia, reinicia o cancela el trabajo y cómo conectar un estado observable con lógica externa. [[Efectos y concurrencia de UI]]

## Construcción de componentes complejos

5. **APIs de componentes reutilizables.** Parámetros de estado, callbacks, `Modifier`, *slots* de contenido y objetos como `SheetState`. Cómo decidir qué controla el componente, qué configura el llamador y qué contrato se puede compartir entre pantallas o equipos.
6. **Medición, colocación y layouts propios.** Restricciones, tamaños, alineación y orden de los modificadores. Diferencias entre `Layout`, `Modifier.layout` y dibujo personalizado con `Canvas`. Adaptación del layout al espacio disponible.
7. **Listas lazy y paginación.** `LazyColumn`, grids, `LazyListState`, claves de ítem y `contentType`. Identidad y restauración de filas, posición de scroll y estados de carga `refresh` y `append` de Paging.
8. **Gestos, scroll anidado y overlays.** Arrastre, consumo de eventos y coordinación del scroll entre padre e hijo. Estado e interacciones de componentes como `ModalBottomSheet`, un encabezado colapsable y un formulario con foco, teclado y semántica.

## Animaciones

9. **Animar valores y transiciones de estado.** `animate*AsState` para un valor objetivo, `updateTransition` para coordinar varias propiedades y especificaciones como `tween`, `spring` y `keyframes`. Qué pasa cuando cambia el objetivo durante la animación.
10. **Animar contenido, visibilidad y tamaño.** `AnimatedVisibility`, `AnimatedContent`, `animateContentSize` y animaciones de ítems lazy. Diferencia entre animar la aparición de contenido, reemplazarlo y modificar el espacio que ocupa.
11. **Animaciones controladas por gestos o corrutinas.** `Animatable`, `animateTo`, `snapTo` y `animateDecay`. Cómo vincular una posición al arrastre, continuar con la velocidad de salida e interrumpir una animación cuando comienza otra interacción.

## Conceptos complementarios

12. **Navegación y alcance del estado.** Destinos, *back stack*, argumentos tipados, *deep links*, alcance de `ViewModel` y restauración por destino. Cómo mantener independiente la navegación de un componente reutilizable.
13. **Rendimiento y pruebas de Compose.** Lecturas por fase, tiempos de frame y costo de listas o animaciones. Árbol de semántica, pruebas de estado o de interacción y control del reloj de pruebas para animaciones.

**Orden sugerido:** estado observable → recomposición y fases → APIs de componentes y layouts → animaciones de estado → gestos y animaciones interrumpibles.

Fuentes consultadas el 8 de diciembre de 2026. [Estado](https://developer.android.com/develop/ui/compose/state) · [Fases de Compose](https://developer.android.com/develop/ui/compose/phases) · [Layouts propios](https://developer.android.com/develop/ui/compose/layouts/custom) · [Bottom sheets](https://developer.android.com/develop/ui/compose/components/bottom-sheets) · [Animaciones](https://developer.android.com/develop/ui/compose/animation/quick-guide)
