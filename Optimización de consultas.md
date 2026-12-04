---
tags:
  - tp7
---

# Optimización de consultas

Optimizar una consulta consiste en obtener el mismo resultado con menos trabajo. Una **reescritura SQL** puede reducir las filas o columnas que llegan a las operaciones más costosas. Un **índice** le da al optimizador otra forma de localizar filas. La elección final depende del costo estimado de leer páginas, hacer ensambles, agrupar y ordenar.

## De la consulta al plan

Primero determiná la **granularidad del resultado**. Si el enunciado pide un tipo de espacio por fila, la tabla `tipo_espacio` ya ofrece una fila por tipo. Si partís de `reserva_espacio`, el mismo tipo aparece en varios detalles y tenés que controlar los duplicados. Para comprobar una coincidencia, `EXISTS` mantiene la granularidad de la consulta exterior.

En el **árbol canónico**, las tablas aparecen en las hojas, el producto cartesiano las combina y luego se aplican la selección (filtros) y la proyección (columnas). Una regla de optimización transforma el producto seguido de una condición de unión en un ensamble. Otra baja los filtros y conserva solo las columnas necesarias para producir el resultado. Antes de reescribir, comprobá que se preserven las filas, los duplicados y el tratamiento de `NULL`, especialmente con ensambles externos.

El **plan físico** define cómo se accede a las tablas y cómo se realizan los ensambles. Un `Nested Loop` puede rendir bien si la entrada externa trae pocas filas y hay un índice para buscar cada coincidencia. Un `Hash Join` sirve para ensambles por igualdad. Un `Merge Join` recorre las entradas en orden de sus claves. El optimizador compara estas opciones usando estadísticas y costos estimados.

## Índices

Un **índice** organiza los valores de una o más columnas y permite localizar las filas que coinciden con una condición. Tiene un costo de almacenamiento y mantenimiento en las escrituras. Para decidir si conviene, importa la **selectividad del predicado**, es decir, qué fracción de filas satisface la condición. Cuando casi todas coinciden, un recorrido secuencial puede costar menos que muchas búsquedas por índice.

| Búsqueda | Índice o método que conviene evaluar |
| --- | --- |
| Igualdad (`=`), rango (`<`, `>=`, `BETWEEN`) u orden compatible | **B-tree**. Mantiene las claves ordenadas y permite ubicar un valor o recorrer un intervalo. En las filminas se estudia la familia de árboles B+. |
| Igualdad sobre una sola columna | **Hash** también es una alternativa en PostgreSQL. B-tree admite igualdad y permite además búsquedas por rango. |
| Varias condiciones con índices separados | PostgreSQL puede combinar sus resultados con un **bitmap** de ubicaciones, según el costo estimado. En el plan, `Bitmap Index Scan` puede aparecer sobre un B-tree existente. |
| Orden por un agregado, como `ORDER BY COUNT(*) DESC` | Los índices de las tablas base pueden ayudar a recuperar las filas de entrada. El orden del ranking se determina después del conteo. |

### Índices simples, compuestos y claves existentes

Un índice **simple** usa una columna. Uno **compuesto** ordena primero por la primera columna y, dentro de cada valor, por las siguientes. Por ejemplo, `reserva(nro_doc, tipo_doc, fecha_desde)` permite localizar las reservas de un contacto por igualdad en los dos primeros campos y acotar luego un rango de fechas. Para buscar únicamente por fecha, `fecha_desde` debe liderar la clave si se quiere localizar directamente ese intervalo.

En PostgreSQL, una **PK** o una restricción **UNIQUE** crea su índice de soporte. Del lado que declara una **FK**, PostgreSQL no crea automáticamente un índice para esas columnas. Antes de proponer uno, revisá los índices existentes y su orden. Si ya hay un B-tree sobre `(a, b, c)`, un índice nuevo sobre `(a)` suele repetir un camino de acceso. Una búsqueda solo por `b` tiene un acceso más directo con `b` al comienzo.

### Cómo justificar un índice en el final

1. Marcá las columnas usadas en filtros, ensambles y ordenamientos.
2. Anotá qué búsquedas cubren las PK **en el orden exacto de sus columnas**.
3. Proponé un índice adicional para una búsqueda concreta. Explicá qué condición permite ubicar las filas, en qué orden van las columnas y por qué conviene ese orden.
4. Indicá cuándo se espera que ayude. Una búsqueda por un valor o intervalo pequeño suele evitar más lecturas que un filtro que recupera casi toda la tabla.

## Aplicación al final del 27/04/2023

En el ejercicio 1, el inciso **a** pide tipos de espacio reservados por todos los contactos. El **b** pide los diez espacios más reservados en el último año. El punto 2 pide proponer índices adicionales a los de las claves primarias y justificar su utilidad para esas consultas.

| Consulta | Índice adicional candidato | Justificación |
| --- | --- | --- |
| **1.a.** Tipos reservados por todos | `reserva (nro_doc, tipo_doc)` | Permite buscar las reservas del contacto por su clave completa. La PK de `reserva` empieza por `nro_reserva`. Para la búsqueda de un **tipo y una reserva**, ya sirve la PK de `reserva_espacio (tipo_esp, nro_reserva, id_esp)`. |
| **1.b.** Top 10 del último año | `reserva (fecha_desde)` | Puede acotar el intervalo si se filtra directamente sobre `fecha_desde` y el período representa una parte acotada de la tabla. |
| **1.b.** Ensamble de las reservas del período con sus detalles | `reserva_espacio (nro_reserva)` | Si el plan localiza primero las reservas del período, puede buscar los detalles de cada una por `nro_reserva`. La PK del detalle empieza por `tipo_esp`, un dato que esa búsqueda todavía no tiene. |

Para **1.b**, expresá «último año» como un rango sobre `fecha_desde` si la interpretación son los últimos 12 meses. `EXTRACT(YEAR FROM fecha_desde) = EXTRACT(YEAR FROM CURRENT_DATE)` selecciona el año calendario actual y aplica una función a la columna. El rango directo permite considerar el B-tree sobre la fecha. El conteo se agrupa por **`(tipo_esp, id_esp)`**, la identidad completa del espacio, y el límite se aplica después de ordenar los grupos por cantidad.

Los índices de la tabla son propuestas para esas formas de escribir las consultas. Si el último año abarca gran parte de las reservas, el optimizador puede preferir un recorrido secuencial y un ensamble por hash.

## Comprobar el plan en PostgreSQL

`EXPLAIN` muestra el plan estimado. `EXPLAIN (ANALYZE, BUFFERS)` ejecuta la consulta y agrega tiempos, filas reales, repeticiones y actividad de búferes. Al comparar antes y después con los mismos datos, mirá **`Index Cond`** para saber qué condición guía el acceso y **`Filter`** para ver qué condición se evalúa sobre las filas ya recuperadas. Compará también las filas que llegan al agrupamiento y los búferes leídos.

Fuentes de estudio. TP7 y filmina de la cátedra *Procesamiento y Optimización de Consultas*. [Final del 27/04/2023](https://moodle.exa.unicen.edu.ar/mod/quiz/review.php?attempt=86248&cmid=58696) · [Tipos de índices](https://www.postgresql.org/docs/16/indexes-types.html) · [Índices compuestos](https://www.postgresql.org/docs/16/indexes-multicolumn.html) · [Lectura de planes](https://www.postgresql.org/docs/16/using-explain.html)
