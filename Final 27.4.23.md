## Ejercicio 1

Para las consultas expresadas en a) y b): 
1) Escriba la sentencia SQL optimizada que la resuelve
2) Si se conoce que existen índices por cada clave primaria del esquema, qué otros índices considera necesarios para responder con mayor eficiencia a las consultas planteadas? Justifique

a) Seleccionar los tipos de espacios que han sido reservados por todos los contactos.
b) Seleccionar los 10 espacios más reservados en el último año.

```postgresql
CREATE VIEW v1_tipo_esp AS
SELECT DISTINCT re.tipo_esp  
FROM reserva_espacio re  
WHERE NOT EXISTS(  
    SELECT 1  
    FROM contacto c  
    WHERE NOT EXISTS(  
        SELECT 1  
        FROM reserva r  
        JOIN reserva_espacio re2 ON r.nro_reserva = re2.nro_reserva  
        WHERE r.nro_doc = c.nro_doc AND  
              r.tipo_doc = c.tipo_doc AND  
              re2.tipo_esp = re.tipo_esp  
    )  
);
```

```postgresql
CREATE VIEW v2_espacios_mas_reservados AS
SELECT *  
FROM espacio e  
WHERE EXISTS(  
    SELECT e.id_espacio  
    FROM reserva r  
    JOIN reserva_espacio re ON r.nro_reserva = re.nro_reserva  
    WHERE e.tipo_esp = re.tipo_esp AND  
          e.id_espacio = re.id_esp AND  
        r.fecha_desde >= CURRENT_DATE - INTERVAL '1 year' AND  
        r.fecha_desde <= CURRENT_DATE  
    GROUP BY (e.id_espacio, e.tipo_esp)  
    ORDER BY (count(*)) DESC  
    LIMIT 10
);
```


**a) Tipos de espacio reservados por todos los contactos.** Crearía un índice B-tree sobre **`reserva (nro_doc, tipo_doc)`** para localizar las reservas de cada contacto usando su documento completo. Para comprobar si una de esas reservas incluye el tipo de espacio buscado, ya sirve el índice de la clave primaria de `reserva_espacio`, **`(tipo_esp, nro_reserva, id_esp)`**, porque en ese paso se conocen sus dos primeras columnas.

**b) Los diez espacios más reservados en el último año.** Crearía un índice B-tree sobre **`reserva (fecha_desde)`** para localizar las reservas dentro del intervalo de fechas. También crearía un índice sobre **`reserva_espacio (nro_reserva)`** para encontrar los detalles de cada reserva seleccionada. La clave primaria de `reserva_espacio` ordena primero por `tipo_esp`, así que una búsqueda que solo conoce `nro_reserva` no puede aprovechar ese orden para ubicar directamente sus detalles. El índice de `reserva(nro_reserva)` ya existe y corresponde a la tabla `reserva`.

## Ejercicio 2

**Considere las restricciones de integridad sobre el esquema dado que se especifican en a) y b). En cada caso:**

1. **Indique y justifique el recurso declarativo más restrictivo necesario para definirla e incluya su implementación completa según el estándar SQL**
    
2. **Escriba las declaraciones de los triggers que sean requeridos en PostgreSQL (sin las funciones). Explique los conceptos de evento, condición, granularidad y acción de los triggers, justificando las decisiones que ha considerado.**
    

**a) Las reservas no confirmadas no pueden superar los 15 días.**

```postgresql
ALTER TABLE reserva
ADD CONSTRAINT chk_duracion_no_confirmada
CHECK (
    confirmada = TRUE
    OR fecha_hasta <= fecha_desde + INTERVAL '15' DAY
);
```

Una reserva confirmada satisface la primera condición. Si está sin confirmar, la segunda permite una duración de **hasta 15 días inclusive**. En PostgreSQL, este `CHECK` alcanza para aplicar la regla.

**b) Las reservas no confirmadas solo pueden incluir como máximo 10 espacios.**

```postgresql
CREATE ASSERTION ass_max_espacios_no_confirmada
CHECK (
    NOT EXISTS (
        SELECT 1
        FROM reserva r
        JOIN reserva_espacio re
          ON re.nro_reserva = r.nro_reserva
        WHERE r.confirmada = FALSE
        GROUP BY r.nro_reserva
        HAVING COUNT(*) > 10
    )
);
```

En PostgreSQL, la regla se controla con dos triggers:

