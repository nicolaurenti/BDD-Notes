---
tags:
  - tp7
---

# Optimización de consultas

Optimizar una consulta consiste en obtener el mismo resultado con menos trabajo. Una **reescritura SQL** puede reducir las filas o columnas que llegan a las operaciones más costosas. Un **índice** le da al optimizador otra forma de localizar filas. La elección final depende del costo estimado de leer páginas, hacer ensambles, agrupar y ordenar.

## Conceptos importantes

- [[B-Tree]] para igualdad, rangos y recorrido ordenado.
- [[Hash]] para búsquedas por igualdad.
- [[Índices bitmap]] para combinar filtros en cargas principalmente de lectura.

## Qué se pidió en finales

| Final | Qué había que producir |
| --- | --- |
| **27/04/2023, ej. 1** | Escribir dos consultas optimizadas. A partir de los índices de las PK, proponer índices adicionales y justificar qué búsquedas agilizarían. |
| **05/12/2024, ejs. 5 y 6** | Elegir y justificar un índice compuesto para ventas del último año superiores a 1000 kg y razonar sobre la estructura de índice, con B-tree y hash entre las alternativas. |
| **09/08/2018, ej. 5** | Construir el árbol canónico, aplicar heurísticas y explicar qué estadísticas ayudan a elegir el plan. |
| **23/11/2023, ej. 6.c** | Explicar cómo puede actuar el optimizador sobre una consulta con varios ensambles. |

Si la consigna dice **«indique y justifique»**, escribí la tabla, las columnas en orden, el tipo de índice y el predicado que aprovecha. Si dice **«implemente»**, agregá `CREATE INDEX`. Para una pregunta de **árbol y heurísticas**, mostrá qué operaciones movés y por qué. En el TP7, la comprobación en PostgreSQL se practica con `EXPLAIN`.

## De la consulta al plan

Primero determiná la **granularidad del resultado**. Si el enunciado pide un tipo de espacio por fila, la tabla `tipo_espacio` ya ofrece una fila por tipo. Si partís de `reserva_espacio`, el mismo tipo aparece en varios detalles y tenés que controlar los duplicados. Para comprobar una coincidencia, `EXISTS` mantiene la granularidad de la consulta exterior.

En el **árbol canónico**, las tablas aparecen en las hojas, el producto cartesiano las combina y luego se aplican la selección (filtros) y la proyección (columnas). Una regla de optimización transforma el producto seguido de una condición de unión en un ensamble. Otra baja los filtros y conserva solo las columnas necesarias para producir el resultado. Antes de reescribir, comprobá que se preserven las filas, los duplicados y el tratamiento de `NULL`, especialmente con ensambles externos.

El **plan físico** define cómo se accede a las tablas y cómo se realizan los ensambles. Un `Nested Loop` puede rendir bien si la entrada externa trae pocas filas y hay un índice para buscar cada coincidencia. Un `Hash Join` sirve para ensambles por igualdad. Un `Merge Join` recorre las entradas en orden de sus claves. El optimizador compara estas opciones usando estadísticas y costos estimados.

### Ejemplo de reescritura del árbol

Para «espacios más reservados», el árbol canónico combina `reserva` con `reserva_espacio`, filtra por coincidencia de `nro_reserva` y por fecha, y después agrupa, ordena y limita. La reescritura aplica el filtro por fecha solo sobre `reserva` y convierte el producto más la igualdad en un ensamble. El árbol resultante, con la salida arriba, queda así:

```text
Limitar a 10
└── Ordenar por cantidad descendente
    └── Agrupar y contar por (tipo_esp, id_esp)
        └── Ensamblar por nro_reserva
            ├── RESERVA filtrada por fecha_desde, aporta nro_reserva
            └── RESERVA_ESPACIO, aporta nro_reserva, tipo_esp e id_esp
```

El árbol muestra el **orden lógico** y las columnas necesarias. Para el acceso físico, el optimizador puede empezar por el intervalo en `reserva` e ir a los detalles por índice, o recorrer ambas tablas y unirlas por hash. La cantidad estimada de reservas del período y de detalles por reserva ayuda a decidir entre esas opciones.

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

### Qué ocurre al buscar en B-tree y en hash

En el **B-tree**, las páginas internas guían la búsqueda por valores ordenados hasta las hojas. Para una igualdad se baja hasta el valor buscado. Para un rango se baja hasta el primer valor que cumple y se recorren las entradas en orden hasta salir del intervalo. Esto explica por qué un mismo B-tree puede servir para igualdad, rangos y ciertos `ORDER BY`. Un índice **hash** calcula un código para la clave y lo usa para localizar una cubeta. Como la cubeta se elige por el código, ese acceso sirve para igualdad y no da un recorrido ordenado por el valor de la clave.

**Igualdades y rangos en un índice compuesto.** Con `(nro_doc, tipo_doc, fecha_desde)`, un filtro de igualdad por las dos columnas de documento encuentra un bloque contiguo de reservas de un contacto. Dentro de ese bloque, el rango por fecha recorre solo el tramo necesario. Con `(fecha_desde, nro_doc, tipo_doc)`, el rango de fechas abarca reservas de varios contactos. Los documentos pueden ayudar a filtrar dentro del tramo, pero el orden del índice ya no agrupa primero todas las reservas de un mismo contacto.

**Dos rangos.** En el final del 05/12/2024 se trabajó con `venta (fecha_venta, cantidad_vendida)` para ventas del último año de más de 1000 kg. El B-tree acota primero por fecha. Dentro del intervalo, la cantidad se puede comprobar con la entrada del índice, aunque el umbral de kilos no recorte el recorrido de la misma manera que el rango de fechas. La justificación depende de la selectividad de cada filtro. Si la consigna aporta estadísticas, usalas para fundamentar el orden.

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

