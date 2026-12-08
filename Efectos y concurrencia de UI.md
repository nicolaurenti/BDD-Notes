# Efectos y concurrencia de UI

La persona escribe «fac» y enseguida «facturas». La primera solicitud tarda más, termina última y reemplaza resultados que ya eran correctos. En la misma pantalla, una suscripción sigue activa después de salir. Los dos fallos tienen una raíz común: el trabajo está asociado a un alcance o a una identidad que no representa cuándo su resultado sigue siendo válido.

## Usar el efecto según su ciclo de vida

El cuerpo de un composable puede ejecutarse varias veces y su ejecución puede descartarse antes de aplicar una actualización. Usá ese cuerpo para describir la UI. Elegí un efecto o un callback para el trabajo externo según quién lo inicia y cuánto debe durar. [Efectos en Compose](https://developer.android.com/develop/ui/compose/side-effects)

| Mecanismo | Momento y alcance | Ejemplo |
| --- | --- | --- |
| `LaunchedEffect(key)` | Lanza una corrutina al entrar en composición. Cambiar la clave cancela el trabajo anterior y lanza otro. Salir de composición lo cancela | Observar un `LazyListState` con `snapshotFlow` mientras exista el componente |
| `DisposableEffect(key)` | Registra un recurso y ejecuta `onDispose` al cambiar una clave o al salir | Quitar un observador del `LifecycleOwner` anterior |
| `rememberUpdatedState(value)` | Permite leer el valor más reciente desde un efecto que mantiene su identidad | Invocar la última versión de un callback cuando termina una espera |
| `rememberCoroutineScope()` | Da un alcance ligado a la ubicación en composición para lanzar trabajo desde un callback | Desplazar la lista al principio como respuesta a un toque |
| `viewModelScope` | Mantiene trabajo de pantalla mientras viva el `ViewModel` | Procesar los parámetros de una búsqueda cuyo destino se conserva |

La clave debe representar el recurso o la operación activa. Si un efecto se suscribe a cambios de un ID, el ID debe participar de la clave. Si el callback cambia y el recurso sigue siendo el mismo, `rememberUpdatedState` permite invocar el callback actualizado sin desarmar la suscripción. Un `LaunchedEffect(Unit)` se ejecuta por cada entrada de esa instancia a la composición, por lo que volver a entrar puede iniciar el efecto de nuevo.

## Cancelar una búsqueda que quedó obsoleta

La búsqueda pertenece a la pantalla. Una forma de modelarla es observar un flujo de parámetros completos, como consulta normalizada y filtros, y usar `flatMapLatest` para que cada cambio sustituya el flujo anterior. Una pausa dentro de la rama permite cancelar la búsqueda anterior tan pronto como llega una nueva entrada. Si colocás `debounce` antes de `flatMapLatest`, la búsqueda anterior puede seguir activa hasta que se emita la nueva entrada después de la pausa. Elegí según si querés seguir mostrando actualizaciones durante ese intervalo.

```kotlin
val results = searchInputs.flatMapLatest { input ->
    flow {
        delay(300)
        emitAll(repository.search(input))
    }
}
```

El fragmento supone que `searchInputs` emite cambios efectivos y que el repositorio devuelve un `Flow` asociado a la consulta. Cada rama procesa sus propios datos y la pantalla consume el flujo resultante. Si el repositorio usa una API de callbacks o envía resultados a un estado compartido, verificá que propague la cancelación y que cada resultado siga asociado a la solicitud activa. Cancelar una corrutina es cooperativo. Un callback tardío de una operación externa exige invalidar su resultado si ya no corresponde. Mantené la captura de fallos dentro de la rama de cada búsqueda si una consulta fallida debe permitir que lleguen otras, y dejá que `CancellationException` se propague. [Flujos en Android](https://developer.android.com/kotlin/flow) · [Buenas prácticas de corrutinas](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)

## Duplicados y trabajo que sobrevive

Si dos toques de reintento pueden iniciar la misma solicitud, controlá que ya haya una operación activa en el propietario del estado. Deshabilitar el botón comunica el estado de carga, y el propietario puede impedir solicitudes duplicadas incluso si recibe otro evento. Si la operación debe continuar después de salir del destino, elegí un alcance más largo de manera deliberada. Para trabajo persistente y diferible que deba seguir aunque termine el proceso, evaluá WorkManager según el requisito. [Trabajo persistente en Android](https://developer.android.com/develop/background-work/background-tasks/persistent)

## Comprobación y síntesis

Con un repositorio controlado, forzá que «fac» responda después de «facturas» y verificá que la pantalla conserve resultados de la consulta activa. Para una suscripción, registrá altas y bajas cuando cambia la clave y al salir. Para un reintento, simulá dos toques y contá cuántas solicitudes llegan al repositorio. En una entrevista Senior, justificá por separado quién inicia el trabajo, qué lo cancela y quién puede aceptar su resultado.

Fuentes oficiales de Android consultadas el 8 de diciembre de 2026. Código ilustrativo.
