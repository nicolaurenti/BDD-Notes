
Una lista de tareas tiene un botón **Cargar**. Al tocarlo, la pantalla debe mostrar progreso. Si el repositorio devuelve las tareas, muestra la lista. Si falla la conexión, aparece **Reintentar**. Además, la persona puede elegir si quiere ver las tareas ya completadas. Los cambios vienen de dos lugares: del repositorio cuando termina una carga, y de la propia UI cuando alguien cambia el filtro.

El objetivo de esta nota es seguir ambos cambios hasta Compose. Al final se puede identificar **quién escribe el valor, cómo llega a la UI y qué hace que Compose vuelva a ejecutar el código que lo leyó**.

## 1. Separar lo que la pantalla muestra de lo que la persona hace

El **estado** es la descripción actual de la pantalla. Después de una solicitud puede contener doce tareas, un error de conexión o la indicación de que la solicitud sigue en curso. Una **acción** es algo que ocurrió y puede cambiar ese estado. Tocar **Cargar** o **Reintentar** pide iniciar una solicitud. `Loading` es el estado que el `ViewModel` publica después de aceptar ese pedido.

Esta distinción ordena el flujo. La pantalla llama a `onLoad()`. El `ViewModel` decide si corresponde iniciar una carga y publica el nuevo valor. La pantalla vuelve a leer el estado y lo representa. A eso se le llama **flujo unidireccional** o **UDF**. Los valores fluyen del propietario a la UI y las acciones vuelven al propietario como callbacks. Si la pantalla se recompone durante la carga, vuelve a leer `Loading` sin repetir el toque ni lanzar otra solicitud. [Producción de estado de UI](https://developer.android.com/topic/architecture/ui-layer/state-production)

## 2. Modelar carga, resultados y errores

En este ejemplo hay una carga de página completa y cuatro situaciones mutuamente excluyentes. `Idle` es el estado antes del primer intento. `Loading` representa una solicitud en curso. `Content` significa que hubo una respuesta válida, incluso si la lista está vacía. `Error` representa un fallo del que podemos recuperarnos. Un tipo sellado permite representar esas variantes y hace que Kotlin compruebe que el `when` de la UI cubre todas.

```kotlin
data class Task(val id: Long, val title: String, val done: Boolean)

sealed interface TasksUiState {
    data object Idle : TasksUiState
    data object Loading : TasksUiState
    data class Content(val tasks: List<Task>) : TasksUiState
    data object Error : TasksUiState
}

interface TasksRepository {
    suspend fun fetchTasks(): List<Task>
}
```

Distinguí dos casos que pueden parecer iguales en pantalla. `Content(emptyList())` significa que la consulta terminó con éxito y no hay tareas. `Error` significa que la consulta no pudo completarse, así que todavía no sabés si hay tareas. Cada uno habilita una acción distinta y tiene un mensaje distinto. Este modelo aplica a la carga inicial. Si incorporás actualización con contenido visible, el estado con contenido debe poder incluir una actualización en curso o un error de actualización.

El ejemplo supone que `fetchTasks()` puede llamarse desde Main sin bloquear el hilo y reporta un fallo de conexión con `IOException`. El repositorio real implementaría ese contrato con el cliente HTTP o la fuente de datos del proyecto.

## 3. Publicar cambios con StateFlow

`StateFlow<T>` conserva un valor actual de tipo `T` y lo entrega a quien empieza a recolectarlo. Sirve para representar el estado de pantalla porque quien llega tarde puede obtener qué está pasando ahora. La forma mutable, `MutableStateFlow<T>`, permite reemplazar su `value`. El patrón consiste en mantener esa forma privada y exponer `asStateFlow()` para que la UI observe sin poder escribir directamente. [Contrato de StateFlow en Kotlin](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/) · [State holders de Android](https://developer.android.com/topic/architecture/ui-layer/stateholders)

```kotlin
import androidx.annotation.MainThread
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import java.io.IOException
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

class TasksViewModel(
    private val repository: TasksRepository,
) : ViewModel() {
    private val _uiState = MutableStateFlow<TasksUiState>(TasksUiState.Idle)
    val uiState: StateFlow<TasksUiState> = _uiState.asStateFlow()

    @MainThread
    fun load() {
        if (_uiState.value == TasksUiState.Loading) return
        _uiState.value = TasksUiState.Loading

        viewModelScope.launch {
            val result = try {
                TasksUiState.Content(repository.fetchTasks().toList())
            } catch (_: IOException) {
                TasksUiState.Error
            }
            ensureActive()
            _uiState.value = result
        }
    }
}
```

Cuando llega `load()`, el `ViewModel` publica `Loading` antes de lanzar la corrutina. Así, si llegan dos acciones seguidas desde Main, la segunda ya encuentra una carga en curso y sale. Cuando el repositorio termina, la corrutina publica `Content` o `Error`. Se captura el fallo esperado de conexión. Una cancelación se propaga y `ensureActive()` impide publicar un resultado si la corrutina ya fue cancelada. `toList()` toma una copia de los elementos recibidos. En este ejemplo cada `Task` tiene campos de solo lectura, por lo que los cambios futuros se deben publicar con nuevas versiones.

### Qué cuenta como un cambio

`StateFlow` usa `equals` para decidir si un valor nuevo es distinto del actual. Si volvés a publicar un `Content` cuyas tareas son iguales a las anteriores, el flujo puede conservar el valor sin emitir otro. Si mutás una lista común que ya estaba dentro de `Content`, ya cambiaste por referencia un objeto publicado, y asignar otra vez ese mismo estado no produce una señal fiable. Para cambiar una tarea, construí una nueva versión con `task.copy(done = true)` dentro de una lista nueva y publicá un `Content` con esa lista. Esa actualización conserva los datos previos para las comparaciones y produce un valor nuevo cuando el contenido efectivamente cambió.

La recolección de `StateFlow` entrega el valor disponible más reciente. Si cambia muy rápido de `Loading` a `Content`, un recolector puede pasar directamente al contenido. Eso es adecuado para estado de pantalla: los valores describen qué dibujar ahora. Para verificar visualmente `Loading`, mantené la solicitud pendiente de manera controlada. [Igualdad y conflación en StateFlow](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/-state-flow/)

## 4. Cómo Compose observa el StateFlow

`State<T>` es la interfaz de lectura de un valor observable por Compose. `MutableState<T>` extiende ese contrato con escritura. Cuando un composable lee `value` durante composición, Compose registra la lectura en el ámbito correspondiente. Si un cambio se considera distinto según la política de mutación de ese estado, Compose puede invalidar los ámbitos que lo leyeron y volver a ejecutar el código necesario. Crear un `State<T>` o pasarlo como parámetro no basta para registrar esa dependencia. La lectura es lo que la establece. [Estado en Compose](https://developer.android.com/develop/ui/compose/state) · [Lecturas de estado por fase](https://developer.android.com/develop/ui/compose/phases#phase-state-reads)

Leer `viewModel.uiState.value` directamente en el cuerpo de un composable obtiene el valor actual de un `StateFlow`, pero esa lectura por sí sola no registra una dependencia observable para Compose. El puente es `collectAsStateWithLifecycle()`. Usa el valor actual del `StateFlow` como valor inicial y recolecta emisiones cuando el ciclo de vida alcanza al menos `STARTED` por defecto. Cada valor recolectado actualiza el `State<T>` que lee el composable. Cuando el ciclo baja de ese umbral se detiene la recolección, y al volver a iniciarla se obtiene el estado más reciente. La carga del ejemplo vive en `viewModelScope` y tiene su propio alcance. Detener la recolección no cancela por sí solo esa solicitud. [API de collectAsStateWithLifecycle](https://developer.android.com/reference/kotlin/androidx/lifecycle/compose/package-summary)

El filtro de completadas se puede mantener en un `MutableState<Boolean>` local porque solo decide cómo mostrar tareas ya cargadas. El siguiente código lo crea con `mutableStateOf` y lo conserva con `rememberSaveable`. En el destino, `TasksRoute` recolecta el estado del `ViewModel`. `TasksScreen` recibe ese valor y el callback de carga, lo que permite renderizar cualquiera de las variantes del estado en una prueba o una vista previa.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.Switch
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.State
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun TasksRoute(viewModel: TasksViewModel) {
    val state: State<TasksUiState> = viewModel.uiState.collectAsStateWithLifecycle()
    TasksScreen(state = state.value, onLoad = viewModel::load)
}

@Composable
fun TasksScreen(state: TasksUiState, onLoad: () -> Unit) {
    var showCompleted by rememberSaveable { mutableStateOf(true) }

    Column {
        when (state) {
            TasksUiState.Idle -> Button(onClick = onLoad) { Text("Cargar") }
            TasksUiState.Loading -> CircularProgressIndicator()
            TasksUiState.Error -> {
                Text("No pudimos cargar las tareas")
                Button(onClick = onLoad) { Text("Reintentar") }
            }
            is TasksUiState.Content -> {
                Text("Mostrar completadas")
                Switch(
                    checked = showCompleted,
                    onCheckedChange = { showCompleted = it },
                )
                val visibleTasks = if (showCompleted) {
                    state.tasks
                } else {
                    state.tasks.filter { !it.done }
                }
                when {
                    state.tasks.isEmpty() -> Text("Todavía no hay tareas")
                    visibleTasks.isEmpty() -> Text("No hay tareas pendientes")
                    else -> LazyColumn {
                        items(visibleTasks, key = { it.id }) { task ->
                            Text(task.title)
                        }
                    }
                }
            }
        }
    }
}
```

Cuando cambia `showCompleted`, se escribe el `MutableState` local. El ámbito que lo lee puede recomponerse, calcular las tareas visibles y actualizar la lista. El repositorio y el `StateFlow` quedan fuera de esa operación. Si más adelante el filtro determina qué datos pedir al servidor, el `ViewModel` pasa a necesitar ese valor y puede recibirlo mediante otro callback. Para una lista pequeña, el filtrado directo del ejemplo es sencillo. Con datos grandes o paginados conviene definir cómo se aplica el criterio en la fuente de datos o en el propietario que prepara el estado. [Propiedad del estado en Compose](https://developer.android.com/develop/ui/compose/state-hoisting)

## 5. Comprobar el recorrido completo

Mantené la primera respuesta pendiente con un repositorio simulado. Después de tocar **Cargar**, el `ViewModel` debe tener `Loading`. Si tocás de nuevo antes de completar la respuesta, el repositorio debe haber recibido una sola llamada. Hacé fallar esa respuesta para comprobar `Error` y luego devolvé dos tareas, una pendiente y otra completada, al llamar a **Reintentar**. La pantalla puede mostrar ambas. Al apagar **Mostrar completadas** debe quedar solo la pendiente y el repositorio debe seguir registrando dos llamadas. Para verificar el filtro y la visibilidad de los controles, montá `TasksScreen` en un test de Compose. Para verificar las transiciones y las solicitudes, alcanza con un test del `ViewModel` y el repositorio simulado.

## Síntesis

`StateFlow` publica el estado de la pantalla. `collectAsStateWithLifecycle()` lo adapta a un `State` que Compose puede observar. `MutableState` permite escribir valores observables que posee un componente, como el filtro local. El flujo unidireccional une esas piezas: la UI comunica la acción, el propietario aplica la transición y Compose vuelve a representar los valores que cambiaron. En este ejemplo, la carga se puede verificar siguiendo `Idle → Loading → Error → Loading → Content`, y el filtro puede actualizar la lista sin iniciar otra solicitud.

Fuentes oficiales de Android y Kotlin consultadas el 8 de diciembre de 2026. Se compilaron los tres fragmentos y se comprobó en JVM la secuencia de carga, fallo y reintento, además de la respuesta vacía y el bloqueo de solicitudes duplicadas. La interacción con el filtro queda descrita para una prueba instrumentada de Compose.