### Implementar los índices del ejemplo

```sql
CREATE INDEX idx_reserva_contacto
    ON public.reserva USING btree (nro_doc, tipo_doc);

CREATE INDEX idx_reserva_fecha_desde
    ON public.reserva USING btree (fecha_desde);

CREATE INDEX idx_reserva_espacio_nro_reserva
    ON public.reserva_espacio USING btree (nro_reserva);
```

El primero apoya la búsqueda por contacto del **1.a**. Los otros dos apoyan dos pasos del **1.b**: localizar las reservas del período y encontrar los detalles correspondientes por `nro_reserva`. `USING btree` explicita el método predeterminado de PostgreSQL. Si el rango se busca sobre `fecha_desde`, usar un índice hash para esa columna impediría aprovechar ese acceso por intervalo.

Para revisar qué índices hay antes de ejecutar el DDL en la base de práctica:

```sql
SELECT current_database(), current_schema();

SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename IN ('reserva', 'reserva_espacio')
ORDER BY tablename, indexname;
```

## Comprobar el plan en PostgreSQL

`EXPLAIN` muestra el plan estimado. `EXPLAIN (ANALYZE, BUFFERS)` ejecuta la consulta y agrega tiempos, filas reales, repeticiones y actividad de búferes. Al comparar antes y después con los mismos datos, mirá **`Index Cond`** para saber qué condición guía el acceso y **`Filter`** para ver qué condición se evalúa sobre las filas ya recuperadas. Compará también las filas que llegan al agrupamiento y los búferes leídos.

### Prueba de principio a fin

En `final_2023_04_27.public`, practicá dentro de una transacción. Ejecutá `BEGIN`, corré el plan de abajo, ejecutá los dos `CREATE INDEX` del inciso **1.b** y repetí el mismo plan. Al terminar, ejecutá `ROLLBACK` para revertir los índices de prueba. Para comparar con más datos, podés comenzar con la carga de `FinalBases/final_2023_04_27/volumen_indices.sql` y colocar los dos planes y los `CREATE INDEX` antes del `ROLLBACK` del archivo.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT re.tipo_esp, re.id_esp, COUNT(*) AS cantidad
FROM public.reserva r
JOIN public.reserva_espacio re ON re.nro_reserva = r.nro_reserva
WHERE r.fecha_desde >= CURRENT_DATE - INTERVAL '1 year'
  AND r.fecha_desde <= CURRENT_DATE
GROUP BY re.tipo_esp, re.id_esp
ORDER BY cantidad DESC, re.tipo_esp, re.id_esp
LIMIT 10;
```

1. **Acceso a `reserva`.** Si aparece `Index Scan` o `Bitmap Index Scan`, buscá la fecha en `Index Cond`. En un `Seq Scan`, el predicado de fecha puede aparecer como `Filter` aplicado durante el recorrido.
2. **Acceso a los detalles.** Si aparece un `Nested Loop` con búsqueda indexada por `nro_reserva`, mirá su `loops`. En el nodo interno, `actual rows` es un promedio por ejecución. Un `Hash Join` puede seguir siendo conveniente si hay muchas reservas en el período.
3. **Agrupamiento y ranking.** Identificá dónde se cuentan las reservas por espacio y dónde se ordena por ese conteo. Los índices ayudan con el acceso a las filas. El conteo y el ranking siguen siendo operaciones del plan.
4. **Comparación.** Mirá filas reales y descartadas, páginas encontradas en búfer (`shared hit`) y páginas que PostgreSQL tuvo que leer (`shared read`). El segundo pase puede encontrar más páginas en caché. Compará también la forma del plan y las filas examinadas. Si con un año ambos planes son parecidos, repetí el experimento con un intervalo más corto en **ambas** ejecuciones y explicá la diferencia de selectividad.

### Resultado observado con 40.000 reservas adicionales

En una instancia aislada de PostgreSQL 16, la carga de práctica tenía 40.036 reservas y 40.121 detalles. Se obtuvo este resultado:

| Período | Antes de crear los índices | Después de crear los índices |
| --- | --- | --- |
| Último año, **8.431 reservas** | Escaneos secuenciales y `Hash Join`. | `Bitmap Index Scan` por `fecha_desde`. Se mantuvo el `Hash Join` y el escaneo secuencial de los detalles. |
| Últimos siete días, **183 reservas** | Escaneos secuenciales y `Hash Join`. | `Bitmap Index Scan` por fecha y `Nested Loop`. El `Index Scan` de detalles por `nro_reserva` se ejecutó 183 veces. |

Así se justifica el índice de detalles en el escenario más selectivo. Al recibir pocas reservas, el motor pudo buscar sus detalles uno por uno. Con el año completo, prefirió recorrer los detalles y hacer un ensamble por hash. Los dos resultados dependen de la distribución de la carga y las estadísticas.

Fuentes de estudio. TP7 y filmina de la cátedra *Procesamiento y Optimización de Consultas*. [Final del 27/04/2023](https://moodle.exa.unicen.edu.ar/mod/quiz/review.php?attempt=86248&cmid=58696) · [Tipos de índices](https://www.postgresql.org/docs/16/indexes-types.html) · [Índices compuestos](https://www.postgresql.org/docs/16/indexes-multicolumn.html) · [Lectura de planes](https://www.postgresql.org/docs/16/using-explain.html)