```postgresql
CREATE TRIGGER tr_max_espacios_detalle
AFTER INSERT OR UPDATE OF nro_reserva ON reserva_espacio
FOR EACH ROW
EXECUTE PROCEDURE fn_control_max_espacios();

CREATE TRIGGER tr_max_espacios_desconfirmar
AFTER UPDATE OF confirmada ON reserva
FOR EACH ROW
WHEN (OLD.confirmada = TRUE AND NEW.confirmada = FALSE)
EXECUTE PROCEDURE fn_control_max_espacios();
```

- **Evento.** Insertar un detalle o moverlo a otra reserva puede aumentar el conteo de la reserva de destino. Pasar una reserva a no confirmada también puede producir una infracción. Por ejemplo, una reserva confirmada con 12 espacios deja de cumplir al cambiarle el estado.
- **Condición.** La reserva afectada está sin confirmar y tiene más de 10 espacios. El `WHEN` del segundo trigger detecta el cambio de estado. El conteo se comprueba en la función.
- **Momento.** `AFTER` permite verificar el estado que dejó la operación, con el detalle nuevo ya incluido o con el nuevo estado de confirmación.
- **Granularidad.** `FOR EACH ROW` permite identificar la reserva afectada mediante `NEW.nro_reserva` en ambos triggers.
- **Acción.** La función consulta el estado de la reserva, cuenta sus espacios y lanza una excepción si detecta una infracción.

## Ejercicio 3

**Considere que se agrega un atributo cant_espacios en la tabla RESERVA del esquema dado para expresar la cantidad de espacios reservados en cada reserva. La base de datos se encuentra con datos y a partir de una fecha específica se requiere mantener el dato actualizado de manera automática, para lo cual es necesario:**

1. **Construir la sentencia de alteración de tabla RESERVA para agregar la columna cant_espacios, con el tipo y restricciones que considere apropiados.**

```postgresql
CREATE DOMAIN cantidad AS INT CHECK (VALUE >= 0);

ALTER TABLE reserva 
ADD COLUMN cant_espacios cantidad DEFAULT 0 NOT NULL;
```

2. **Dar la sentencia SQL que actualice el valor de cada uno de los registros de la tabla RESERVA con el valor que debe tener cant_espacios en función de los datos existentes en la tabla RESERVA_ESPACIO.**

```postgresql
UPDATE reserva AS r
SET cant_espacios = (
    SELECT COUNT(*)
    FROM reserva_espacio AS re
    WHERE re.nro_reserva = r.nro_reserva
);
```

3. **Indique y justifique todos los eventos ante los que se debería/n activar el/los trigger/s requerido/s para mantener actualizado de manera automática cant_espacios e impleméntelos en forma completa y de modo eficiente en PostgreSQL .**

En `reserva_espacio`, un `INSERT` agrega un espacio, un `DELETE` lo quita y un `UPDATE` de `nro_reserva` puede moverlo de una reserva a otra. Se usa **`AFTER ... FOR EACH ROW`** para contar después del cambio solo en las reservas indicadas por `OLD` y `NEW`.

Para `TRUNCATE`, se usa **`AFTER ... FOR EACH STATEMENT`** porque todos los contadores pasan a cero en una sola operación.

```postgresql
CREATE OR REPLACE FUNCTION fn_update_cant_espacios()
RETURNS trigger AS $$
DECLARE
    reserva_anterior integer;
    reserva_nueva integer;
BEGIN
    CASE TG_OP
        WHEN 'INSERT' THEN
            reserva_nueva := NEW.nro_reserva;

        WHEN 'DELETE' THEN
            reserva_anterior := OLD.nro_reserva;

        WHEN 'UPDATE' THEN
            IF OLD.nro_reserva = NEW.nro_reserva THEN
                RETURN NULL;
            END IF;

            reserva_anterior := OLD.nro_reserva;
            reserva_nueva := NEW.nro_reserva;

        WHEN 'TRUNCATE' THEN
            UPDATE reserva
            SET cant_espacios = 0
            WHERE cant_espacios <> 0;

            RETURN NULL;
    END CASE;

    -- Si dos transacciones afectan una misma reserva,
    -- una espera a la otra antes de volver a contar.
    PERFORM 1
    FROM reserva r
    WHERE r.nro_reserva IN (reserva_anterior, reserva_nueva)
    ORDER BY r.nro_reserva
    FOR NO KEY UPDATE;

    UPDATE reserva r
    SET cant_espacios = (
        SELECT COUNT(*)
        FROM reserva_espacio re
        WHERE re.nro_reserva = r.nro_reserva
    )
    WHERE r.nro_reserva IN (reserva_anterior, reserva_nueva);

    RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER tr_update_cant_espacios
AFTER INSERT OR DELETE OR UPDATE OF nro_reserva ON reserva_espacio
FOR EACH ROW
EXECUTE PROCEDURE fn_update_cant_espacios();

CREATE TRIGGER tr_truncate_cant_espacios
AFTER TRUNCATE ON reserva_espacio
FOR EACH STATEMENT
EXECUTE PROCEDURE fn_update_cant_espacios();
```



