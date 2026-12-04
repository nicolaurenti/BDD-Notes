---
tags:
  - tp7
---

# Índices bitmap

Un **índice bitmap persistente** representa las filas que tienen cada valor mediante mapas de bits. En el modelo conceptual, cada posición representa una fila y un **1** indica que esa fila cumple la condición. La implementación del motor puede comprimir esos mapas.

## Cómo combina condiciones

Supongamos seis contactos. Las posiciones se leen de izquierda a derecha y representan siempre a los mismos seis contactos.

```text
Posición                 1 2 3 4 5 6
tipo_doc = 'DNI'         1 0 1 0 1 0
zona = 'Centro'          1 1 0 0 1 0
AND                      1 0 0 0 1 0
OR                       1 1 1 0 1 0
```

Con **AND** quedan los contactos **1 y 5**, que cumplen ambos filtros. Con **OR** quedan **1, 2, 3 y 5**, que cumplen por lo menos uno.

## Cuándo elegirlo en el TP7

En el **ejercicio 5 del TP7**, el tipo de distribuidor, por ejemplo nacional o internacional, tiene pocos valores distintos. Es un candidato para bitmap si el motor lo ofrece, la tabla es grande, se combinan filtros con frecuencia y predominan las lecturas. Tener pocos valores distintos por sí solo no alcanza. Si el filtro devuelve casi todas las filas, o si los datos cambian mucho y mantener los mapas es costoso, la ventaja puede desaparecer. Para un intervalo por fecha, el orden de un B+ facilita localizar el comienzo y recorrer hasta el fin.

## Cómo aparece en PostgreSQL

PostgreSQL 16 puede construir un **bitmap temporal durante la ejecución** a partir de un índice normal, por ejemplo un B-tree. `Bitmap Index Scan` identifica ubicaciones candidatas. Si hay varias búsquedas, el plan puede combinarlas con `BitmapAnd` o `BitmapOr`. Después, `Bitmap Heap Scan` visita las páginas de la tabla. Ese recorrido sigue el orden físico de las páginas, así que puede necesitar un ordenamiento adicional si la consulta pide `ORDER BY`.

En la prueba del top 10 del final de depósitos, PostgreSQL mostró un `Bitmap Index Scan` sobre `idx_reserva_fecha_desde`, que habíamos creado con `USING btree`. Si te piden implementar el índice en PostgreSQL, creás el B-tree correspondiente. Si te piden una **estructura de índice bitmap persistente** como la del práctico, su disponibilidad depende del motor.

[PostgreSQL 16 · Combinación de índices con bitmap](https://www.postgresql.org/docs/16/indexes-bitmap-scans.html) · [Oracle · Índices bitmap persistentes](https://docs.oracle.com/en/database/oracle/oracle-database/21/tgdba/designing-and-developing-for-performance.html)
