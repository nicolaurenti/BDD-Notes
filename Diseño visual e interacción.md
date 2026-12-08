# Diseño visual e interacción

Imaginá una pantalla de tareas que se ve bien con datos de prueba. En uso real, alguien busca «facturas», no encuentra coincidencias y ve una lista en blanco. Más tarde actualiza una lista que ya tenía contenido y, como falla la conexión, pierde lo que estaba leyendo. En ambos casos la pantalla dejó de comunicar qué pasó y qué puede hacer la persona. Diseñar la UI implica resolver tanto cómo se lee la pantalla como cómo responde durante toda la tarea.

## Jerarquía visual

La jerarquía visual determina en qué orden se perciben los elementos. Se construye con posición, tamaño, peso tipográfico, color y espacio. Definí primero qué necesita identificar la persona y qué acción le permite avanzar en ese momento. En una lista de tareas, el encabezado ubica, el campo permite buscar y cada fila destaca el título de la tarea sobre sus metadatos. Si la búsqueda queda vacía porque hay filtros activos, «Quitar filtros» pasa a ser la acción más útil. La prioridad puede cambiar con el estado de la pantalla. [Estructura y composición de contenido](https://developer.android.com/design/ui/mobile/guides/layout-and-content/content-structure)

## Tipografía, espaciado y contraste

**Tipografía.** Elegí estilos por función. En Material 3, `MaterialTheme.typography` ofrece roles como `title`, `body` y `label`. Podés usar un `titleMedium` para el nombre de la tarea y un `bodyMedium` para su fecha o descripción. Revisá el resultado con texto ampliado y títulos largos. Si el nombre es imprescindible para distinguir dos tareas, permití que ocupe más de una línea y verificá que la fila siga siendo usable. Usá `sp` para tamaños de texto y `dp` para dimensiones de layout. [Tipografía en Material 3 para Compose](https://developer.android.com/develop/ui/compose/designsystems/material3#typography) · [Unidades de diseño en Android](https://developer.android.com/design/ui/mobile/guides/layout-and-content/grids-and-units)

**Espaciado y alineación.** La proximidad comunica relación. Acercá el título a su fecha y dejá más separación entre grupos. Alineá las filas de forma consistente para que sea fácil recorrerlas con la vista. Como valores ilustrativos, podrías usar 4 dp entre título y fecha y 16 dp entre secciones. Revisá esos valores con contenido real y reutilizá la escala de espaciado del proyecto. [Estructura y composición de contenido](https://developer.android.com/design/ui/mobile/guides/layout-and-content/content-structure)

**Color y contraste.** Usá los roles del tema según su función. En Material 3, pares como `primary` y `onPrimary` expresan qué color usar para un fondo y cuál para su contenido. Medí el contraste del par que efectivamente aparece en la pantalla. Como referencia, apuntá a **4,5:1 para texto normal** y **3:1 para elementos gráficos necesarios para identificar controles o estados**. Verificalo en tema claro y oscuro. Si un campo tiene un error, acompañá el color con un mensaje concreto, por ejemplo «Ingresá una fecha posterior a hoy». [Color en Android](https://developer.android.com/design/ui/mobile/guides/styles/color) · [Accesibilidad visual](https://developer.android.com/design/ui/mobile/guides/foundations/accessibility#design_for_vision)

## Interacción y feedback

Una interacción clara permite reconocer qué se puede hacer, activar la acción y enterarse del resultado. Elegí etiquetas que anticipen el efecto, como «Guardar tarea» o «Quitar filtros». Cuando guardar tarda, mostrá que la operación está en curso y evitá envíos duplicados. Si falla, conservá lo ingresado y explicá cómo seguir. Si tiene éxito, la tarea actualizada puede ser confirmación suficiente cuando queda a la vista. Una snackbar sirve para feedback breve cuando el contexto ya resulta claro, por ejemplo «Tarea archivada» con «Deshacer» si la operación es reversible. Para controles táctiles, comprobá que el área interactiva alcance **48 × 48 dp**, aunque el ícono visible sea más pequeño. [Accesibilidad en Android](https://developer.android.com/design/ui/mobile/guides/foundations/accessibility) · [Snackbar en Compose](https://developer.android.com/develop/ui/compose/components/snackbar)

## Los estados de una lista de tareas

La misma búsqueda necesita respuestas distintas según lo que ya sabe la pantalla y la acción que queda disponible.

| Situación | Qué mostrar y por qué |
| --- | --- |
| **Carga inicial** | Conservá el encabezado y mostrá un indicador en el área de resultados. Si desconocés cuánto falta, usá progreso indeterminado. Mostrá un porcentaje cuando puedas calcular el avance. |
| **Todavía no hay tareas** | «Todavía no tenés tareas», con «Crear tarea» si la persona tiene permiso. El mensaje explica el estado y la acción permite avanzar. |
| **La búsqueda no tuvo coincidencias** | «No encontramos tareas para “facturas”». Conservá la consulta para que se pueda editar. Ofrecé «Quitar filtros» si hay filtros activos. |
| **Error al cargar por primera vez** | Mostrá en la zona de resultados «No pudimos cargar las tareas» y ofrecé «Reintentar». Así la recuperación queda visible donde se esperaba el contenido. |
| **Error al actualizar contenido que sigue siendo útil** | Conservá la lista y la posición de lectura. Mostrá «No pudimos actualizar» y ofrecé reintentar. Si la vigencia de los datos afecta lo que la persona puede decidir, indicá cuándo se actualizaron por última vez o ajustá las acciones que requieren datos actuales. |

Material distingue entre progreso determinado e indeterminado. La elección de conservar datos, mantener un aviso visible o ajustar las acciones depende de cuánto importa la frescura del contenido para esa tarea. [Indicadores de progreso en Compose](https://developer.android.com/develop/ui/compose/components/progress)

## Cómo revisarlo en una pantalla real

Recorré el flujo completo en el dispositivo o emulador: abrir la lista, buscar un término sin coincidencias, corregirlo y forzar un error durante una actualización. Comprobá que podés identificar la acción principal en cada estado, que el reintento conserva la consulta y que la lista sigue disponible cuando el contenido previo es válido. Repetí con tamaño de fuente ampliado, tema oscuro y pantalla angosta. Fijate especialmente si las etiquetas siguen enteras, los mensajes conservan contraste y los controles cercanos se pueden tocar con precisión.

La jerarquía visual ayuda a encontrar lo importante. El diseño de interacción define qué respuesta recibe la persona y cómo puede continuar. En una búsqueda, ambos se encuentran cuando cada estado deja claro qué pasó y mantiene disponible la información necesaria para el siguiente paso.

Documentación oficial de Android consultada el 8 de diciembre de 2026.