## Ejercicio 4

Suponga que tiene una tabla llamada **FECHA** que tiene una columna _**fecha**_ que es su clave primaria. Dicha tabla contiene todos los días de cada mes desde el 2010 al 2020. Ejemplo: 1/1/2010,  2/1/2010, ..... 1/2/2010, 2/2/2010..... 1/3/2010 .... hasta el 31/12/2020

  

Plantee, utilizando el mecanismo **declarativo** que considere más adecuado, aquello que devuelva un listado de **TODAS** las fechas existentes en la tabla **FECHA** (que sean primero de mes) junto con **TODOS** contactos de la tabla **CONTACTOS** indicando para cada tripla (fecha, tipo_doc, nro_doc)  la cantidad de reservas que esa persona tenga en ese mes (utilizando la fecha de inicio de cada reserva).

```postgresql
CREATE VIEW ej4_fechas AS
SELECT f.fecha, 
	   c.tipo_doc, 
	   c.nro_doc, 
	   EXTRACT(MONTH FROM f.fecha), 
	   (SELECT count(*) 
       FROM Reserva r 
       WHERE EXTRACT (MONTH FROM r.fecha_desde) = EXTRACT(MONTH FROM f.fecha)
       AND EXTRACT(YEAR FROM r.fecha_desde) = EXTRACT(YEAR FROM f.fecha) AND                   r.nro_doc = c.nro_doc AND r.tipo_doc = c.tipo_doc) AS "Cantidad"
FROM Fecha f
CROSS JOIN Contacto c
WHERE EXTRACT(DAY FROM f.fecha) = 1
```
  

Por ejemplo, una posible salida sería:

  

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|Fecha|Tipo Doc|Nro Doc|Apellido|Nombre|Cantidad|
|1/1/2010|dni|22.234.567|Perez|Juan|11|
|1/1/2010|dni|25.111.222|Gomez|Ricardo|0|
|...||||||
|...||||||
|1/12/2020|dni|22.234.567|Perez|Juan|0|
|1/12/2020|dni|25.111.220|Gomez|Ricardo|2|

## Ejercicio 5

**Indique si las siguientes afirmaciones son correctas (o no) y justifique en base a un ejemplo (o contra-ejemplo):**

**1. Si durante su ejecución una transacción que accede a la BD falla, deberá reiniciarse sin más acciones.**

**Falso.** Por ejemplo, si una transacción debita $100 de una cuenta y falla antes de acreditarlos en la otra, hay que deshacer el débito con `ROLLBACK` para preservar la atomicidad. Después se puede reintentar si la causa lo permite.

**2. Tiene sentido incluir  la cláusula match en cualquiera de sus variantes en la definición de las claves extranjeras asociadas a la derivación de relaciones N:N.**

**Falso.** En la derivación habitual de una relación N:N, las claves foráneas forman parte de la clave primaria de la tabla intermedia, así que sus columnas son `NOT NULL`. Por ejemplo, en `reserva_espacio`, la FK `(id_esp, tipo_esp)` integra la PK. Una fila con `id_esp = 1` y `tipo_esp = NULL` se rechaza por la PK, tanto con `MATCH SIMPLE` como con `MATCH FULL`. La cláusula cambia el tratamiento de los nulos en una FK compuesta que los admite.

**3. En una vista definida sin la cláusula ‘with check option’ los registros que se inserten sobre la misma permanecerán en la vista aunque no satisfagan la condición especificada.**

**Falso.** Una vista simple y actualizable que muestra solo reservas confirmadas (`WHERE confirmada = TRUE`) permite insertar una reserva con `confirmada = FALSE` si la fila cumple las restricciones de la tabla base. La fila queda en `reserva`, pero el filtro la excluye al consultar la vista. Con `WITH CHECK OPTION`, ese `INSERT` sería rechazado.
