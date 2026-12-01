---
tags:
  - tp3
---

# Restricciones de integridad declarativas para el final

## Elegir la restricción por su alcance

Buscá el recurso más restrictivo que represente toda la regla. Identificá qué datos hacen falta para detectar una violación y qué operaciones podrían producirla.

| Regla | Recurso |
| --- | --- |
| Valor obligatorio, dominio o valores permitidos de una columna | `NOT NULL`, tipo o dominio, o `CHECK` según la regla. |
| Identidad o combinación irrepetible | `PRIMARY KEY` o `UNIQUE`. Agregá `NOT NULL` explícito a una clave alternativa obligatoria. |
| Comparación entre columnas de la misma fila | `CHECK` de tupla. |
| Existencia de una correspondencia por clave | `FOREIGN KEY` con todas las columnas necesarias. |
| Conteo o condición sobre varias filas de una tabla | En el criterio SQL-1999 de la cátedra, chequeo de tabla con subconsulta. |
| Regla que cruza tablas y excede una FK | En SQL estándar, `CREATE ASSERTION … CHECK (…)`. |

En PostgreSQL, un `CHECK` no admite subconsultas y `CREATE ASSERTION` no está implementado. Si el final pide la versión declarativa estándar y luego la implementación PostgreSQL, respondé ambos apartados. Para una regla que se expresa por contraejemplos, armá primero la consulta que encuentra violaciones y envolvela en `NOT EXISTS`.

Un `CHECK` se satisface si la condición es verdadera o desconocida. Por ejemplo, `CHECK (importe >= 0)` permite `NULL`. Sumá `NOT NULL` si el valor es obligatorio. Expresá «si A, entonces B» como `NOT A OR B` y revisá si algún caso con `NULL` debe rechazarse explícitamente.

## Claves externas y acciones referenciales

La tabla **referenciante** tiene la FK. Un alta o modificación de esa clave requiere encontrar una coincidencia, salvo los casos admitidos por `MATCH`. Las acciones `ON DELETE` y `ON UPDATE` se disparan al borrar o modificar la clave **referenciada**.

| Acción | Efecto |
| --- | --- |
| `RESTRICT` | Rechaza la operación si hay referencias que la impiden. |
| `NO ACTION` | Verifica la integridad en el momento de chequeo. Una FK diferible puede posponer esta verificación. |
| `CASCADE` | Propaga el borrado o el nuevo valor a las filas referenciantes. |
| `SET NULL` / `SET DEFAULT` | Asigna el valor indicado a la FK. Las restricciones restantes siguen aplicándose y pueden hacer fallar la operación. |

Para una FK compuesta, `MATCH SIMPLE` exime de buscar coincidencia si cualquier componente es nulo. `MATCH FULL` permite la clave completa nula y exige coincidencia completa si todos están informados. Una mezcla de nulos y valores se rechaza. En SQL estándar, `MATCH PARTIAL` permite la clave completa nula. Si hay componentes informados, exige una fila referenciada que concuerde con ellos. PostgreSQL no implementa `MATCH PARTIAL`.

## Simular operaciones sobre la instancia

1. Marcá la tabla afectada, las filas alcanzadas y su clave completa.
2. En el lado referenciante, revisá nulidad y correspondencia con cada FK. En el lado referenciado, buscá dependientes y aplicá la acción de cada vínculo.
3. Seguí las propagaciones hasta que terminen y verificá PK, unicidad, nulidad y otras FK. Si falla una restricción, el efecto de la sentencia se revierte.
4. Si las operaciones son acumulativas, actualizá la instancia solo después de cada sentencia aceptada. Si son aisladas, volvé a la instancia inicial.

## Consignas para practicar

- TP3, ejercicios 1 y 2. Acciones, matching y simulación de operaciones.
- TP3, ejercicios 3 a 5. Clasificación y formulación de chequeos.
- 23/11/2023, ejercicio 6.b. Acciones referenciales y ejemplos.
- 01/10/2026, ejercicio 1. Recurso estándar para reglas por fila, por dirección y entre pedido y detalle, con traslado a PostgreSQL.
