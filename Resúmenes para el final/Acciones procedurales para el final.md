---
tags:
  - tp4
---

# Acciones procedurales para el final

## Elegir trigger o procedimiento

Usá un **trigger** cuando el control o el mantenimiento deba ocurrir automáticamente al cambiar los datos. Usá un **procedimiento** cuando la ejecución la inicie un usuario, por ejemplo para cargar un informe con parámetros. Al incorporar un resumen a una base con datos, calculá el estado inicial y luego mantenelo con triggers si debe permanecer actualizado.

## Detectar eventos críticos

Armá una grilla por tabla y operación. Para cada `INSERT`, `UPDATE` o `DELETE`, inventá un caso que pueda crear una violación o desactualizar un resumen. En `UPDATE`, anotá las columnas que cambian el resultado y las entidades afectadas antes y después.

Por ejemplo, si se limita la cantidad de pedidos cancelados por dirección y año, un cambio de estado, dirección, cliente o fecha puede incorporar el pedido a un grupo distinto. En un contador mantenido por trigger, mover una fila de grupo puede exigir recalcular ambos grupos. Compará valores con `IS DISTINCT FROM` si admiten `NULL`.

## Elegir momento y granularidad

| Decisión | Consecuencia |
| --- | --- |
| `BEFORE … FOR EACH ROW` | Permite validar o cambiar `NEW` antes de escribir. Si la operación sigue, devolvé `NEW` en alta o modificación y `OLD` en borrado. Devolver `NULL` omite esa fila. |
| `AFTER … FOR EACH ROW` | Permite mantener datos derivados o auditar el cambio efectuado. El valor devuelto se ignora. Una excepción revierte los efectos de la sentencia. |
| `FOR EACH STATEMENT` | Se ejecuta una vez por sentencia, incluso con cero filas afectadas. Para contar o identificar las filas alcanzadas necesitás un mecanismo por conjunto, como tablas de transición en un `AFTER` compatible. |

`OLD` contiene la fila anterior en `UPDATE` y `DELETE`. `NEW` contiene la fila nueva en `INSERT` y `UPDATE`. `UPDATE OF columna` se activa si la columna figura en el `SET`, aunque el valor quede igual o también se modifiquen otras columnas.

## Escribir y simular la solución

Primero escribí la función `RETURNS trigger` en PL/pgSQL. Después asociá la tabla, el momento, los eventos y la granularidad con `CREATE TRIGGER … EXECUTE PROCEDURE funcion()`, según la plantilla del TP. Para verificar una regla, consultá la clave o grupo afectado y usá `RAISE EXCEPTION` si detectás una violación.

Para un acumulado, comprobá altas, bajas, cambios de valor y cambios de clave de agrupación. En un `UPDATE`, la contribución se calcula con los valores previo y nuevo. En auditoría, distinguí cuántas veces se ejecuta el trigger de cuántas filas registra. En el ejercicio del sueldo, simulá cada disparo en orden porque cada ejecución puede ver un mínimo diferente.

## Cargar informes sin bucles

Definí los parámetros con `CREATE PROCEDURE` y ejecutá con `CALL`. Si el informe debe contener solo la ejecución actual, vaciá sus datos y cargalos con `INSERT INTO … SELECT …` en la misma ejecución. Filtrá primero, agrupá a la granularidad solicitada y verificá que el ensamble con un detalle no multiplique los importes o conteos del encabezado.

## Consignas para practicar

- TP4, ejercicios 1 a 3. Grilla de eventos, auditoría y simulación por fila y por sentencia.
- TP4, ejercicios 4 a 6. Procedimientos, carga inicial y mantenimiento posterior.
- 14/12/2023, ejercicio 5. Carga de tablas por conjuntos y tipos faltantes.
- 01/10/2026, ejercicios 2 y 4. Informe con parámetros y análisis del stock bajo cambios de filas y estado.

[PostgreSQL 16 · CREATE TRIGGER](https://www.postgresql.org/docs/16/sql-createtrigger.html)
