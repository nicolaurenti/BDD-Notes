---
tags:
  - tp5
---

# Vistas

Una **vista** es una consulta guardada con un nombre que puede usarse en el `FROM` de otras consultas. Una vista ordinaria almacena su definición y obtiene sus filas de las **tablas base** cada vez que se consulta. Sirve para reutilizar consultas, presentar solo las filas y columnas relevantes y ofrecer acceso a una parte de los datos mediante permisos sobre la vista.

## Definición y lectura

Antes de escribir el `SELECT`, conviene identificar qué representa cada fila. Una vista puede mostrar una fila por envío, combinar cada envío con el nombre de su proveedor o agrupar varios envíos en un total por proveedor. Esa elección determina qué datos se ven y qué modificaciones pueden traducirse a las tablas base.

```sql
CREATE VIEW envios500 AS
SELECT id_proveedor, id_articulo, cantidad
FROM envio
WHERE cantidad >= 500;

CREATE VIEW envios500_m AS
SELECT id_proveedor, id_articulo, cantidad
FROM envios500
WHERE cantidad < 1000;
```

Al consultar `envios500_m`, se aplican los dos filtros. Un envío de 700 unidades aparece en ambas vistas, uno de 1200 aparece solo en `envios500` y uno de 300 queda fuera de ambas. Si la cantidad de un envío cambia en `envio`, su visibilidad se vuelve a determinar al consultar la vista.

## Actualización automática y restricciones

Una vista es **automáticamente actualizable** cuando el motor puede traducir una escritura sobre ella a la operación correspondiente en la relación de la que proviene. En PostgreSQL, el `FROM` del nivel principal debe referirse a una única tabla o vista actualizable. En ese nivel impiden la actualización automática las cláusulas `WITH`, `DISTINCT`, `GROUP BY`, `HAVING`, `LIMIT` y `OFFSET`, las operaciones de conjuntos y las funciones agregadas, de ventana o que devuelven conjuntos en la lista del `SELECT`. Un ensamble de varias tablas tampoco se actualiza automáticamente.

