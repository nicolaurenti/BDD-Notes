Una persona busca «facturas» y obtiene veinte resultados. Toca **Cargar más**, la red falla y la pantalla reemplaza la lista por un mensaje de error. El fallo de red era esperable. El defecto de diseño fue perder veinte resultados válidos cuando falló únicamente la carga de la página siguiente.

Vamos a implementar la pantalla para que **conserve esos resultados, muestre el error al pie y reintente la misma página**. Al terminar se podrá seguir el dato desde la respuesta del repositorio hasta lo que dibuja Compose, y una acción desde el botón hasta el código que modifica el estado.

## 1. Representar qué puede pasar sin perder información

Tomá primero la respuesta del servidor. Una página entrega elementos y un **cursor**, un valor que se envía en la próxima solicitud para continuar desde donde terminó la anterior. Si ya mostramos la primera página y falla la segunda, necesitamos conservar tres datos: los elementos visibles, el cursor que falló y el hecho de que debemos ofrecer un reintento. Un único `Error` de pantalla pierde esa relación. En cambio, un error **dentro** del estado con contenido permite expresar el caso completo.

La pantalla distingue también lo que se está escribiendo de la consulta que produjo la lista. Si se muestran facturas y la persona escribe «recibos» sin tocar **Buscar**, la lista sigue perteneciendo a «facturas». Guardar un solo `query` para ambos usos podría mezclar páginas de dos búsquedas. En este ejemplo la decisión de producto es explícita: escribir actualiza el borrador y pulsar **Buscar** aplica la consulta.

```kotlin
data class Task(val id: Long, val title: String)
data class Page(val items: List<Task>, val nextCursor: String?)

interface SearchRepository {
    suspend fun search(query: String, cursor: String?): Page
}

data class SearchUiState(
    val draft: String = "",
    val results: SearchResults = SearchResults.Idle,
)

sealed interface SearchResults {
    data object Idle : SearchResults
    data object InitialLoading : SearchResults
    data class InitialError(val query: String) : SearchResults

    data class Content(
        val query: String,
        val items: List<Task>,
        val nextCursor: String?,
        val append: AppendStatus = AppendStatus.Ready,
    ) : SearchResults
}

enum class AppendStatus { Ready, Loading, Failed }
```

`SearchResults` expresa qué ocupa la zona de resultados. Antes de la primera respuesta puede estar vacía, cargando o en error. Después de la respuesta hay un `Content`. Si tiene cero elementos y el servidor indica que no hay otra página, la búsqueda terminó sin coincidencias. `AppendStatus` vive dentro de `Content` porque solo podemos cargar una página adicional cuando ya tenemos una respuesta inicial. La lista y el cursor forman parte de la misma actualización, así que la UI recibe una versión coherente de ambos.

El contrato del ejemplo usa `cursor = null` para pedir la primera página y `nextCursor = null` para indicar el fin. El repositorio devuelve elementos identificados por ID, sin duplicarlos entre páginas, y comunica fallos transitorios de transporte con `IOException`. La implementación del repositorio puede cambiar según el cliente HTTP o el origen de datos. Debe poder llamarse desde Main sin bloquear ese hilo.

## 2. Darle la escritura al componente que puede mantener la coherencia

El campo de texto solo sabe que alguien escribió algo. La lista solo sabe que alguien tocó **Cargar más**. El `ViewModel` tiene el borrador, la consulta aplicada, el cursor vigente y el repositorio. Por eso es el lugar que puede decidir si corresponde iniciar la búsqueda o reintentar una página y publicar el resultado sin mezclar consultas.

