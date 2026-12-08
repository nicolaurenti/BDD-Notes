# Composición, identidad y recomposición

En una lista de resultados expandís una fila para leer su descripción. Después de reordenar la lista, otra fila aparece expandida. En esa misma pantalla, un encabezado que cambia de posición durante el scroll provoca trabajo en cada frame. El primer fallo se explica por la identidad de los elementos. Para entender el segundo, importa la fase en la que Compose lee el desplazamiento.

## Qué trabajo hace Compose

La **composición** ejecuta los composables para describir qué UI existe y cómo se configura. La **recomposición** actualiza los ámbitos que necesitan volver a ejecutarse. El **layout** mide elementos bajo restricciones y decide su posición. El **dibujo** pinta el resultado. Una lectura de `State` registra una dependencia en el ámbito o fase donde ocurre. Cuando ese valor cambia, Compose puede programar el trabajo que corresponde a la lectura. [Fases de Compose](https://developer.android.com/develop/ui/compose/phases)

Tomá un encabezado cuya posición visual sigue el primer elemento de la lista. La variante que calcula `offsetY` en el cuerpo del composable lee el scroll en composición. Si el cambio solo afecta la posición, podés usar una sobrecarga que lea el valor durante la colocación. Eso evita invalidar la composición por esa lectura concreta.

```kotlin
Box(
    modifier = Modifier.offset {
        val scrollPx = listState.firstVisibleItemScrollOffset
        IntOffset(x = 0, y = -scrollPx / 2)
    },
)
```

La lambda lee píxeles durante layout. El ejemplo ilustra la colocación y supone que el desplazamiento medido alcanza para el efecto visual que querés. Para un encabezado que deba mantener su posición acumulada al cambiar de ítem visible, necesitás otro cálculo o el comportamiento de scroll del componente. Si el scroll decide qué controles existen, esa parte sí debe actualizarse en composición. Para un estado que solo cambia el color de un dibujo personalizado, ubicar la lectura en el bloque de dibujo puede limitar el trabajo a esa fase. [Lecturas de estado por fase](https://developer.android.com/develop/ui/compose/phases#phase-state-reads)

## Identidad y estado recordado

Compose identifica llamadas por su sitio en el código. Cuando el mismo sitio genera varias instancias sin claves explícitas, el orden ayuda a distinguirlas. Si cambia el orden, el estado recordado y los efectos pueden quedar asociados a una posición distinta de la que representa la entidad de dominio. En una lista lazy, asigná una clave única y estable, como el ID de cada resultado. En un bucle de composables que construye hermanos, `key(id)` cumple una función análoga.

```kotlin
LazyColumn {
    items(
        items = results,
        key = { result -> result.id },
    ) { result ->
        var expanded by rememberSaveable { mutableStateOf(false) }
        ResultRow(
            result = result,
            expanded = expanded,
            onToggle = { expanded = !expanded },
        )
    }
}
```

El ID identifica a la fila. `rememberSaveable` guarda el pequeño estado local mediante el mecanismo que provee la lista. Para que el estado guardable de un ítem se restaure, su clave debe ser de un tipo admitido por `Bundle` en Android. Si el estado debe coordinarse entre pantallas, podés subirlo a su propietario y usar el mismo ID para indexarlo. Cuando el requisito es reutilizar composiciones de distintos tipos de filas, `contentType` ayuda a definir qué elementos tienen estructuras compatibles. Cada parámetro resuelve un problema distinto. [Identidad en composición](https://developer.android.com/develop/ui/compose/lifecycle) · [Claves en listas lazy](https://developer.android.com/develop/ui/compose/lists#item-keys)

## Estabilidad y omisión de trabajo

La estabilidad le permite a Compose razonar sobre cómo comparar parámetros y observar cambios. Con *strong skipping*, un composable reiniciable puede ser elegible para omisión aun con parámetros inestables. Para decidir si los parámetros cambiaron, Compose compara los estables por igualdad de valores (`equals`) y los inestables por identidad de instancia (`===`). Esa regla permite omitir ciertas llamadas que llegan desde una recomposición del padre. Una lectura de estado que invalida directamente su ámbito puede seguir requiriendo trabajo.

Mutar una `MutableList` común in situ no genera una notificación del sistema de estado de Compose. Publicá una nueva colección desde el propietario o usá una colección observable cuando el caso requiera mutación. Reservá `@Stable` y `@Immutable` para tipos que cumplen sus contratos, porque el compilador confía en esas garantías. Verificá el impacto antes de cambiar un modelo solo para alterar su estabilidad. [Estabilidad en Compose](https://developer.android.com/develop/ui/compose/performance/stability) · [Strong skipping](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)

## Comprobación y síntesis

Expandí una fila, insertá un resultado antes y reordená la lista. Verificá que siga expandido el resultado con el mismo ID. Para el encabezado, usá Layout Inspector para investigar qué se recompone al hacer scroll y una traza o Macrobenchmark para verificar tiempos de frame en el mismo recorrido. Los conteos muestran trabajo ejecutado. Los tiempos permiten evaluar su costo. En una entrevista, explicá por separado qué identifica a la fila, qué fase se invalida y qué evidencia demuestra que corregiste el fallo.

Fuentes oficiales de Android consultadas el 8 de diciembre de 2026. Código ilustrativo.
