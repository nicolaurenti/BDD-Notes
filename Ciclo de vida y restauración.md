# Ciclo de vida y restauración

Buscás «facturas», aplicás un filtro y abrís un resultado. Al volver, esperás reencontrar la lista. Si rotás el dispositivo o Android recupera la tarea después de matar el proceso en segundo plano, la misma pantalla puede reconstruirse en condiciones distintas. Para elegir dónde guardar un valor, definí cuánto tiempo debe vivir y cómo puede reconstruirse.

## Eventos que cambian el alcance del estado

| Evento | Qué puede ocurrir | Consecuencia |
| --- | --- | --- |
| Recomposición | Se vuelve a ejecutar código dentro de la misma composición | `remember` recupera el valor de esa instancia si su identidad y sus claves se mantienen |
| Salida de composición | Una rama desaparece o un destino deja de estar compuesto | El `remember` local se pierde. Un destino puede restaurar estado guardable si el host preserva el propietario correspondiente |
| Cambio de configuración | La `Activity` y su composición pueden recrearse | El `ViewModel` del mismo propietario se conserva y los valores guardables pueden restaurarse |
| Muerte del proceso iniciada por el sistema | Se pierde el estado en memoria, incluido el `ViewModel` | Al recrear una tarea cuyo estado fue guardado, Android puede entregar el estado guardado y se reconstruye el resto |
| El destino se retira definitivamente de la pila | Termina el alcance del `ViewModel` de ese destino | Sus corrutinas de `viewModelScope` se cancelan al limpiarlo. Un borrador que deba sobrevivir necesita otra política |

El ciclo de vida de la composición, el de la pantalla y el del proceso pueden avanzar por separado. Por ejemplo, un destino que sigue en el *back stack* puede mantener su `ViewModel` aunque su UI ya no esté compuesta. El alcance depende del `ViewModelStoreOwner` que lo creó. La recuperación de estado de una tarea también depende de cómo terminó esa tarea. Casos como un cierre forzado o retirar la tarea de recientes no sirven para asumir que habrá restauración. [Ciclo de vida de composables](https://developer.android.com/develop/ui/compose/lifecycle) · [Estado de UI guardado](https://developer.android.com/develop/ui/compose/state-saving) · [SavedStateHandle](https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate)

## Elegir qué guarda cada mecanismo

`remember` sirve para valores de una instancia que solo necesitan sobrevivir a recomposiciones. `rememberSaveable` sirve para estado transitorio y pequeño que pertenece a la UI, como el texto de un formulario local. Para tipos admitidos utiliza el mecanismo de estado guardado. Un `Saver` puede representar un objeto como pocos valores simples y reconstruirlo después. `rememberLazyListState()` ya incluye un mecanismo de restauración para el índice y el desplazamiento del primer elemento visible.

`ViewModel` mantiene el estado y la lógica de pantalla mientras viva su propietario. `SavedStateHandle` permite restaurar los pequeños valores que necesita ese `ViewModel` para reconstruir el estado. En la búsqueda, son buenos candidatos el texto, el filtro activo y, si corresponde al flujo, el ID seleccionado. El contrato debe tolerar datos cambiados, como un filtro eliminado del catálogo. El resultado paginado se reconstruye desde esas entradas y la capa de datos.

El estado guardado comparte un presupuesto de tamaño limitado. Guardar una lista completa de resultados aumenta el costo de restauración y puede exceder ese presupuesto. Si el requisito es guardar un borrador incluso después de cerrar la tarea, usá almacenamiento persistente con una política de eliminación deliberada. [Guardar estado en Compose](https://developer.android.com/develop/ui/compose/state-saving)

## Aplicarlo a búsqueda y detalle

1. Guardá la consulta y el filtro activo en el propietario de pantalla si ambos disparan la búsqueda. Al recrear el proceso, leé esas entradas y reiniciá el flujo de resultados.
2. Conservá el estado de scroll para el mismo conjunto de resultados. Para una consulta nueva, definí si corresponde volver al inicio. Restaurar por índice es suficiente si el orden sigue siendo compatible. Si el producto exige volver a un elemento concreto aunque el conjunto cambie, necesitás su ID y una estrategia para encontrarlo cuando lleguen los datos.
3. Probá por separado volver desde detalle, recrear la `Activity` y volver tras muerte de proceso en segundo plano. Para `rememberSaveable`, `StateRestorationTester` ayuda a verificar la recreación del estado de Compose en una prueba. Para el recorrido completo, verificá también que se reinicie la carga desde los parámetros restaurados. [Verificar restauración](https://developer.android.com/develop/ui/compose/state-saving#verify-state-restoration)

## Síntesis

En una entrevista, separá qué **se mantiene en memoria**, qué **se rehidrata desde un estado guardado** y qué **se vuelve a cargar**. Para esta pantalla, consulta y filtros sirven para reconstruir resultados. El estado de scroll solo tiene sentido en relación con la lista a la que pertenece.

Fuentes oficiales de Android consultadas el 8 de diciembre de 2026.
