# Modelado y propiedad del estado

Una búsqueda paginada muestra veinte resultados. Al pedir la siguiente página, falla la red. Si el estado se reduce a `Loading`, `Success` y `Error`, es fácil reemplazar toda la lista por un error y perder la posición de lectura. El problema está en el modelo: la lista ya tiene contenido y lo que falló fue una operación sobre ese contenido. Una buena representación permite expresar ambas cosas a la vez.

## Qué representa el estado

El `UiState` describe lo que la pantalla necesita para mostrarse y habilitar acciones en un momento dado. Para una búsqueda conviene distinguir la consulta y los filtros de los resultados y su carga. La **carga inicial** responde a si podemos mostrar una primera página. La **actualización** refresca contenido existente. La **carga adicional** amplía la lista. Las tres pueden tener políticas de error distintas.

| Situación | Qué representa el estado | Qué hace la pantalla |
| --- | --- | --- |
| Primera consulta, sin resultados previos | Carga inicial en curso | Muestra progreso en el área principal |
| La consulta termina con éxito y sin coincidencias | Resultado vacío para esa consulta | Conserva el texto y los filtros para que se puedan editar |
| Una actualización falla con resultados de la misma consulta | Contenido disponible y error de actualización | Conserva la lista y permite reintentar |
| Falla la página siguiente | Contenido actual y error de carga adicional | Muestra el reintento al pie de la lista |
| Se cambia la consulta | Nuevo conjunto de parámetros de búsqueda | Muestra resultados de la nueva consulta cuando llegan |

Si usás Paging 3, distinguí `refresh` de `append` a través de `LazyPagingItems.loadState`. Podés conservar el estado de consulta y filtros en el `ViewModel` y mantener el estado de carga de Paging asociado a los datos paginados. Duplicar `loadState` en un segundo modelo introduce dos lugares que pueden dar respuestas distintas sobre una misma carga. Para una consulta nueva, decidí explícitamente qué mostrar mientras carga. Si conservás resultados de una consulta anterior, identificá a qué consulta pertenecen. [Estados de carga de Paging](https://developer.android.com/topic/libraries/architecture/paging/load-state)

## Quién debe poseer cada valor

- **Componente.** Un valor que solo coordina presentación local, como si un menú de filtros está abierto, puede vivir cerca del composable. Si una barra de acciones necesita cerrarlo desde afuera, subí ese estado hasta el ancestro que coordina a ambos.
- **Pantalla.** La consulta y los filtros afectan la lista y la lógica de búsqueda. El `ViewModel` asociado al destino puede recibir las acciones, aplicar reglas y exponer el estado. Un objeto de estado de UI también puede coordinar lógica puramente visual, como controlar el desplazamiento de una lista desde varios componentes.
- **Datos.** Si hay un repositorio como fuente de resultados, el `ViewModel` deriva lo que la pantalla necesita. Los datos persistentes, como una tarea guardada, se modifican a través de la capa que los posee.

*State hoisting* consiste en mover un valor al llamador que lo necesita para coordinar el comportamiento. En el flujo unidireccional, los datos bajan y las acciones suben. El campo recibe `query` y comunica `onQueryChange`. La pantalla puede mostrar el campo con cualquier valor en una prueba o una preview, y tiene un punto claro para observar los cambios. Los valores que siempre cambian juntos, como los filtros aplicados al iniciar una consulta, deberían actualizarse juntos. [Propiedad del estado](https://developer.android.com/develop/ui/compose/state-hoisting) · [Arquitectura de la capa de UI](https://developer.android.com/topic/architecture/ui-layer)

```kotlin
@Composable
fun SearchRoute(viewModel: SearchViewModel) {
    val filters by viewModel.filters.collectAsStateWithLifecycle()

    SearchScreen(
        filters = filters,
        onQueryChange = viewModel::changeQuery,
        onCategoryChange = viewModel::changeCategory,
    )
}
```

El fragmento ilustra el contrato. `SearchScreen` recibe valores y emite acciones. `collectAsStateWithLifecycle` adapta el `StateFlow` a estado de Compose y controla la recolección según el ciclo de vida. Parar esa recolección no implica cancelar cualquier corrutina separada del `ViewModel`. La política de trabajo propio y la de un flujo compartido se configuran según su vida útil. [Estado en Compose](https://developer.android.com/develop/ui/compose/state)

## Comprobación y síntesis

Para verificar el modelo, hacé que la primera página funcione y que falle la segunda. La lista y su posición deben seguir disponibles, y el reintento debe corresponder a la página que falló. Cambiá después la consulta y comprobá que una respuesta vieja no se presente como resultado de la nueva. En una entrevista Senior, explicá qué estado pertenece a cada operación y quién es responsable de mantenerlo consistente.

Fuentes oficiales de Android consultadas el 8 de diciembre de 2026. Código ilustrativo.
