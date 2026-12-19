# EPAM · Repaso para la entrevista de ingeniería Android

Tocás **Crear tarea**. El servidor guarda la tarea, pero el teléfono pierde la conexión antes de recibir la respuesta. La pantalla muestra «Error al guardar». Tocás de nuevo y aparecen dos tareas iguales. Hay dos problemas distintos. La app afirmó algo que desconocía y el sistema permitió ejecutar dos veces la misma intención.

## Guía de lectura

Actualizado el 19 de diciembre de 2026. Las fuentes de la guía original se consultaron el 18 y las de la ampliación el 19. El caso es hipotético. Las preguntas de entrevista son ejemplos de preparación.

**Para una primera pasada de 30 minutos**, reservá 10 para WireMock y Retrofit, 5 para el YAML, 10 para web y microservicios y 5 para comparar Firestore con PostgreSQL. El resto del apunte sirve para profundizar por tema.

- **Android** · [[#Android SDK|SDK]] · [[#Kotlin para un rol senior|Kotlin]] · [[#Jetpack Compose para un rol senior|Compose]] · [[#Coroutines avanzadas|Coroutines]]
- **Arquitectura y red** · [[#Dagger y Hilt]] · [[#MVI desde MVVM y MVP|MVI]] · [[#OkHttp y Retrofit]]
- **Pruebas** · [[#Android Testing]] · [[#JUnit en la JVM|JUnit]] · [[#Ejemplo breve de Espresso|Espresso]] · [[#WireMock]] · [[#Preguntas posibles de entrevista con respuestas modelo|WireMock en la entrevista]]
- **Backend** · [[#Aplicaciones web y diseño REST|Web y REST]] · [[#Microservicios y patrones]] · [[#SQL y NoSQL desde PostgreSQL|SQL, NoSQL y Firestore]]
- **Entrega y conversación** · [[#Crear un YAML de GitHub Actions|Crear el YAML]] · [[#Cómo contarlo en la entrevista|IA e inglés]]

> [!info]- Alcance de las pruebas
> Se ejecutaron siete pruebas JUnit en la JVM. Tres cubren el reductor MVI, tres comprueban la carga concurrente del panel (timeout, error de foto y cancelación al fallar la lista) y una ejecuta Retrofit con OkHttp y WireMock en localhost. El YAML se validó como sintaxis. Los demás fragmentos son ilustrativos. No se ejecutó un proyecto Android, un workflow remoto ni una base de datos.

## Android SDK

El **Software Development Kit de Android** reúne las plataformas y herramientas con las que compilás, instalás y depurás una aplicación. Android Studio es el entorno de desarrollo. Gradle y el Android Gradle Plugin coordinan la compilación. El SDK aporta, entre otras piezas, el `android.jar` de cada plataforma con las firmas de las APIs, herramientas como AAPT2 para procesar recursos y `adb` para comunicarte con el dispositivo. Al ejecutar la app, la implementación de las APIs de plataforma la aporta Android en el equipo.

Pensá en una app con `minSdk = 26` que usa una API introducida en el nivel 33. Con `compileSdk` 33 o superior el compilador reconoce la referencia. Un dispositivo con API 26 todavía puede instalar la app y carecer de esa función. Buscá primero una alternativa compatible de AndroidX o protegé la llamada con `Build.VERSION.SDK_INT >= 33` y definí el comportamiento anterior. `targetSdk` declara el nivel de comportamiento de Android para el que adaptaste la app. Subirlo puede activar cambios de comportamiento en versiones recientes. Para verificar esta migración, probaría el flujo en el mínimo soportado, alrededor de la frontera de la API y en la versión que introduce el cambio de comportamiento.

[Herramientas del SDK](https://developer.android.com/tools) · [Configuración del build](https://developer.android.com/build)

## Kotlin para un rol senior

### Identidad, igualdad y mutabilidad

Un error frecuente en una lista de tareas empieza con una optimización aparentemente inocente. Se reutiliza la misma lista, se le agrega un elemento y se publica una copia del estado. `data class.copy()` hace una copia superficial. Si ambos estados comparten la lista, también acabás de modificar el estado anterior. `StateFlow` compara por igualdad y puede suprimir la emisión. La pantalla podría actualizarse después por otro motivo y esconder el defecto.

```kotlin
data class Bandeja(val ids: List<String> = emptyList())

fun agregar(estado: Bandeja, id: String): Bandeja =
    if (id in estado.ids) estado else estado.copy(ids = estado.ids + id)
```

Acá `+` produce otra lista. El estado anterior debe seguir vacío después de agregar el primer ID. `val` fija la referencia y `List` ofrece una interfaz de lectura, pero otra referencia mutable al mismo objeto todavía podría alterarlo. El costo de copiar crece con la lista. Para colecciones grandes mediría el costo y consideraría paginación o colecciones persistentes. Recordá además que una data class genera igualdad y copia a partir de las propiedades del constructor primario. `==` consulta igualdad estructural y `===` compara referencias.

### Modelar contratos y costos

**Nulabilidad e interoperabilidad.** Una API Java sin anotaciones puede exponer tipos de plataforma. Kotlin permite ciertas asignaciones que pueden fallar en ejecución. Validá al convertir el DTO a dominio. Si falta el ID obligatorio de la tarea, devolver una cadena vacía mezcla muchas tareas bajo la misma identidad. Modelá el error de contrato en el límite. Reservá `null` para ausencias válidas como una foto opcional.

**Tipos cerrados y genéricos.** Usá una `sealed interface` cuando cada resultado lleve datos diferentes. Un `when` exhaustivo obliga a tratar un estado nuevo. Si `Fuente<out T>` solo entrega valores, una fuente de tareas específicas puede usarse donde se leen elementos más generales. Si `Destino<in T>` recibe valores, un destino que acepta cualquier elemento puede recibir tareas. Una colección que lee y escribe el mismo tipo necesita ambas garantías y suele ser invariante.

**Colecciones, funciones y rendimiento.** Si por cada tarea buscás el autor con `usuarios.firstOrNull`, en el peor caso recorrés todos los usuarios por cada tarea. Con `usuarios.associateBy { it.id }` pagás una pasada y memoria adicional para resolver cada búsqueda en tiempo promedio constante. Si hay IDs repetidos gana el último. Definí si eso es válido. `asSequence()` puede ahorrar trabajo al encadenar filtros y cortar con `take`, pero suma costo de iteración. `inline` permite insertar el cuerpo de una función de orden superior y sus lambdas en el punto de llamada, lo que puede reducir asignaciones. `reified` permite usar el tipo en operaciones como `is T` dentro de esa función. La comprobación de una lista sigue sin validar automáticamente el tipo de cada elemento.

[Data classes](https://kotlinlang.org/docs/data-classes.html) · [Varianza y borrado de tipos](https://kotlinlang.org/docs/generics.html)

## Jetpack Compose para un rol senior

### Propiedad del estado y componentes reutilizables

Diseñá una fila que recibe `tarea`, `seleccionada` y `onSeleccionar(id)`. Si una barra superior muestra cuántas tareas hay seleccionadas, la selección debe vivir en el propietario común de la lista y la barra. Mantener otro booleano con `remember` en cada fila permite que ambos valores se contradigan. La apertura de un menú que solo afecta a la fila puede quedar local. Este criterio para elevar estado se conoce como *state hoisting*. Un componente que recibe datos y callbacks se puede previsualizar y probar sin construir el ViewModel.

### Identidad y efectos

En `LazyColumn`, usá `items(tareas, key = { it.id })` para preservar la identidad al insertar una fila arriba. Sin una clave apropiada, el estado local puede seguir a la posición y aparecer en otra tarea. Una clave tampoco persiste el estado de negocio. Probalo abriendo el menú de la segunda fila y reordenando la lista.

`LaunchedEffect(id)` cancela y reinicia su coroutine cuando cambia el ID o deja la composición. Si un temporizador debe seguir corriendo pero al terminar necesita el callback más reciente, leé ese callback mediante `rememberUpdatedState`. Para un observador que requiere alta y baja simétricas usá `DisposableEffect` con `onDispose`. Elegí la clave por el recurso cuya identidad cambia. Un listener asociado al propietario de ciclo de vida debe volver a registrarse si cambia ese propietario.

### Diagnosticar una lista que pierde fluidez

Compose puede trabajar en composición, medición y colocación dentro del layout, y dibujo. Una lectura observable invalida el alcance que la hizo. Si leés el desplazamiento de scroll en composición para calcular una posición, cada cambio puede volver a ejecutar esa parte. Cuando solo cambia la posición, `Modifier.offset { IntOffset(0, -scroll.value) }` posterga la lectura a la colocación. Si solo cambia un color pintado, una lectura en dibujo puede evitar trabajo anterior.

Para mostrar un botón al salir de la primera fila, `remember { derivedStateOf { listState.firstVisibleItemIndex > 0 } }` permite observar un booleano que cambia con menor frecuencia que el índice. Si el resultado cambia tanto como la entrada, esa capa agrega trabajo. La estabilidad de parámetros influye en cómo Compose decide omitir ejecuciones. Declarar `@Immutable` es asumir un contrato que tu tipo debe cumplir. Una lista mutable escondida detrás de ese contrato puede dejar datos viejos visibles.

Verificá con el mismo gesto, los mismos datos y una build representativa. Mirá los conteos de recomposición para localizar el alcance y una traza de frames para comprobar si mejora la fluidez. Si domina la decodificación de imágenes o una medición costosa, reducir el contador de recomposiciones puede dejar intacto el problema.

[Fases y rendimiento](https://developer.android.com/develop/ui/compose/performance/phases) · [Buenas prácticas](https://developer.android.com/develop/ui/compose/performance/bestpractices) · [Efectos](https://developer.android.com/develop/ui/compose/side-effects)

## Coroutines avanzadas

### Elegir quién es dueño del trabajo y dónde se ejecuta

Una coroutine es una ejecución que puede suspenderse y reanudarse. El `CoroutineScope` aporta el contexto desde el que lanzás trabajo. Su `Job` organiza la relación entre padres e hijos, el dispatcher decide dónde puede ejecutarse cada tramo y la función suspendida define cuándo se puede ceder el hilo. La primera decisión es cuánto debe vivir la operación.

| Necesidad | Elección | Consecuencia observable |
|---|---|---|
| Lanzar una carga para el estado de pantalla | `viewModelScope.launch` | Sobrevive a una rotación con el mismo ViewModel y se cancela al limpiarlo |
| Observar un flujo solo mientras una View está visible | `viewLifecycleOwner.lifecycleScope` y `repeatOnLifecycle(STARTED)` | El bloque se cancela al bajar de STARTED y se relanza al volver. El scope por sí solo dura hasta destruir la vista |
| Cargar dos datos para devolver un solo resultado | `coroutineScope` y dos `async` | La función espera a los hijos y un fallo ordinario de uno cancela a los demás |
| Coordinar trabajos independientes | `supervisorScope` | Un hijo que falla no cancela directamente a sus hermanos. Cada error necesita tratamiento |
| Completar trabajo fuera de una pantalla | Scope de aplicación inyectado para trabajo en proceso, o persistencia y WorkManager si debe reanudarse | Un scope en memoria desaparece si muere el proceso |

**Main** ejecuta trabajo de UI corto. **Default** distribuye cálculo intensivo, por ejemplo ordenar y agrupar miles de elementos. **IO** está pensado para esperas bloqueantes como acceder a archivos con una API síncrona. Un dispatcher es una política de ejecución. Cambiar de Default a IO puede reutilizar un hilo. No dependas del nombre del hilo para determinar la corrección.

```kotlin
class Lector(
    private val io: CoroutineDispatcher,
    private val cpu: CoroutineDispatcher
) {
    suspend fun ids(archivo: File): List<String> {
        val lineas = withContext(io) { archivo.readLines() }
        return withContext(cpu) {
            lineas.map { it.trim() }.distinct().sorted()
        }
    }
}
```

El llamador puede invocar `ids` desde Main. Cada `withContext` espera su resultado y devuelve el control al contexto anterior. En producción inyectarías IO y Default. El ejemplo presupone un archivo chico que cabe en memoria. Para un archivo grande cambiaría primero la lectura por lotes. Si la biblioteca ya ofrece una operación suspendida segura para Main, como la llamada asíncrona de Retrofit, envolverla por rutina en IO agrega una transición innecesaria.

### Dos operaciones concurrentes con una dependencia opcional

La pantalla necesita tareas, pero puede mostrarse sin foto. Iniciar una operación, esperar su resultado y recién entonces lanzar la otra suma ambas latencias. `launch` devuelve un `Job` para seguir o cancelar trabajo. `async` devuelve un `Deferred<T>` cuyo valor se obtiene con `await()`. Creamos ambos antes de esperar.

```kotlin
import java.io.IOException
import kotlinx.coroutines.*

data class Panel(val tareas: List<String>, val avatar: String?)

suspend fun cargarPanel(
    listar: suspend () -> List<String>,
    foto: suspend () -> String
): Panel = coroutineScope {
    val tareas = async { listar() }
    val avatar = async {
        try {
            withTimeoutOrNull(800) { foto() }
        } catch (e: IOException) {
            currentCoroutineContext().ensureActive()
            null
        }
    }
    Panel(tareas.await(), avatar.await())
}
```

El bloque de la foto convierte dos fallos previstos en ausencia de imagen. `withTimeoutOrNull` limita la espera cooperativa a 800 ms y una `IOException` representa aquí una falla de transporte. `ensureActive()` vuelve a comprobar que el padre siga activo si la operación cancelada informó un error de E/S. Los errores inesperados siguen propagándose. Si falla la lista, se cancela la foto. Si se abandona la pantalla, se cancelan ambas.

¿Por qué no alcanza con envolver `avatar.await()` en un `try/catch`? En un `coroutineScope` normal, una excepción ordinaria del hijo ya puede haber cancelado al padre antes del `await`. Por eso capturamos la falla recuperable dentro del hijo. Otra posibilidad es `supervisorScope` y tratar cada excepción al esperar el resultado. Si una excepción escapa del propio bloque supervisor, también termina ese bloque y cancela el trabajo restante.

### Cancelación, estado compartido y Flow

La cancelación es cooperativa. Un bucle largo de CPU puede llamar a `ensureActive()` por lote. `finally` libera recursos incluso al cancelar. `runCatching` captura también `CancellationException`, así que hay que propagarla cuando corresponda. Si dos coroutines ejecutan `estado.value = estado.value.copy(...)` pueden pisarse al partir de la misma lectura. `update { ... }` sirve para una transformación atómica pura. Para una sección crítica más amplia podés usar `Mutex.withLock`, evitando retenerlo mientras esperás una red lenta.

Para una búsqueda, `consultas.debounce(300).distinctUntilChanged().flatMapLatest { repo.buscar(it) }` espera una pausa, omite consultas iguales y reemplaza la búsqueda al llegar la siguiente emisión. La anterior puede completar durante esos 300 ms. Si el requisito es ocultar resultados viejos desde la primera tecla, invalidalos al editar o mové la espera dentro del bloque que se cancela. `stateIn` comparte el flujo como estado y `SharingStarted.WhileSubscribed(5_000)` tolera una breve interrupción de suscriptores antes de detener el origen. Esos cinco segundos no garantizan la entrega de eventos.

[Contexto y dispatchers](https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html) · [Excepciones y supervisión](https://kotlinlang.org/docs/exception-handling.html) · [Coroutines en Android](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)

## Dagger y Hilt

Hilt está construido sobre Dagger. Ya conocés la parte común si usás inyección por constructor, módulos, qualifiers y scopes. La diferencia más visible al abrir un proyecto de Dagger puro es que tenés que localizar quién crea cada componente, qué dependencias recibe y cuánto tiempo conserva esa instancia.

| Decisión | Dagger sin Hilt | Hilt |
|---|---|---|
| Definir el grafo | Declarás `@Component`, subcomponentes o dependencias entre componentes | Hilt genera una jerarquía para Android a partir de `@HiltAndroidApp` y los puntos de entrada |
| Incluir un módulo | Lo enumerás en el componente o lo incluís desde otro módulo | `@InstallIn(SingletonComponent::class)` indica en qué componente se instala |
| Instanciar e inyectar | Llamás a una factoría generada y conservás el componente. Exponés métodos de provisión o inyección | `@AndroidEntryPoint` integra la inyección con componentes Android compatibles y `@HiltViewModel` con la creación del ViewModel |
| Elegir duración | Diseñás el alcance del componente y gestionás su referencia | Elegís alcances como `@ActivityScoped`, `@ActivityRetainedScoped` o `@ViewModelScoped` |

Pensá en un objeto que coordina dos ViewModels de la misma Activity y debe sobrevivir a la rotación. `@ViewModelScoped` produciría una instancia por ViewModel y `@ActivityScoped` se recrearía al rotar. `@ActivityRetainedScoped` podría compartirlo durante la vida lógica de esa Activity. En Dagger manual tendrías que preservar el componente equivalente. Para una sesión de usuario con cierre explícito, un componente propio de sesión puede representar mejor ese límite. En ambos diseños hay que liberar las referencias al cerrar la sesión.

### El mismo cliente en ambos grafos

```kotlin
// Dagger puro
@Module
object RedModule {
    @Provides @Singleton
    fun cliente(): OkHttpClient = OkHttpClient()
}

@Singleton
@Component(modules = [RedModule::class])
interface AppComponent {
    fun cliente(): OkHttpClient
}

// En Application, después de la generación de código
val grafo = DaggerAppComponent.create()
```

Con Hilt, al mismo `RedModule` le agregás `@InstallIn(SingletonComponent::class)` y usás el arranque de Hilt. Ya no necesitás declarar ese `AppComponent` ni llamar a `create()`. Instalar el módulo determina dónde está disponible el binding. El `@Singleton` sobre el proveedor determina si se reutiliza la instancia.

[Componentes de Hilt](https://dagger.dev/hilt/components.html) · [Hilt en Android](https://developer.android.com/training/dependency-injection/hilt-android)

### Construir el grafo con Dagger

Partí de una dependencia concreta. El controlador necesita un `RepositorioTareas`. Su implementación `RepositorioHttp` necesita un `OkHttpClient` y un almacén de operaciones pendientes. Dagger genera código durante la compilación para construir ese grafo. Si falta una dependencia, el error de compilación muestra el recorrido desde el objeto solicitado hasta el tipo que Dagger no sabe proporcionar.

Usaría `@Inject` en el constructor de `RepositorioHttp`, `@Binds` para asociarlo con la interfaz y `@Provides` para construir el cliente de terceros mediante su builder. El `@Component` reúne las piezas y expone los puntos de entrada. Si hay dos clientes del mismo tipo, uno autenticado y otro público, un qualifier como `@Autenticado` distingue cuál se solicita. Ante un `MissingBinding`, revisaría primero el tipo exacto y su qualifier y luego si el módulo forma parte del componente correcto.

Un scope comparte una instancia dentro del componente correspondiente. Dos componentes creados por separado pueden tener clientes distintos aunque ambos usen `@Singleton`. Mantendría el cliente compartido en el componente de aplicación para reutilizar conexiones. Evitaría que ese objeto retenga una Activity. Para probar el controlador a mano alcanza con pasar un repositorio falso por constructor. Reservaría la prueba del grafo real para comprobar el cableado de dependencias.

**Material de referencia** · [Dagger](https://dagger.dev/dev-guide/) · [Llamadas de OkHttp](https://raw.githubusercontent.com/square/okhttp/master/docs/features/calls.md) · [Semántica HTTP, RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)

## MVI desde MVVM y MVP

En MVP quizá resolvías el toque con `presenter.crear()` y después el presenter llamaba a `vista.mostrarProgreso()` y `vista.mostrarExito()`. La recreación de la vista obliga a decidir cómo reconstruir esas órdenes. En MVVM, el ViewModel expone datos observables y la vista renderiza el valor actual. En la variante de MVI que vamos a usar, además hacemos explícito el conjunto de acciones y las transiciones permitidas. Podés implementarla **dentro de un ViewModel**. Si ya usabas un único `UiState` y acciones en MVVM, gran parte del camino está hecho.

En una implementación de **Model–View–Intent (MVI)**, la vista traduce una interacción en una intención, por ejemplo crear o reintentar. El modelo representa lo que la pantalla puede mostrar. Un reductor recibe el estado actual y un evento y calcula el estado siguiente. Acá «intención» es una acción de la pantalla, distinta de un objeto Android `Intent`.

Android recomienda flujo unidireccional de datos (UDF). Los eventos suben desde la UI y el estado vuelve a la UI. MVI es una forma de concretar ese flujo. También podés usar un `ViewModel` con métodos y un único estado observable sin un reductor explícito. En este caso vale la pena aislarlo porque hay transiciones que queremos prohibir y probar.

### Modelar lo que sabemos

Con tres booleanos como `loading`, `failed` y `saved` sería posible mostrar éxito y error a la vez. Una jerarquía cerrada de Kotlin permite indicar qué dato existe en cada etapa. Una tarea confirmada tiene un ID del servidor. Una operación pendiente conserva el pedido original. Los dos identificadores tienen funciones diferentes.

```kotlin
data class Pedido(val clave: String, val titulo: String)

sealed interface Estado {
    object Listo : Estado
    data class Enviando(val pedido: Pedido) : Estado
    data class SinConfirmar(val pedido: Pedido) : Estado
    data class Creada(val id: String) : Estado
}

sealed interface Evento {
    data class Crear(val pedido: Pedido) : Evento
    object Reintentar : Evento
    data class SinRespuesta(val clave: String) : Evento
    data class Confirmada(val clave: String, val id: String) : Evento
}

fun reducir(actual: Estado, evento: Evento): Estado = when (evento) {
    is Evento.Crear ->
        if (actual == Estado.Listo) Estado.Enviando(evento.pedido) else actual

    Evento.Reintentar ->
        if (actual is Estado.SinConfirmar) Estado.Enviando(actual.pedido) else actual

    is Evento.SinRespuesta ->
        if (actual is Estado.Enviando && actual.pedido.clave == evento.clave)
            Estado.SinConfirmar(actual.pedido)
        else actual

    is Evento.Confirmada -> {
        val pendiente = when (actual) {
            is Estado.Enviando -> actual.pedido
            is Estado.SinConfirmar -> actual.pedido
            else -> null
        }
        if (pendiente?.clave == evento.clave) Estado.Creada(evento.id) else actual
    }
}
```

Seguí el pedido `A7` con título «Revisar PR». Desde `Listo`, el primer toque produce `Enviando(A7)`. Si entra otro `Crear(B9)`, se conserva el estado. Al perder la respuesta, la UI pasa a `SinConfirmar(A7)`. Un reintento vuelve a `Enviando(A7)`. Si llega la confirmación con ID `42`, la UI ya puede mostrar «Tarea 42 creada». Otra confirmación para `B9` carece de autoridad sobre ese pedido.

**Detalle de implementación.** Si el controlador lanza una petición cada vez que el resultado es `Enviando`, el segundo toque también dispara red. El reductor solo garantiza el estado. El controlador debe serializar los eventos, comparar el estado anterior con el siguiente y ejecutar el envío únicamente al entrar en `Enviando`. Esa decisión se toma antes de suspender. Evitá ejecutar red dentro de `MutableStateFlow.update`, cuya función puede evaluarse varias veces si hay escrituras concurrentes.

El ejemplo admite una sola operación y un intento activo a la vez. Si permitís intentos superpuestos, agregá un número de intento local. Una falla tardía del intento 1 podría marcar como fallido al intento 2 con la misma clave. Conservá la clave de negocio para deduplicar y usá el número local para descartar errores viejos. Una confirmación válida de la misma operación sigue siendo útil.

### Compose, ciclo de vida y restauración

El `ViewModel` expone un `StateFlow<Estado>` de solo lectura. En la pantalla, `val estado by viewModel.estado.collectAsStateWithLifecycle()` adapta el flujo a estado de Compose. Cuando cambia el valor, Compose puede volver a ejecutar las partes que lo leyeron. La pantalla dibuja el botón deshabilitado durante el envío y ofrece «Volver a confirmar» en el estado incierto.

Una recomposición puede ocurrir muchas veces. Poner `crear()` en el cuerpo del composable vincularía una escritura a la ejecución de la UI. Incluso `LaunchedEffect(Unit)` vuelve a arrancar al entrar de nuevo en composición. Para este caso, el toque origina la acción. La UI se limita a reflejar su progreso. Un `SharedFlow` sin repetición puede perder un aviso cuando no hay suscriptores. Representar la confirmación pendiente como estado permite recuperarla al volver.

| Cambio | Qué conservaría | Mecanismo y límite |
|---|---|---|
| Recomposición | Menú desplegado | `remember` mientras se conserve su posición e identidad en la composición |
| Rotación | Estado de la operación | El mismo `ViewModel` si conserva su propietario lógico |
| Recreación del proceso con estado guardado | ID de borrador o filtro | `SavedStateHandle` o `rememberSaveable` para valores pequeños restaurables |
| Cierre y reapertura con una escritura pendiente | Clave, contenido original y situación del envío | Registro persistente local, por ejemplo en Room, asociado a la cuenta |

En la versión persistente, el repositorio registra primero el pedido. Solo después inicia la llamada. Si falla la escritura local, puede informar que nunca se llegó a enviar. Si el proceso cae después de la llamada y antes de registrar la confirmación, al abrir la app vuelve a encontrar el pedido pendiente. Puede reconciliarlo con el servidor usando `A7`. La pantalla se reconstruye observando ese registro. Así se evita que memoria y almacenamiento compitan como dos versiones independientes de la misma operación.

**Material de referencia** · [Arquitectura Android](https://developer.android.com/topic/architecture/recommendations) · [Restauración](https://developer.android.com/develop/ui/compose/state-saving) · [Coroutines](https://developer.android.com/kotlin/coroutines/coroutines-best-practices) · [StateFlow y SharedFlow](https://developer.android.com/kotlin/flow/stateflow-and-sharedflow)

### Conectar el reductor con el efecto de red

Este fragmento va dentro del ViewModel. Tanto los callbacks de pantalla como las respuestas se procesan en Main. `repositorio.crear` es suspendida y devuelve el ID. El ejemplo recorta los errores de negocio para concentrarse en una pérdida de conexión.

```kotlin
private val _estado = MutableStateFlow<Estado>(Estado.Listo)
val estado = _estado.asStateFlow()

@MainThread
fun aceptar(evento: Evento) {
    val previo = _estado.value
    val nuevo = reducir(previo, evento)
    if (previo == nuevo) return
    _estado.value = nuevo
    if (nuevo !is Estado.Enviando) return

    val p = nuevo.pedido
    viewModelScope.launch {
        val resultado = try {
            Evento.Confirmada(p.clave, repositorio.crear(p))
        } catch (e: IOException) {
            currentCoroutineContext().ensureActive()
            Evento.SinRespuesta(p.clave)
        }
        aceptar(resultado)
    }
}
```

La transición ocurre antes de suspender. Si entran dos toques, el segundo conserva el mismo estado y sale antes de lanzar trabajo. En Compose, un botón de reintento llama a `aceptar(Evento.Reintentar)`. El costo de esta variante es mantener eventos, estados y efectos separados. Para una preferencia local de dos valores ese costo puede superar el beneficio. Para una operación con reintentos y respuestas tardías, las transiciones se vuelven verificables.

## OkHttp y Retrofit

`GET`, `POST` y `PUT` son métodos de HTTP. **Retrofit** interpreta una interfaz anotada y usa un conversor para pasar entre objetos y cuerpos HTTP. **OkHttp** ejecuta la llamada, administra conexiones y aplica políticas de transporte. Ubicar la responsabilidad correcta permite investigar un error sin modificar las tres capas a la vez.

### Repaso de Retrofit

Guardá este ejemplo como `Api.kt`. Para probarlo aislado podés colocar ambos archivos de red en `app/src/test/java/` dentro del mismo paquete. En una app, el contrato real vive en `src/main` y la prueba lo importa. La URL base termina en barra y la ruta relativa `tasks` conserva cualquier prefijo como `/api/`. Con `@GET("tasks/{id}")` y `@Path("id")` se construye una ruta de detalle. `@Query` agrega filtros a la URL.

```kotlin
import okhttp3.OkHttpClient
import retrofit2.Response
import retrofit2.Retrofit
import retrofit2.converter.gson.GsonConverterFactory
import retrofit2.http.Body
import retrofit2.http.Header
import retrofit2.http.POST

data class NuevaTarea(val title: String)
data class TareaDto(val id: String, val title: String)

interface TareasApi {
    @POST("tasks")
    suspend fun crear(
        @Header("Idempotency-Key") clave: String,
        @Body tarea: NuevaTarea
    ): Response<TareaDto>
}

fun crearApi(base: String, cliente: OkHttpClient): TareasApi =
    Retrofit.Builder()
        .baseUrl(base)
        .client(cliente)
        .addConverterFactory(GsonConverterFactory.create())
        .build()
        .create(TareasApi::class.java)
```

Al llamar a `api.crear("A7", NuevaTarea("Revisar PR"))` desde una coroutine obtenés `Response<TareaDto>`. Evaluá `isSuccessful` y tratá el caso de cuerpo ausente según el contrato. Para un 400 revisá `errorBody()`. Si declarás directamente `TareaDto`, Retrofit comunica un HTTP no exitoso mediante `HttpException`. Un fallo de transporte puede lanzar `IOException` en ambas variantes. Un JSON incompatible puede fallar en el conversor incluso con HTTP 201.

### Qué conviene dominar de OkHttp

**Conexiones y tiempos.** Compartí el cliente para reutilizar el pool de conexiones y el dispatcher de llamadas. Una `Call` representa una ejecución. `connectTimeout` limita el establecimiento de una conexión, `readTimeout` la espera de lectura y `writeTimeout` la escritura. `callTimeout` abarca la operación completa, incluidos DNS, conexión, intercambios y lectura del cuerpo. Un servidor que entrega fragmentos lentamente puede mantener cada lectura dentro del límite y aun así exceder el presupuesto total.

**Interceptors.** Un interceptor de aplicación observa una llamada lógica y puede agregar una cabecera de cliente. Un interceptor de red observa cada intercambio real, incluidos los que resultan de redirecciones, y no corre en un acierto de caché que evita la red. Si usás `chain.proceed` más de una vez en un interceptor de aplicación, cerrá primero el cuerpo anterior. Para renovar credenciales ante 401, un `Authenticator` puede construir una nueva solicitud. Acotá los intentos y coordiná renovaciones concurrentes para que diez respuestas 401 no disparen diez renovaciones simultáneas.

**Recursos, caché y diagnóstico.** Con OkHttp directo cerrá la respuesta con `use`. Si se configuró almacenamiento de caché, `Cache-Control` permite decidir frescura y un `ETag` puede revalidarse con `If-None-Match`. Un 304 de red permite reutilizar el cuerpo almacenado. Para investigar lentitud, observá con `EventListener` las etapas DNS, conexión, TLS y respuesta. Si la espera se concentra después de enviar el pedido, una traza del servidor ayuda a separar espera de red y procesamiento. Evitá registrar tokens o cuerpos con información privada.

[Retrofit y coroutines](https://raw.githubusercontent.com/square/retrofit/trunk/retrofit/src/main/java/retrofit2/KotlinExtensions.kt) · [Interceptores](https://raw.githubusercontent.com/square/okhttp/master/docs/features/interceptors.md) · [Eventos de OkHttp](https://raw.githubusercontent.com/square/okhttp/master/docs/features/events.md)

## Android Testing

Android Testing abarca una estrategia de pruebas. Elegí el entorno más chico que pueda detectar el fallo. La ubicación de la prueba y el alcance son decisiones distintas. WireMock prueba varias piezas en una JVM local y una prueba instrumentada puede cubrir un solo componente.

| Defecto buscado | Dónde probarlo | Evidencia |
|---|---|---|
| Se pierde la clave al reintentar | `src/test` con JUnit | Resultado del reductor |
| El JSON tiene el nombre equivocado | `src/test` con Retrofit y WireMock | Solicitud HTTP recibida y conversión de la respuesta |
| El botón queda habilitado durante el envío | `src/androidTest` en dispositivo o emulador | Estado de una View con Espresso o nodo semántico en Compose |
| Se crean dos filas con la misma clave | Integración del servicio y su base de prueba | Escrituras concurrentes y cantidad final de filas |

[Fundamentos de testing en Android](https://developer.android.com/training/testing/fundamentals)

### JUnit en la JVM

El reductor recibe valores y devuelve valores, así que podemos probarlo sin dispositivo. La primera prueba recorre el camino de recuperación. La segunda detecta un pedido que reemplaza al que está en vuelo. La tercera controla una confirmación ajena.

```kotlin
import org.junit.Assert.assertEquals
import org.junit.Test

class ModeloTest {
    private val pedido = Pedido("A7", "Revisar PR")
    private val envio = reducir(Estado.Listo, Evento.Crear(pedido))

    @Test fun reintentarConservaElPedido() {
        val pendiente = reducir(envio, Evento.SinRespuesta("A7"))
        assertEquals(Estado.SinConfirmar(pedido), pendiente)
        val nuevo = reducir(pendiente, Evento.Reintentar)
        assertEquals(Estado.Enviando(pedido), nuevo)
        val fin = reducir(nuevo, Evento.Confirmada("A7", "42"))
        assertEquals(Estado.Creada("42"), fin)
    }

    @Test fun dobleToqueConservaElPrimero() {
        val otro = Pedido("B9", "Revisar PR")
        assertEquals(Estado.Enviando(pedido), reducir(envio, Evento.Crear(otro)))
    }

    @Test fun ignoraConfirmacionAjena() {
        assertEquals(Estado.Enviando(pedido),
            reducir(envio, Evento.Confirmada("B9", "99")))
    }
}
```

**Verificación del ejemplo.** Las tres pruebas del reductor pasaron con JUnit 4.13.2. En particular, esas pruebas pasarían incluso si el controlador enviara dos peticiones idénticas.

### Probar el ViewModel y las coroutines

Para detectar ese defecto, inyectaría un repositorio falso que cuente invocaciones y quede suspendido hasta que la prueba libere un resultado. En una prueba local con `runTest`, reemplazaría Main por un dispatcher de prueba y compartiría el mismo `TestCoroutineScheduler` con los demás dispatchers de prueba. Restauraría Main al terminar.

El orden importa. Enviá dos acciones de creación, ejecutá lo pendiente con `runCurrent()` y comprobá que haya **una llamada** mientras el repositorio sigue suspendido. Liberá una falla de transporte y procesá las tareas pendientes. Recién entonces enviá el reintento. Ahora esperás **dos llamadas en total, ambas con A7**. Si el test solo observa el último estado, podría perder la transición intermedia porque `StateFlow` conserva el valor actual y un consumidor lento puede saltarse valores.

El tiempo virtual sirve para probar una espera implementada con `delay` en el scheduler de prueba. Un timeout de socket real sigue dependiendo del reloj real. Mezclar los dos en la misma prueba vuelve difícil interpretar una demora.

### Ejemplo breve de Espresso

JUnit organiza y ejecuta los casos. En JUnit 4, `@Test` identifica un caso, `@Before` prepara cada ejecución y `@After` libera recursos. Una aserción compara el resultado esperado con el obtenido. Espresso agrega operaciones para localizar Views, interactuar y comprobar el resultado. Este ejemplo supone una Activity de Views con validación local de título vacío y un TextView para el error.

```kotlin
@RunWith(AndroidJUnit4::class)
class FormularioTest {
    @get:Rule val pantalla = ActivityScenarioRule(CrearTareaActivity::class.java)

    @Test fun tituloVacioMuestraError() {
        onView(withId(R.id.titulo)).perform(clearText(), closeSoftKeyboard())
        onView(withId(R.id.crear)).perform(click())
        onView(withId(R.id.errorTitulo))
            .check(matches(withText(R.string.titulo_obligatorio)))
            .check(matches(isDisplayed()))
    }
}
```

El matcher localiza una vista concreta, `perform` interactúa y `check` inspecciona el resultado. Si el texto existe pero está oculto, la última aserción detecta el problema. El ejemplo requiere los recursos de la aplicación. [Espresso básico](https://developer.android.com/training/testing/espresso/basics)

En una pantalla clásica de Views, Espresso encuentra una vista con un matcher, ejecuta una acción y comprueba el resultado. Por ejemplo, `onView(withId(R.id.crear)).perform(click())`. En Compose, las pruebas buscan nodos del árbol semántico, la representación de textos, roles y acciones que expone la UI. Con `composeRule.onNodeWithText("Crear tarea").performClick()` podés iniciar el recorrido y con `assertIsNotEnabled()` comprobar el bloqueo mientras el repositorio está suspendido.

En una migración gradual podés abrir la pantalla desde una View con Espresso y comprobar el contenido Compose con su propia regla. Si el test falla ocasionalmente en CI, investigá qué operación sigue activa cuando se ejecuta la aserción. Usá un falso controlable o un recurso de inactividad de Espresso para trabajo externo que deba terminar. Para inspeccionar el estado intermedio, evitá que la sincronización espere justamente a que desaparezca ese estado. Un `Thread.sleep` arbitrario deja el resultado sujeto a la velocidad del dispositivo.

**Material de referencia** · [Pruebas locales](https://developer.android.com/training/testing/local-tests) · [Tiempo virtual y coroutines](https://developer.android.com/kotlin/coroutines/test) · [WireMock y fallos](https://wiremock.org/docs/simulating-faults/) · [Verificación HTTP](https://wiremock.org/docs/verifying/) · [Espresso](https://developer.android.com/training/testing/espresso/idling-resource) · [Pruebas de Compose](https://developer.android.com/develop/ui/compose/testing)

## WireMock

Imaginá que tu test del ViewModel pasa. El repositorio falso devuelve una tarea y la pantalla la muestra. Al probar con el backend, aparece un 400. El equipo descubre que Android envía `titulo` y la API espera `title`. El test nunca pudo detectar ese error porque reemplazaste el repositorio antes de que el serializador convirtiera el objeto Kotlin en JSON.

**WireMock levanta un servidor HTTP que controlás desde la prueba.** Cambiás la URL base del cliente por la dirección de ese servidor. Tu código sigue construyendo el pedido, agregando cabeceras, abriendo una conexión y leyendo la respuesta. La parte que controlás es lo que hay del otro lado de la conexión.

```text
Prueba de UI con un falso
Pantalla → ViewModel → Repositorio falso

Prueba de integración del cliente
Repositorio real → Serializador → OkHttp → WireMock
Repositorio real ← Conversión a Kotlin ← HTTP 201 + JSON
```

Antes del primer envío, la app asigna una clave a la operación, por ejemplo `A7`. Si pierde la respuesta, repite la solicitud con esa misma clave. La API acuerda reconocerla y devolver la tarea ya creada. A esta propiedad de repetir una operación conservando el mismo efecto la llamamos **idempotencia**. Una segunda tarea intencional, aunque tenga el mismo título, lleva otra clave. WireMock permite comprobar la parte del acuerdo que depende de Android.

### Implementación con Kotlin y JUnit

Este ejemplo usa un servidor embebido en el proceso de prueba. Para reproducirlo, agregá las dependencias necesarias en `app/build.gradle.kts` con `mavenCentral()` disponible. Se muestran las versiones usadas en la comprobación local como referencia reproducible. Si tu proyecto ya administra Retrofit, OkHttp y coroutines, respetá las versiones compatibles de su catálogo. WireMock queda limitado a los tests JVM.

```kotlin
dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.9.0")
    implementation("com.squareup.retrofit2:converter-gson:2.9.0")
    implementation("com.squareup.okhttp3:okhttp:4.10.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.8.1")
    testImplementation("junit:junit:4.13.2")
    testImplementation("org.wiremock:wiremock-standalone:3.13.1")
}
```

Creá `RedTest.kt` junto al ejemplo de [[#OkHttp y Retrofit|Retrofit]] en el paquete de prueba. El artefacto standalone incluye dependencias empaquetadas y se puede usar como biblioteca. El test crea el servidor y lo detiene por su cuenta. No hace falta un proceso externo ni un backend disponible.

```kotlin
import com.github.tomakehurst.wiremock.WireMockServer
import com.github.tomakehurst.wiremock.client.WireMock.*
import com.github.tomakehurst.wiremock.core.WireMockConfiguration.options
import kotlinx.coroutines.runBlocking
import okhttp3.OkHttpClient
import org.junit.Assert.assertEquals
import org.junit.Test

class RedTest {
    @Test fun creaUnaTarea() {
        val servidor = WireMockServer(options().dynamicPort().bindAddress("127.0.0.1"))
        servidor.start()
        try {
            servidor.stubFor(
                post(urlEqualTo("/tasks"))
                    .withHeader("Idempotency-Key", equalTo("A7"))
                    .withRequestBody(equalToJson("""{"title":"Revisar PR"}"""))
                    .willReturn(aResponse().withStatus(201)
                        .withHeader("Content-Type", "application/json")
                        .withBody("""{"id":"42","title":"Revisar PR"}"""))
            )
            val api = crearApi("http://127.0.0.1:${servidor.port()}/", OkHttpClient())
            val respuesta = runBlocking {
                api.crear("A7", NuevaTarea("Revisar PR"))
            }
            assertEquals(201, respuesta.code())
            assertEquals(TareaDto("42", "Revisar PR"), respuesta.body())
            servidor.verify(1, postRequestedFor(urlEqualTo("/tasks")))
        } finally {
            servidor.stop()
        }
    }
}
```

Ejecutá el caso desde Android Studio o, en un módulo `app` con variante debug, con `./gradlew :app:testDebugUnitTest --tests "*RedTest"`. `dynamicPort()` deja que el sistema asigne un puerto libre. El servidor solo escucha en la propia máquina. `runBlocking` hace esperar al hilo del test JVM por la respuesta de red real. Evitá usarlo para esperar red en el hilo principal de Android. El `finally` detiene el servidor aunque falle una aserción.

Probá mentalmente dos defectos. Si el nombre serializado pasa a ser `titulo`, el stub deja de coincidir. Si el cliente repite dos veces un POST correcto, ambas respuestas pueden ser 201 y la verificación del recuento es la que detecta el problema. El stub siguiente en JSON es una alternativa de configuración a la versión Kotlin.

### Primera prueba paso a paso

En una prueba local de JVM, iniciá WireMock en un puerto libre y pasale su URL al constructor del cliente antes de crear el repositorio. Si lo ejecutás en modo standalone, podés colocar la siguiente regla en `mappings/crear-tarea.json` dentro del directorio de trabajo del servidor. En una suite automatizada también podés registrar la regla por código. Se llama *stub* a la respuesta programada para una solicitud que cumple ciertas condiciones.

```json
{
  "request": {
    "method": "POST",
    "urlPath": "/tasks",
    "headers": {
      "Idempotency-Key": { "equalTo": "A7" }
    },
    "bodyPatterns": [
      { "equalToJson": "{\"title\":\"Revisar PR\"}" }
    ]
  },
  "response": {
    "status": 201,
    "headers": { "Content-Type": "application/json" },
    "jsonBody": { "id": "42", "title": "Revisar PR" }
  }
}
```

La mitad superior describe el pedido que debe llegar. La comparación de JSON acepta diferencias de formato como los espacios. La inferior establece qué responder. Al invocar la creación con la clave A7, el resultado esperado en el repositorio es una tarea con ID 42. Si la app sigue enviando `titulo`, la regla no coincide y, sin otra regla aplicable, WireMock devuelve por defecto 404. En este contexto, el 404 puede significar que la prueba recibió otro cuerpo, incluso con la ruta correcta.

Abrí el registro de solicitudes de WireMock, disponible mediante `GET /__admin/requests` en el servidor de prueba. Si está vacío, revisá la URL base, el puerto y si el cliente llegó a ejecutar la llamada. Si aparece el POST, compará método, ruta, cabeceras y cuerpo. Si hubo 201 pero el repositorio falló, inspeccioná la deserialización. Por ejemplo, la app quizá esperaba un entero y el stub entregó un texto.

La verificación agrega otra garantía. Un stub puede responder correctamente cinco veces sin que la prueba se queje. Para comprobar el doble toque, contá los POST recibidos mientras el primero está pendiente. Esperás uno. Aislá el registro entre pruebas para que una ejecución anterior no altere el recuento. Una prueba JVM evita además confundir la dirección local de la computadora con la del emulador.

### Reproducir una respuesta perdida

Para simular el timeout, usá una variante de la regla anterior. Agregá `"fixedDelayMilliseconds": 1500` dentro de `response` y configurá el cliente de prueba con un timeout de lectura de 500 ms. Así forzás una demora de respuesta. Para que el segundo intento funcione, WireMock permite agrupar reglas en un *scenario*, una secuencia con estado que cambia cuando llega una solicitud.

1. Configurá un escenario cuyo primer POST a `/tasks` cambie el escenario de estado y demore la respuesta más que el timeout de lectura del cliente. Controlá cualquier reintento automático para que el recuento sea reproducible.
2. Hacé que el siguiente POST responda con la tarea 42. Dispará el reintento desde la app después del estado incierto.
3. Revisá el registro de WireMock. Deben existir exactamente dos POST en total y dos coincidencias con la cabecera `Idempotency-Key: A7` y el JSON esperado. Contar solo las coincidencias correctas podría ocultar una tercera llamada con otra clave.

Si WireMock recibió `A7` y `B9`, revisá dónde se fabrica la solicitud. Si recibió dos veces `A7` y el servidor real genera dos tareas, el siguiente paso es probar la transacción del backend. WireMock entrega la respuesta que configuraste y por eso no puede demostrar la garantía de persistencia.

**Límite de la prueba.** El stub también puede estar equivocado. Si el equipo cambió el contrato a `taskTitle` y nadie actualizó el JSON, la prueba seguirá verde. Complementaría la suite con validación del contrato compartido y una prueba contra el servicio real en un entorno controlado.

[Reglas de WireMock](https://wiremock.org/docs/stubbing/) · [Escenarios](https://wiremock.org/docs/stateful-behaviour/) · [Demoras y fallos](https://wiremock.org/docs/simulating-faults/) · [Registro y verificación](https://wiremock.org/docs/verifying/)

### Preguntas posibles de entrevista con respuestas modelo

Estos son ejemplos de conversación técnica derivados de la oferta. EPAM no informó qué va a preguntar.

**¿Qué ganás frente a simular el repositorio?** Al sustituir el servidor mantengo la serialización, los interceptores y el manejo de errores del cliente real. Para comprobar únicamente una transición de pantalla prefiero un repositorio falso porque reduce las piezas involucradas.

**¿Cómo distinguirías un 500 de un timeout?** Con `aResponse().withStatus(500)` el servidor entrega una respuesta HTTP y pruebo el mapeo de ese estado. Con una demora mayor al timeout pruebo la excepción de transporte. Ante una escritura, la ausencia de respuesta deja incierto el resultado.

**¿Cómo evitarías pruebas intermitentes en CI?** Usaría un puerto dinámico por instancia, datos y escenarios aislados, cierre garantizado y verificación de solicitudes en lugar de pausas arbitrarias. Si comparto servidor, reinicio el estado y el registro entre casos sin interferir con pruebas paralelas.

**¿Por qué WireMock y no MockWebServer?** Para una cola pequeña de respuestas de OkHttp, MockWebServer puede ser suficiente. Si tengo que compartir mappings JSON, seleccionar la respuesta por cabeceras y cuerpo o simular una secuencia con estados, WireMock ofrece esas capacidades directamente. Ninguna de las dos herramientas ejecuta la transacción del servicio real.

[Instalación](https://wiremock.org/docs/download-and-installation/) · [API Java de WireMock](https://wiremock.org/docs/java-usage/)

## Aplicaciones web y diseño REST

Al abrir una aplicación web, el navegador pide un documento HTML. Interpreta su estructura, aplica reglas CSS y ejecuta JavaScript. El DOM representa los elementos del documento que el código puede consultar y modificar. Un framework de componentes permite describir parte de esa interfaz en función de su estado, una idea familiar si venís de Compose. El navegador añade restricciones propias sobre qué respuestas puede leer una página.

En una aplicación de página única o SPA, el router del cliente puede cambiar entre listado y detalle sin pedir un documento HTML completo en cada navegación. Al recargar directamente `/tasks/42`, el primer pedido va al servidor. Si el servidor solo conoce `/`, podés ver un 404 aunque la navegación interna funcione. En una SPA servida como archivos estáticos, configuraría una ruta de respaldo que entregue el HTML para las páginas válidas, preservando las rutas de la API y de archivos estáticos. Lo comprobaría pegando la URL en una pestaña nueva.

### El mismo formulario en el navegador

Imaginá una aplicación web que carga el listado de tareas y abre un formulario sin recargar la página. Separaría el borrador local del resultado confirmado por el servidor. Mientras se guarda, la lista puede mostrar una fila provisional identificada por `A7`. Cuando llega la tarea 42, la fila provisional debe reemplazarse. Si además llega una actualización del listado con la misma tarea, la UI debe reconciliarla por identidad para evitar un duplicado visual.

Con `fetch`, una respuesta HTTP 409 puede resolver la promesa normalmente. El cliente debe inspeccionar `response.ok` y `response.status`. Si un componente deja de necesitar una búsqueda, puede usar `AbortController` para abortarla. En un POST volvemos al problema inicial. Abortar la espera del navegador deja abierta la posibilidad de que el servidor haya completado el cambio.

Una aplicación renderizada en el servidor puede entregar antes contenido inicial útil y después activar interacciones en el navegador mediante hidratación. Para un tablero privado con filtros frecuentes, puede convenir cargar los datos en el cliente y cachear por usuario, filtros y página. Mediría el tiempo hasta que la lista permite interactuar y la cantidad de solicitudes repetidas. Al cambiar de cuenta invalidaría los datos que pertenecían a la sesión anterior.

Para diseñar la API, usaría `GET /tasks?limit=20&cursor=...` con un orden estable que incluya un desempate por ID. El cursor representa una posición, por ejemplo el último par de fecha e ID. Esto evita que insertar una tarea al principio desplace todas las páginas como ocurre con offsets. Si el campo usado para ordenar cambia durante la navegación, todavía puede haber saltos. Un listado que requiera una fotografía exacta necesita una estrategia de snapshot.

### Un fallo que solo ocurre en web

La página se sirve desde `https://app.example.com` y la API desde `https://api.example.com`. Son orígenes diferentes porque cambia el host. Al enviar JSON con una cabecera personalizada, el navegador suele hacer primero un **preflight**, una solicitud OPTIONS que consulta si el servidor permite el origen, el método y las cabeceras. Es parte de CORS, el mecanismo que regula el acceso desde scripts de otros orígenes.

Abrí la pestaña Network de las herramientas del navegador. Si aparece OPTIONS con 403 y nunca sale el POST, revisar la lógica de pantalla o el SQL no va a resolverlo. Verificá que el servidor o gateway permita el origen previsto, POST y las cabeceras `Content-Type` e `Idempotency-Key`. Volvé a probar y comprobá que salga el POST y el navegador pueda leer su respuesta. Si se usa una sesión con cookies entre estos orígenes, revisá también las opciones de credenciales del cliente y del servidor.

OkHttp en una aplicación Android nativa no aplica la política de origen del navegador. Por eso la misma API puede funcionar desde Android y fallar desde la web. CORS tampoco verifica si el usuario puede editar la tarea 42. El backend debe autenticar al usuario y autorizar el acceso al recurso en cada operación.

### El contrato que comparten las dos aplicaciones

El cliente genera la clave una sola vez. En esta API hipotética la envía en una cabecera acordada con el backend. Usamos `A7` para leer la traza fácilmente. En producción convendría un identificador con suficiente entropía.

```http
POST /tasks HTTP/1.1
Content-Type: application/json
Idempotency-Key: A7

{"title":"Revisar PR"}
```

El servidor responde inicialmente con `201 Created`, `Location: /tasks/42` y el cuerpo de la tarea. Si la respuesta se pierde, el cliente crea otra `Call` con el mismo pedido. En este contrato, una repetición completada devuelve `200 OK` y la misma tarea 42. La cabecera solo funciona si el servidor implementa el acuerdo. HTTP por sí solo no hace idempotente un POST.

OkHttp distingue una falla de transporte de una respuesta HTTP recibida. Un `503` llega como respuesta y requiere revisar el código. En Kotlin, `response.use { ... }` permite cerrar el cuerpo al terminar. Consumí el cuerpo una sola vez y convertí el resultado a un tipo del dominio. Si un interceptor agrega la clave generando un UUID en cada nueva llamada, se pierde la identidad que se guardó en el dispositivo. La clave debe viajar con el pedido original.

| Señal | Interpretación y decisión |
|---|---|
| Timeout tras enviar | Resultado incierto. Conservar el pedido y consultar el estado o repetir con la misma clave dentro del plazo acordado |
| 400 por título inválido | Mostrar el problema en el formulario. Una corrección del contenido conforma una operación nueva |
| 401 o 403 | Revisar credenciales ante 401. Ante 403, respetar la denegación de acceso. Evitar bucles de renovación |
| 409 por reutilizar la clave con otro contenido | En este contrato se rechaza la inconsistencia. Recuperar el pedido original y diagnosticar el origen del cambio |
| 429 o 503 | Considerar esperas crecientes con variación aleatoria, intentos acotados y `Retry-After` cuando esté presente y sea aplicable |

Una alternativa es `PUT /tasks/{id}` si el cliente puede elegir la identidad del recurso y la operación expresa crear o reemplazar su representación. Repetir el mismo PUT busca el mismo efecto. Si otra persona editó la tarea entre intentos, un reemplazo incondicional podría pisar su cambio. Para ediciones concurrentes, el servidor puede entregar un `ETag` y exigir `If-Match`. Una versión desactualizada produce `412 Precondition Failed`. Detectar dos versiones en conflicto requiere una política distinta de la deduplicación.

[Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) · [Renderizado en servidor](https://developer.mozilla.org/en-US/docs/Glossary/SSR) · [Semántica HTTP](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.2.2)

### Diseñar una API que pueda evolucionar

Partí de los recursos y sus relaciones. `GET /tasks/42` consulta una tarea, `POST /tasks` pide crear una en la colección y `PATCH /tasks/42` aplica una modificación parcial según el formato acordado. Un GET debe ser seguro para repetir sin provocar una acción de negocio. En un PATCH, establecer `completed = true` se puede repetir con el mismo efecto, mientras que incrementar un contador exige otra política. Para un procesamiento diferido, `202 Accepted` puede devolver una URL de seguimiento. El cliente todavía debe consultar el resultado.

Una app Android instalada hace meses puede seguir usando el mismo endpoint. Para agregar una prioridad, definiría el valor cuando el cliente antiguo la omita y verificaría que tolere campos desconocidos en respuestas. Agregar un valor a un enum puede romper un parser exhaustivo. Para errores, devolvería un código estable como `TITLE_REQUIRED` y el campo afectado para que web y Android localicen el mensaje sin comparar textos. Probaría el contrato con la versión anterior antes de retirar campos.

## Microservicios y patrones

Un microservicio implementa una capacidad del negocio detrás de un contrato y se puede desplegar de forma independiente. En el ejemplo, **Tareas** decide si el usuario puede crear una tarea y guarda su identidad. **Notificaciones** administra preferencias, canales y entregas. Cada servicio controla las escrituras de sus datos. Si Notificaciones actualiza directamente las tablas internas de Tareas, cambiar ese esquema obliga a coordinar ambos despliegues.

Para entender el costo de separarlos, seguí dos implementaciones. En la primera, Tareas llama por HTTP a Notificaciones y espera. Es fácil de seguir, pero si el proveedor de correo tarda cinco segundos, la creación puede quedar esperando un trabajo que el usuario no necesita para ver su tarea. Si el requisito exige validar un permiso antes de guardar, en cambio, la respuesta de autorización sí condiciona la escritura.

En la segunda, Tareas registra que ocurrió `TaskCreated` y un intermediario de mensajes lo entrega a Notificaciones. El consumidor lo procesa cuando tiene capacidad. Ahora puede caerse el envío de correo sin impedir crear tareas, pero hay que conservar los eventos pendientes y contemplar entregas repetidas. Primero resolvamos la escritura dentro de Tareas y después el paso entre servicios.

### De una transacción a dos servicios

Ahora agregá una notificación al responsable. Si el servicio guarda la tarea y cae antes de publicar el evento, nadie recibe el aviso. Si publica primero y falla la escritura, alguien recibe una notificación sobre una tarea inexistente.

El patrón **transactional outbox** guarda la tarea y una fila de evento dentro de la misma transacción local. Un proceso independiente publica los eventos pendientes. Si cae después de publicar pero antes de marcar el evento como enviado, puede repetirlo. El consumidor debe reconocer el ID del evento. Para una notificación dentro de la aplicación puede insertar el aviso con una restricción única sobre ese ID. Para un correo externo también necesita contemplar las garantías del proveedor.

La tarea puede aparecer inmediatamente mientras el aviso sigue pendiente. Esa diferencia observable es consistencia eventual. Mediría la antigüedad del evento pendiente más viejo, los reintentos y el retraso hasta la entrega. Si las dos capacidades pertenecen al mismo equipo, comparten despliegue y no necesitan escalar de forma independiente, empezaría con módulos en un servicio. Extraer notificaciones se justifica cuando el aislamiento de fallos o el ritmo de despliegue compensan el costo de operar la mensajería.

**Material de referencia** · [Fetch en MDN](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch) · [Restricciones en PostgreSQL](https://www.postgresql.org/docs/current/ddl-constraints.html) · [Atomicidad en MongoDB](https://www.mongodb.com/docs/manual/core/write-operations-atomicity/) · [Transactional outbox en AWS](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

### Diagnosticar una falla entre servicios

Un usuario ve la tarea 42 pero el aviso no llegó. Buscá el ID de la tarea en el registro de operaciones y el ID del evento en la outbox. Si el evento sigue pendiente, revisá el publicador. Si el intermediario lo recibió pero la cola crece, investigá el consumidor. Si el proveedor rechazó el destinatario como inválido, repetir indefinidamente la misma solicitud agrega carga. Conviene separar esos mensajes para investigarlos y permitir que los demás avancen.

Un identificador de traza sirve para seguir una ejecución entre servicios. La clave de operación identifica la misma intención entre reintentos y el ID de evento distingue lo publicado. Podés tener dos trazas de HTTP, una operación de creación y un evento publicado dos veces. Esa distinción ayuda a ubicar el duplicado sin registrar el contenido privado de la tarea.

### Elegir un patrón según el fallo

**API Gateway y Backend for Frontend (BFF).** Un gateway centraliza el punto de entrada y el enrutamiento. Si Android necesita en una sola llamada las primeras tareas y el nombre de cada responsable mientras web necesita columnas y filtros extra, un BFF móvil puede componer la respuesta adecuada. Mediría viajes de red y latencia total. Si el BFF hace veinte llamadas secuenciales por veinte autores, trasladó al servidor el costo que intentaba reducir. Una lectura por lote puede resolverlo sin multiplicar servicios.

**Timeout, reintento y circuit breaker.** Si el servicio de perfiles deja de responder, fijá cuánto de la latencia total puede consumir. Reintentá solo operaciones seguras de repetir, ante fallos transitorios y con espera creciente y aleatoria. Tres intentos en cada una de tres capas pueden producir hasta 27 llamadas al último servicio. Elegí dónde se aplica la política. Un circuit breaker abre el circuito después de suficientes fallos, corta llamadas temporalmente y después deja pasar unas pocas para comprobar la recuperación. Para un avatar se puede mostrar un marcador. Para un permiso obligatorio, no deberías conceder acceso por falta de respuesta.

**Saga.** Supongamos que crear una tarea de pago exige reservar crédito en otro servicio y luego confirmar la asignación. Cada servicio confirma una transacción local. Si la asignación es rechazada definitivamente, se emite una operación compensatoria que libera la reserva. No existe un rollback SQL que abarque las dos bases. Si la respuesta se perdió, primero conciliá el estado de la asignación para evitar liberar un crédito ya usado. Un coordinador puede ordenar los pasos (orquestación), o cada servicio reaccionar a eventos (coreografía). La compensación también puede fallar y requiere seguimiento. Para enviar un aviso opcional tras crear una tarea, el outbox suele ser suficiente.

[BFF](https://learn.microsoft.com/en-us/azure/architecture/patterns/backends-for-frontends) · [Circuit breaker](https://learn.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker) · [Patrón Saga](https://learn.microsoft.com/en-us/azure/architecture/patterns/saga)

## Crear un YAML de GitHub Actions

Git guarda el historial de cambios. GitHub aloja el repositorio y Actions ejecuta el workflow versionado con ese código. Para este ejemplo, creá **`.github/workflows/android-ci.yaml` en la raíz del repositorio**. La carpeta `.github` queda al mismo nivel que `app`. Podés hacerlo desde el IDE o crear el archivo desde GitHub con esa ruta completa.

```yaml
name: Android CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: read

jobs:
  verificar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Revisar código y ejecutar pruebas locales
        run: ./gradlew lintDebug testDebugUnitTest
      - name: Compilar el APK de prueba
        run: ./gradlew assembleDebug
```

El **workflow** es la automatización entera. `on` decide qué evento la inicia. En `pull_request`, el filtro indica la rama de destino. El **job** `verificar` se ejecuta en una máquina llamada *runner*. Sus pasos comparten el directorio de trabajo. `uses` reutiliza una acción existente y `run` ejecuta un comando. Checkout obtiene el código y setup-java configura el JDK. El wrapper del repositorio selecciona la distribución de Gradle.

Si una aserción de WireMock falla, Gradle devuelve un código de salida de error y el último paso normalmente se omite. Para impedir el merge, el repositorio debe exigir que ese chequeo pase. Crear el YAML por sí solo no impone esa regla. Las pruebas de Espresso necesitan dispositivo o emulador. Las pondría en otro job con el entorno Android preparado y la tarea instrumentada correspondiente.

En YAML, la sangría con espacios indica qué elementos dependen de otros. Cada guion debajo de `steps` inicia un paso. `run` debe quedar alineado con `name` dentro del mismo paso. `[main]` es una lista de una rama. Los nombres y versiones del ejemplo suponen que tu proyecto usa esas tareas y un JDK compatible. Si usás variantes como `demoDebug`, verificá los nombres con `./gradlew :app:tasks --all`.

Para probarlo, agregá el archivo a tu rama, hacé commit y push y abrí un pull request a `main`. Al hacer push a una rama distinta sin PR todavía no se cumple ninguno de los dos eventos del ejemplo. En la pestaña **Actions**, abrí `Android CI → verificar` y revisá la primera tarea que falla. Un error de sintaxis puede impedir crear el job. Un error de Gradle ocurre después de arrancar el runner.

Este YAML hace integración continua. El APK queda en la máquina temporal. Para conservarlo necesitás un paso de publicación de artefactos. Entrega continua implica preparar una versión distribuible, y despliegue continuo automatiza también su promoción cuando se cumplen las condiciones. Este ejemplo no firma ni publica versiones.

[Conceptos de GitHub Actions](https://docs.github.com/en/actions/about-github-actions/understanding-github-actions) · [Sintaxis de workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Artefactos](https://docs.github.com/en/actions/tutorials/store-and-share-data)

## SQL y NoSQL desde PostgreSQL

PostgreSQL es un motor relacional y SQL es el lenguaje con el que lo consultás. **Cloud Firestore sí es una base NoSQL**, concretamente documental. Firebase es una plataforma que también ofrece Realtime Database, otro producto con un modelo de árbol JSON. NoSQL agrupa varios modelos con garantías distintas. El punto de partida para elegir es qué lecturas necesitás resolver y qué cambios deben confirmarse juntos.

### SQL y la carrera que un chequeo previo no resuelve

Dos instancias del servicio reciben `A7` al mismo tiempo. Ambas consultan si ya existe. Ambas leen que todavía no existe. Si cada una inserta una fila con un ID autogenerado diferente, la clave primaria de la tarea permite las dos escrituras. El dato que hace falta proteger es **la combinación de cuenta y operación**.

Para una creación sencilla en PostgreSQL, una solución posible es imponer esa regla en la tabla de tareas. El siguiente fragmento ilustra el diseño y usa parámetros simbólicos.

```sql
CREATE TABLE tasks (
    id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    account_id bigint NOT NULL,
    operation_key text NOT NULL,
    title text NOT NULL,
    original_fingerprint text NOT NULL,
    UNIQUE (account_id, operation_key)
);

INSERT INTO tasks (account_id, operation_key, title, original_fingerprint)
VALUES (:account, :key, :title, :fingerprint)
ON CONFLICT (account_id, operation_key) DO NOTHING
RETURNING id;
```

El servicio obtiene la cuenta de la identidad autenticada y verifica el permiso de creación. Calcula una huella estable de los campos relevantes del pedido original. Si la inserción devuelve un ID, creó la tarea. Si no devuelve filas, en `READ COMMITTED` puede hacer una nueva consulta por cuenta y clave para leer la fila ya confirmada. Si la huella coincide, devuelve la misma identidad. Si difiere, rechaza el uso inconsistente de la clave. Una carrera con una eliminación o un error de transacción requiere tratamiento explícito.

Guardar la huella original permite comparar incluso si después cambió el título. Hay un límite más profundo. Si desaparece la tarea, con ella desaparecería la memoria de la operación. Cuando importa reproducir exactamente la respuesta inicial o conservar la deduplicación durante un plazo independiente, usaría una tabla de operaciones con clave, huella, estado y resultado, escrita en la misma transacción. El contrato debe indicar cuánto dura esa garantía.

**Prueba decisiva.** Lanzá dos solicitudes concurrentes contra el servicio con una base de prueba real, misma cuenta, clave y contenido. Comprobá que ambas resuelvan al mismo ID y que una consulta por cuenta y clave devuelva una fila. Repetí con contenido diferente y la misma clave para comprobar el rechazo. Usá otra cuenta para verificar el aislamiento. Dos solicitudes secuenciales dejarían sin explorar la carrera inicial.

### Familias de bases NoSQL

| Modelo | Productos | Acceso típico y costo |
|---|---|---|
| Documentos | Cloud Firestore, MongoDB | Leer una tarea con campos anidados en una operación. Repetir el nombre del autor acelera la lectura pero obliga a definir cómo actualizar copias |
| Clave y valor | Redis, DynamoDB también admite documentos | Recuperar una sesión por ID. Consultar por atributos secundarios requiere estructuras o índices adicionales |
| Columnas anchas | Apache Cassandra, Bigtable | Consultar eventos de una partición por rango. Una mala clave puede concentrar el tráfico |
| Grafos | Neo4j, Amazon Neptune | Recorrer dependencias entre tareas o relaciones de permisos. Para lecturas simples por ID puede ser innecesario |

### El mismo listado en PostgreSQL y Firestore

En PostgreSQL podés guardar `tasks.assignee_id` como clave foránea y resolver el nombre con un JOIN. Para listar las tareas abiertas de una persona por fecha, el índice se elige en función del filtro y del orden. Miraría el plan con `EXPLAIN` y datos representativos antes de agregar índices.

```sql
SELECT t.id, t.title, u.name
FROM tasks t
JOIN users u ON u.id = t.assignee_id
WHERE t.assignee_id = 7 AND t.status = 'open'
ORDER BY t.created_at DESC, t.id DESC
LIMIT 20;
```

Esta consulta supone un esquema ampliado con usuarios, estado y fechas. En Firestore podrías representar una tarea con el documento `projects/p1/tasks/t42` y campos `title`, `assigneeId`, `status` y `createdAt`. La ruta alterna colección y documento. Si los comentarios crecen sin límite, `projects/p1/tasks/t42/comments/c1` representa un comentario en una subcolección.

```kotlin
val consulta = db.collection("projects").document("p1")
    .collection("tasks")
    .whereEqualTo("assigneeId", "7")
    .whereEqualTo("status", "open")
    .orderBy("createdAt", Query.Direction.DESCENDING)
    .limit(20)

consulta.get().addOnSuccessListener { resultado ->
    val titulos = resultado.documents.mapNotNull { it.getString("title") }
    mostrar(titulos)
}
```

El fragmento supone un cliente Firestore inicializado, permisos de lectura y IDs guardados como texto. Para este filtro y orden puede hacer falta un índice compuesto. Si falta, Firestore devuelve un error con un enlace para crearlo. En producción manejá también el fallo y separá resultado vacío de error. Para leer todos los proyectos de una persona habría que replantear el alcance de la consulta, por ejemplo con un grupo de colecciones y las reglas correspondientes.

Firestore no resuelve el JOIN anterior en esa consulta. Podés leer los usuarios por separado y cachearlos, o guardar `assigneeName` junto a la tarea. Si debe reflejar el nombre actual, necesitás coordinar las actualizaciones. Si debe reflejar el nombre histórico al asignar, esa copia puede ser el dato correcto. La decisión cambia según el significado del campo.

Firestore admite transacciones sobre varios documentos. Para reservar el último cupo, una transacción lee la disponibilidad y escribe solo si todavía hay lugar. Si otra escritura cambia el documento leído, el SDK puede repetir el bloque. Por eso no mandes un email ni modifiques la UI dentro de ese bloque. Las transacciones fallan sin conexión. Un lote de escrituras atómicas sirve cuando ya conocés todas las escrituras y no dependen de una lectura previa.

En MongoDB las escrituras sobre un documento son atómicas. Para este ejemplo se puede mantener la tarea y los datos de creación juntos, con un índice único compuesto por cuenta y clave. La atomicidad individual de cada inserción por sí sola permitiría dos documentos distintos. El índice protege la identidad compartida entre solicitudes.

Si una tarea tiene miles de comentarios que se paginan de manera independiente, incrustarlos todos aumenta el tamaño y la competencia por el documento. Separarlos permite otras consultas a costa de coordinar más lecturas. Elegiría a partir de los patrones de acceso y de las garantías que requieren varias escrituras. Si la tarea, los permisos y una auditoría deben cambiar juntos frecuentemente, el modelo relacional con transacciones puede resultar más simple de mantener.

[Realtime Database](https://firebase.google.com/docs/database) · [Familias NoSQL](https://aws.amazon.com/nosql/) · [Modelo de Firestore](https://firebase.google.com/docs/firestore/data-model) · [Índices](https://firebase.google.com/docs/firestore/query-data/index-overview) · [Transacciones y lotes](https://firebase.google.com/docs/firestore/manage-data/transactions)

## Cómo contarlo en la entrevista

La propuesta pide experiencia práctica con agentes de IA como Claude Code, Cursor o GitHub Copilot. Para preparar un ejemplo real, elegí una tarea acotada y contá qué delegaste, qué revisaste personalmente y qué evidencia te permitió aceptar el cambio. Si todavía no usaste una herramienta en producción, distinguí tu práctica personal de una entrega laboral.

Un ejemplo de uso sería pedirle al agente que agregue el caso de timeout a WireMock sin modificar el código productivo. Revisaría el diff para detectar si aflojó la comparación del JSON o si solo comprobó el estado final. Probaría que el test falle al cambiar deliberadamente la clave del segundo intento en una copia de prueba y que pase al restaurarla. Usaría datos sintéticos y respetaría las reglas del proyecto sobre qué código se puede compartir. Esa revisión muestra qué criterio aportaste vos.

[Uso responsable de agentes de GitHub Copilot](https://docs.github.com/en/copilot/responsible-use/copilot-coding-agent)

### Ensayo en inglés B2+

Para hablar de una herramienta nueva, usá el condicional para explicar cómo la aplicarías. Estas frases presentan el caso como diseño hipotético.

> My background is in Android development with Kotlin and Jetpack Compose. I’m currently learning how to test HTTP integrations with WireMock. I’d use it to simulate a slow response and check whether the app sends the same operation key on retry.
>
> I’d run that test on every pull request. It would tell me whether the client follows the API contract. To verify that two requests can’t create duplicate tasks, I’d also test the backend with concurrent requests and a real test database.
>
> If notifications can be delayed, I’d process them asynchronously. The trade-off is that we need to track pending events and handle duplicate deliveries.

Para precisar el alcance del puesto, una frase útil es *“Could you tell me how the team splits its work between Android, web development and backend services?”* La respuesta te permite distinguir cuánto desarrollo de cada plataforma esperan que hagas personalmente.

## Síntesis para responder en un minuto

> Si vence el tiempo de espera, lo único seguro es que el cliente no recibió la confirmación a tiempo. Antes del primer envío guardaría el contenido de la tarea con un identificador de operación. Durante el envío bloquearía el doble toque. Si pierdo la respuesta, mostraría que falta confirmar y usaría el mismo identificador al reintentar. El servidor tiene que reconocer esa operación incluso si dos solicitudes llegan juntas. Probaría por separado que Android conserva el identificador y que el backend crea una sola tarea.

Cada garantía tiene un alcance concreto. Deshabilitar un botón mejora la interacción mientras la pantalla existe. El servidor sigue expuesto a clientes viejos, reintentos de red y solicitudes concurrentes. A la inversa, aunque el servidor deduplique perfectamente, si el cliente genera un identificador nuevo con cada toque, está pidiendo dos operaciones distintas.