En Compose, **elevar estado** (*state hoisting*) significa que el componente recibe el valor desde quien lo posee y comunica intenciones mediante callbacks. El campo recibe `value = state.draft` y llama a `onDraftChange`. El dato vuelve a la pantalla desde el `ViewModel`. Ese recorrido es el flujo unidireccional: la UI emite acciones y el propietario publica los valores que la UI debe mostrar. El `MutableStateFlow` privado permite escribir desde el `ViewModel` y `StateFlow` expone una vista observable de solo lectura. [Propiedad del estado en Compose](https://developer.android.com/develop/ui/compose/state-hoisting) · [State holders y estado de UI](https://developer.android.com/topic/architecture/ui-layer/stateholders)

```kotlin
import androidx.annotation.MainThread
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import java.io.IOException
import kotlinx.coroutines.Job
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch

class SearchViewModel(
    private val repository: SearchRepository,
) : ViewModel() {
    private val _uiState = MutableStateFlow(SearchUiState())
    val uiState = _uiState.asStateFlow()
    private var request: Job? = null

    @MainThread
    fun changeDraft(value: String) {
        _uiState.update { it.copy(draft = value) }
    }

    @MainThread
    fun search(rawQuery: String) {
        val query = rawQuery.trim()
        if (query.isEmpty()) return
        request?.cancel()
        show(SearchResults.InitialLoading)
        load(query, previous = null)
    }

    @MainThread
    fun loadMore() {
        val current = _uiState.value.results as? SearchResults.Content ?: return
        if (current.nextCursor == null || current.append == AppendStatus.Loading) return

        show(current.copy(append = AppendStatus.Loading))
        load(current.query, previous = current)
    }

    private fun load(query: String, previous: SearchResults.Content?) {
        request = viewModelScope.launch {
            val next = try {
                val page = repository.search(query, previous?.nextCursor)
                SearchResults.Content(
                    query = query,
                    items = previous?.items.orEmpty() + page.items,
                    nextCursor = page.nextCursor,
                )
            } catch (_: IOException) {
                previous?.copy(append = AppendStatus.Failed)
                    ?: SearchResults.InitialError(query)
            }

            ensureActive()
            show(next)
        }
    }

    private fun show(results: SearchResults) {
        _uiState.update { it.copy(results = results) }
    }
}
```

Seguí el fallo de la segunda página. `loadMore()` lee el `Content` actual y lo publica con `append = Loading`. Conserva los elementos y el cursor. Como el cambio ocurre antes de lanzar la corrutina, un segundo toque en Main ve `Loading` y sale sin enviar otra solicitud. Si el repositorio arroja `IOException`, el código vuelve al mismo contenido con `append = Failed`. El botón **Reintentar** llama otra vez a `loadMore()`. Como esa rama conservó el cursor, se repite exactamente la página que falló. Tras una respuesta exitosa, se agregan sus elementos y se publica el cursor nuevo.

Si la persona escribe mientras se carga la página, `show()` copia el estado **actual** y cambia solo `results`. El borrador escrito durante la espera sigue ahí. Si además pulsa **Buscar**, se cancela la solicitud anterior y comienza la nueva búsqueda. `ensureActive()` comprueba que la corrutina siga activa justo antes de publicar. Así, aunque el repositorio devuelva tarde un valor o un `IOException`, la corrutina cancelada no publica ese desenlace. Los manejadores se invocan desde Main y el trabajo de pantalla corre en `viewModelScope`. [Producción de estado de UI](https://developer.android.com/topic/architecture/ui-layer/state-production) · [Buenas prácticas de corrutinas](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)

## 3. Usar ese estado para decidir qué dibujar

`SearchRoute` conecta el `ViewModel` al destino. `collectAsStateWithLifecycle()` convierte el flujo en estado que Compose observa y controla su recolección según el ciclo de vida. `SearchScreen` recibe ese estado y las acciones. Eso permite renderizar una pantalla de error o de carga con datos concretos en una prueba o en una preview, sin tener que disparar una solicitud.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.material3.Button
import androidx.compose.material3.CircularProgressIndicator
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.lifecycle.compose.collectAsStateWithLifecycle

@Composable
fun SearchRoute(viewModel: SearchViewModel) {
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    SearchScreen(state, viewModel::changeDraft, viewModel::search, viewModel::loadMore)
}

@Composable
fun SearchScreen(
    state: SearchUiState,
    onDraftChange: (String) -> Unit,
    onSearch: (String) -> Unit,
    onLoadMore: () -> Unit,
) {
    Column {
        OutlinedTextField(
            value = state.draft,
            onValueChange = onDraftChange,
            label = { Text("Buscar tareas") },
            singleLine = true,
        )
        Button(
            onClick = { onSearch(state.draft) },
            enabled = state.draft.isNotBlank(),
        ) { Text("Buscar") }

        when (val results = state.results) {
            SearchResults.Idle -> Text("Ingresá una consulta")
            SearchResults.InitialLoading -> CircularProgressIndicator()
            is SearchResults.InitialError -> {
                Text("No pudimos cargar los resultados")
                Button(onClick = { onSearch(results.query) }) { Text("Reintentar") }
            }
            is SearchResults.Content -> LazyColumn {
                if (results.items.isEmpty() && results.nextCursor == null) {
                    item { Text("Sin resultados para «${results.query}»") }
                }
                items(results.items, key = { it.id }) { task ->
                    Text(task.title)
                }
                if (results.nextCursor != null) {
                    item(key = "pagination") {
                        when (results.append) {
                            AppendStatus.Ready ->
                                Button(onClick = onLoadMore) { Text("Cargar más") }
                            AppendStatus.Loading -> CircularProgressIndicator()
                            AppendStatus.Failed -> Column {
                                Text("No pudimos cargar la siguiente página")
                                Button(onClick = onLoadMore) { Text("Reintentar") }
                            }
                        }
                    }
                }
            }
        }
    }
}
```

El cambio de `Loading` a `Failed` de la carga adicional conserva activa la misma rama `Content`. Compose recibe la misma lista de elementos con las mismas claves y actualiza el pie. Ese detalle completa la solución: el modelo preserva los datos, y la estructura del composable preserva la lista mientras cambia el pie. Para integrarlo en una app, creá el `SearchViewModel` en el destino con la fábrica o la inyección de dependencias del proyecto. [Estado en Compose](https://developer.android.com/develop/ui/compose/state)

## Verificar el comportamiento y aplicar la decisión en producción

Usá un repositorio controlado que primero devuelva veinte tareas y el cursor `"p2"`. Hacé que la primera solicitud de `"p2"` falle y que la segunda tenga éxito. La secuencia observable debe ser **20 elementos → 20 con progreso al pie → 20 con reintento → 40 elementos**. En un test del `ViewModel`, comprobá que las llamadas lleven los cursores `null, "p2", "p2"` y que el cursor cambie solo al recibir la página correcta. En una prueba de Compose, comprobá que la lista y el reintento se muestren juntos. Podés usar un repositorio con respuestas diferidas para verificar también que una búsqueda nueva invalide la anterior.

En un proyecto que ya usa **Paging 3**, conservá la misma decisión de diseño y delegá el control de páginas a Paging. El `ViewModel` es dueño de la consulta, y `LazyPagingItems.loadState.refresh` y `loadState.append` informan de las cargas correspondientes. Ante un `append` fallido, mantené los elementos y usá `LazyPagingItems.retry()` en el pie. Así evitás crear un segundo estado de carga que pueda quedar desincronizado. La paginación manual de esta nota sirve para ver las transiciones que la biblioteca encapsula. [Estados de carga de Paging](https://developer.android.com/topic/libraries/architecture/paging/load-state)

## Síntesis

Un estado de UI útil preserva lo que sigue siendo válido cuando algo falla. En este caso, la consulta aplicada identifica los resultados, el cursor identifica la página pendiente y el error pertenece a la carga adicional. El `ViewModel` coordina esos cambios y Compose convierte cada versión del estado en una pantalla verificable. Esa decisión se puede defender en una entrevista con una evidencia concreta: después de un fallo, los veinte resultados siguen ahí y el siguiente intento vuelve a pedir `"p2"`.

Fuentes técnicas consultadas el 8 de diciembre de 2026. Se compilaron los tres bloques y se verificó el comportamiento del `ViewModel` en JVM con un repositorio simulado. La comprobación visual queda como prueba de UI.
