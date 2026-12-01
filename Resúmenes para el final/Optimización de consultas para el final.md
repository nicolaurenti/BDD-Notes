---
tags:
  - tp7
---

# Optimización de consultas para el final

## Elegir y justificar un índice

Leé los filtros, las columnas de unión y el `ORDER BY`. Revisá qué índices ya existen y qué fracción de filas esperás recuperar. Un índice suele rendir mejor cuando evita leer muchas páginas. Si la tabla es chica o la consulta recupera gran parte de ella, un escaneo secuencial puede costar menos. Considerá también la frecuencia de la consulta y el mantenimiento del índice en las escrituras.

| Predicado o necesidad | Qué conviene evaluar |
| --- | --- |
| Igualdad, rango, `BETWEEN` u ordenamiento compatible | **B-tree**. Mantiene las claves ordenadas y permite recorrer un intervalo. |
| Igualdad exacta | **Hash** es una opción conceptual. B-tree también admite igualdad. PostgreSQL 16 admite una sola columna clave en un índice hash. |
| `LIKE 'An%'` o `LIKE '%Maria'` | El prefijo fijo puede aprovechar un B-tree con la configuración de ordenamiento adecuada. El sufijo carece de un prefijo que delimite el recorrido. |
| Función aplicada a una columna | Probá expresar la condición como un rango sobre la columna, si la reescritura conserva sus límites. Por ejemplo, para todo 2024, usá `fecha >= DATE '2024-01-01' AND fecha < DATE '2025-01-01'`. |
| Pocos valores distintos | Si el motor ofrece **índices bitmap**, consideralos para datos poco actualizados y filtros que se combinan. En PostgreSQL, un `Bitmap Index Scan` es una operación del plan que construye un mapa de ubicaciones a partir de índices existentes. |

En un **B-tree compuesto**, las igualdades del prefijo y el primer rango siguiente delimitan el tramo que se recorre. Con `(id_distribuidor, fecha_entrega)`, una igualdad por distribuidor seguida de un rango de fechas aprovecha ambas columnas para acotar la búsqueda. Un filtro por fecha sola tiene un acceso más directo con `fecha_entrega` al comienzo. Aplicá la misma lógica al comparar el orden de las columnas de una PK compuesta en el TP7.

**Caso del 5/12/2024.** La cátedra eligió `Venta(Fecha_Venta, Cantidad_vendida)` para las ventas del último año superiores a 1000 kg. En un recorrido de ese B-tree, la fecha delimita el tramo. La cantidad puede comprobarse en el índice antes de acceder a las filas de `Venta` que se necesitan para el resto de la consulta. Con dos rangos, la segunda columna ayuda a filtrar dentro del tramo. Su conveniencia real depende de cuántas filas pasan cada filtro.

Para una consulta **index-only**, el índice debe contener todos los valores que esa tabla aporta al plan. En PostgreSQL, el motor además debe comprobar la visibilidad de cada fila y puede necesitar visitar la tabla. Para justificar un índice adicional sobre una FK, explicá qué búsqueda concreta acelera y comprobá si un índice compuesto existente ya empieza por esas columnas.

## Reescribir conservando el resultado

- **Existencia.** Si pedís una fila por entidad que tenga alguna coincidencia, `EXISTS` expresa esa condición sin multiplicar la fila por cada coincidencia. Si la salida necesita los datos de cada coincidencia, mantené el ensamble. Justificá `DISTINCT` según la granularidad que pide el enunciado.
- **Ensamble redundante.** Revisá si la tabla aporta columnas, filtros o cambios en la cantidad de filas. Un `INNER JOIN` de una FK obligatoria hacia una clave única puede quitarse si la FK garantiza una coincidencia y la tabla referenciada solo se usaba para comprobarla. Si la FK admite `NULL`, revisá qué filas perdería el ensamble original.
- **Ausencia y universalidad.** Un `NULL` en la subconsulta de `NOT IN` puede producir `UNKNOWN` para un valor sin coincidencias. `NOT EXISTS` comprueba si falta una coincidencia para la fila exterior. Para «reservados por todos los contactos», buscá que **no exista un contacto sin reserva** para el tipo de espacio. Si usás `EXCEPT`, el conjunto de la izquierda es el de contactos requeridos y el de la derecha es el de contactos que reservaron ese tipo.
- **Agrupación.** Agrupá por la clave de la entidad que debe salir y contá al nivel pedido. En un `LEFT JOIN`, agrupar por el identificador del lado derecho junta en un grupo `NULL` las filas sin coincidencia. `COUNT(*)` cuenta esas filas extendidas. `COUNT(d.clave)`, con una clave no nula de la tabla derecha, cuenta solo coincidencias.

## Del SQL al plan

**Árbol canónico.** Colocá las tablas en las hojas, el producto cartesiano arriba, la selección `σ` para las condiciones y la proyección `π` para las columnas de salida. Para optimizarlo, convertí producto más condición de unión en ensamble. Bajá cada filtro que dependa de una sola tabla a su rama y proyectá temprano, conservando las columnas necesarias para unir, filtrar y devolver el resultado. En SQL, respetá la multiplicidad y el efecto de los ensambles externos antes de mover operaciones.

**Ejemplo.** Para listar empleados investigadores que trabajan en ROBOTICS, el filtro de cargo va a la rama de `EMPLEADO` y el de nombre de proyecto a la de `PROYECTO`. La tabla `TRABAJA_EN` conecta ambas ramas. Evaluá qué orden de ensambles reduce más las filas intermedias.

**Plan físico.** El optimizador compara órdenes de ensamble, métodos de acceso y algoritmos. Usa cantidad de filas y páginas, valores distintos, frecuencias, nulos e índices disponibles para estimar cardinalidades y costos. Un `Nested Loop` con búsqueda indexada puede convenir si el lado externo devuelve pocas filas. Un `Hash Join` puede convenir en un ensamble por igualdad con entradas grandes. Un `Merge Join` aprovecha entradas ordenadas por las claves de unión. El plan elegido depende del costo estimado de las alternativas consideradas.

## Leer y comparar planes

`EXPLAIN` muestra el plan y sus estimaciones. `EXPLAIN ANALYZE` ejecuta la consulta y agrega filas, tiempos y repeticiones observadas. Leé el árbol desde los escaneos hacia arriba. Identificá qué condición guía el acceso (`Index Cond`), qué condición filtra después (`Filter`) y cuántas filas llegan al ensamble o agrupamiento. Los costos estimados usan unidades del planificador. Los tiempos de ejecución se muestran en milisegundos.

Para comparar dos versiones, verificá primero que sean equivalentes y usá los mismos datos. Si un nodo tiene varios `loops`, sus filas y tiempos reales se informan como promedios por ejecución. Una diferencia grande entre filas estimadas y reales ayuda a explicar por qué el optimizador pudo elegir ese plan.

## Consignas para practicar

- **Índices.** 05/12/2024, ejercicios 5 y 6. TP7, ejercicios 3.b y 5.
- **SQL y equivalencia.** 27/04/2023, ejercicio 1. Septiembre de 2023, ejercicio 5. TP7, ejercicios 2 a 4.
- **Optimizador y árbol.** 23/11/2023, ejercicio 6.c. 09/08/2018, ejercicio 5. Filmina *Procesamiento y Optimización de Consultas*, pp. 6–19.

[Índices multicolumna](https://www.postgresql.org/docs/16/indexes-multicolumn.html) · [Tipos de índices](https://www.postgresql.org/docs/16/indexes-types.html) · [Lectura de planes](https://www.postgresql.org/docs/16/using-explain.html)