Dentro de una vista actualizable, pueden escribirse las columnas que referencian directamente una columna actualizable de la relación de origen. Por ejemplo, `cantidad * 2 AS doble` es de solo lectura, aunque `cantidad` pueda modificarse. Una subconsulta con `EXISTS` en el `WHERE` puede servir para exigir que exista una fila relacionada y conservar una sola tabla en el `FROM` exterior. Así, cada fila visible sigue correspondiendo a una fila de esa tabla, incluso si hay varias coincidencias en la subconsulta. [PostgreSQL 16 · CREATE VIEW](https://www.postgresql.org/docs/16/sql-createview.html#SQL-CREATEVIEW-UPDATABLE-VIEWS)

El TP5 también pide la justificación según **SQL-1999, tal como lo presenta la cátedra**. Para vistas simples, ese análisis comprueba que se proyecte la clave completa y que el `SELECT` carezca de `DISTINCT`, agregados, expresiones derivadas o subconsultas en su lista de columnas. PostgreSQL puede actualizar automáticamente una vista simple que omite parte de la clave o combina columnas escribibles con expresiones de solo lectura.

La actualizabilidad permite plantear la operación. Su éxito depende además de la fila resultante y de las restricciones de la tabla base, como `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL` y `CHECK`. Por ejemplo, una vista de empleados filtrada por `id_distribuidor = 20` puede permitir modificar el sueldo aunque omita `id_distribuidor`. Si esa columna es obligatoria y carece de un valor por defecto, un `INSERT` que la omita se rechaza. El filtro selecciona filas y el valor por defecto completa columnas omitidas.

## Visibilidad y opción de chequeo

Un `UPDATE` o un `DELETE` a través de una vista solo alcanza las filas visibles antes de la operación que además cumplen el `WHERE` de la sentencia. Por eso, un envío de 300 unidades ya existente en la tabla base no puede llevarse a 700 con un `UPDATE` sobre `envios500`. En cambio, si se modifica un envío visible de 700 a 300 unidades, la operación puede tener éxito y la fila quedar fuera de la vista. A esa pérdida de visibilidad se la llama **migración de filas**.

`WITH CHECK OPTION` exige que la fila resultante de un `INSERT` o `UPDATE` a través de la vista satisfaga los filtros sujetos a chequeo. En `envios500`, rechazaría tanto insertar un envío de 300 unidades como bajar de 700 a 300 uno existente. Un `DELETE` permitido elimina la fila base y se rige por sus restricciones y triggers. Una escritura directa sobre la tabla base se rige por sus propias reglas y puede cambiar qué filas aparecen en la vista.

En una cadena de vistas automáticamente actualizables, **`LOCAL`** verifica el filtro de la vista donde se declara y respeta los chequeos ya definidos en las inferiores. **`CASCADED`** verifica también los filtros de las vistas inferiores aunque estas carezcan de chequeo propio. `WITH CHECK OPTION` sin modalidad equivale a `WITH CASCADED CHECK OPTION`. [PostgreSQL 16 · CREATE VIEW](https://www.postgresql.org/docs/16/sql-createview.html)

Supongamos que `envios500` carece de chequeo propio y que cada inserción se intenta por separado, con datos válidos para la tabla base. La opción se cambia únicamente en `envios500_m`.

| Chequeo en `envios500_m` | Insertar 300 | Insertar 700 | Insertar 1200 |
| --- | --- | --- | --- |
| Sin chequeo | Se inserta y queda fuera de ambas vistas | Se inserta y aparece en ambas | Se inserta y aparece solo en `envios500` |
| `LOCAL` | Se inserta y queda fuera de ambas vistas | Se inserta y aparece en ambas | Se rechaza |
| `CASCADED` | Se rechaza | Se inserta y aparece en ambas | Se rechaza |

Si se agrega un chequeo `LOCAL` a `envios500`, el intento con 300 se rechaza también al escribir por `envios500_m` con chequeo `LOCAL` o sin chequeo propio. En ejercicios con sentencias sucesivas, cada operación aceptada cambia el estado del que parte la siguiente. Un alta previa puede ocupar una clave o un cambio de cantidad puede dejar una fila fuera del alcance de un `UPDATE` posterior.

## Ensambles y preservación de clave

Una tabla **preserva su clave** en un ensamble cuando cada fila suya puede aparecer como máximo una vez en el resultado para cualquier estado válido de la base. La vista debe proyectar todas las columnas de esa clave para que se pueda identificar la fila mediante sus datos. La justificación se apoya en las restricciones del esquema.

En el TP5, `renglon_entrega` se une a `pelicula` por `codigo_pelicula`. Cada renglón encuentra como máximo una película porque ese código es clave en `pelicula`. Por eso se preserva la clave del renglón, formada por `nro_entrega` y `codigo_pelicula` en el ejemplo. Una película puede aparecer en varios renglones, de modo que un cambio de su título se reflejaría en varias filas de la vista. Para el análisis de cátedra, la clave preservada permite justificar la propagación de un cambio de `cantidad` al renglón correspondiente. En PostgreSQL, esa propagación requiere definir un mecanismo explícito para el ensamble.

## Escrituras con triggers INSTEAD OF

Un trigger **`INSTEAD OF`** reemplaza el `INSERT`, `UPDATE` o `DELETE` solicitado sobre una vista por las instrucciones de una función que se ejecuta **por cada fila**. La función define las operaciones admitidas y qué tablas base se modifican. En un `UPDATE`, usa la clave completa de `OLD` para identificar la fila original y toma de `NEW` los valores que debe guardar.

Por ejemplo, sobre `entregas_kp_3` del TP5 se puede admitir únicamente el cambio de `cantidad` y rechazar cambios en el identificador de entrega, el código de película o el título.

```sql
CREATE FUNCTION cambiar_cantidad_entrega()
RETURNS trigger
LANGUAGE plpgsql
AS $$
BEGIN
    IF NEW.nro_entrega IS DISTINCT FROM OLD.nro_entrega
       OR NEW.codigo_pelicula IS DISTINCT FROM OLD.codigo_pelicula
       OR NEW.titulo IS DISTINCT FROM OLD.titulo THEN
        RAISE EXCEPTION 'Solo se admite cambiar la cantidad';
    END IF;

    UPDATE renglon_entrega
    SET cantidad = NEW.cantidad
    WHERE nro_entrega = OLD.nro_entrega
      AND codigo_pelicula = OLD.codigo_pelicula;

    IF NOT FOUND THEN
        RETURN NULL;
    END IF;

    RETURN NEW;
END;
$$;

CREATE TRIGGER tr_cambiar_cantidad_entrega
INSTEAD OF UPDATE ON entregas_kp_3
FOR EACH ROW
EXECUTE PROCEDURE cambiar_cantidad_entrega();
```

`IS DISTINCT FROM` detecta cambios incluso si interviene `NULL`. El trigger devuelve `NEW` al completar un alta o una modificación, y `OLD` al completar una baja. Devolver `NULL` señala que la fila se omitió y levantar una excepción rechaza la sentencia. Las restricciones de las tablas base siguen aplicándose. Cuando la escritura se implementa mediante un trigger, los filtros adicionales que la política exige comprobar deben implementarse explícitamente. [PostgreSQL 16 · Funciones de trigger](https://www.postgresql.org/docs/16/plpgsql-trigger.html#PLPGSQL-DML-TRIGGER) · [PostgreSQL 16 · CREATE VIEW](https://www.postgresql.org/docs/16/sql-createview.html)

En una vista **agrupada**, una fila resume varias filas base. Si la vista muestra el total enviado por un proveedor, cambiar ese total de 700 a 800 deja abierta la decisión de qué envíos modificar. Un trigger es apropiado cuando la consigna define una traducción concreta, como permitir cambiar un atributo descriptivo del proveedor identificado por su clave y rechazar asignaciones al total calculado.

Para resolver un ejercicio, identificá primero qué representa cada fila de la vista y qué operación pide la consigna. Justificá la actualización automática o describí su propagación mediante un trigger. Después evaluá las restricciones base y los chequeos aplicables, y determiná dónde queda visible la fila resultante.

**Material de cátedra.** Práctico 5 «Vistas» y filminas «BDI_05 (Vistas)», cursada 2023.
