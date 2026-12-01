---
tags:
  - tp2
---

# Consultas SQL para el final

## Definir qué representa cada fila

Antes de escribir SQL, identificá la entidad que querés devolver y su clave completa. Separá los filtros de filas de los filtros de grupos. El orden lógico útil es `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT/DISTINCT → ORDER BY → LIMIT`. Usá `ORDER BY` con un desempate por clave si necesitás un top N o paginación reproducible. Si piden **todos los empatados en el máximo**, compará contra el máximo calculado.

## Ensambles y conteos

- **INNER JOIN.** Devuelve las coincidencias. Uní por todos los componentes de la clave y verificá si el ensamble multiplica filas. `NATURAL JOIN` une por todas las columnas de nombre común.
- **LEFT JOIN.** Conserva cada fila izquierda aunque falte una coincidencia. Poné en `ON` los filtros del lado derecho si querés conservar las filas sin coincidencia. Un filtro en `WHERE` que rechaza sus `NULL` las elimina.
- **Agrupación.** Aplicá `WHERE` antes de agrupar y `HAVING` para condiciones como `COUNT(*) > 5`. Contá en la granularidad pedida. Si un empleado aparece en varios detalles, `COUNT(DISTINCT id_empleado)` cuenta personas.
- **Entidades con cero coincidencias.** Partí de la tabla que contiene todas las entidades, usá `LEFT JOIN` y contá una clave no nula del lado derecho. `COUNT(*)` también cuenta la fila extendida con `NULL`. Agrupá por la clave de la izquierda.
- **Porcentajes.** Definí qué cuenta el numerador y qué población integra el denominador. Calculá el total por separado cuando la base sea toda la tabla. Si dividís, usá un operando decimal y tratá denominadores cero.

## Existencia, ausencia y todos

`EXISTS` devuelve verdadero si la subconsulta encuentra al menos una fila. Correlacionala por la clave del registro exterior. Para «nunca», buscá con `NOT EXISTS` las filas exteriores que no tienen coincidencia. `NOT IN` puede producir `UNKNOWN` cuando la lista tiene un `NULL` y no hay coincidencia.

Para «trabajó en **todas** las instituciones», preguntá si existe alguna institución para la cual el voluntario **no** tenga una fila histórica. El patrón es un `NOT EXISTS` sobre las instituciones faltantes. Con `EXCEPT`, restá **requeridas menos cubiertas** y exigí que quede vacío. Si no hay instituciones requeridas, todos los candidatos cumplen por vacuidad, salvo que la consigna también exija alguna participación.

`UNION`, `INTERSECT` y `EXCEPT` combinan, cruzan o restan resultados compatibles en cantidad, orden y tipos de columnas. Sin `ALL` eliminan duplicados. Con `ALL`, la unión suma multiplicidades, la intersección toma la menor y la diferencia resta hasta cero. Proyectá la clave de la entidad antes de comparar conjuntos.

## Nulos, fechas y texto

`WHERE` solo conserva condiciones verdaderas. Usá `IS NULL` para detectar faltantes. `COUNT(columna)` ignora `NULL` y devuelve cero si no hay valores presentes. `SUM` y `AVG` devuelven `NULL` en ese caso. `COALESCE(SUM(x), 0)` reemplaza el resultado faltante. Aplicar `COALESCE` a cada fila antes de un promedio cambia qué valores participan.

Para períodos con fecha y hora, usá inicio inclusivo y fin exclusivo. Para edad cumplida en PostgreSQL, calculá desde la fecha de nacimiento con `age` y extraé los años completos. En `LIKE`, `%` representa cualquier cadena y `_` un carácter.

## Consignas para practicar

- TP2, parte 1, ejercicios 3 a 6. Nulos, fechas, top N y agrupación.
- TP2, parte 2, ejercicios 1 a 3. Ensambles, ausencia y conjuntos.
- 23/09/2021, ejercicio 1. Coordinadores, instituciones con todas las tareas y países sin actividad.
- 27/04/2023, ejercicio 1. Tipos de espacio reservados por todos y top 10 del último año.
