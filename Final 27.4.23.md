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

Los triggers se declaran sobre `reserva_espacio`, que es donde cambia la pertenencia de un espacio a una reserva.

| Evento | Reserva que se recalcula | Justificación |
| --- | --- | --- |
| `INSERT` | `NEW.nro_reserva` | La reserva incorpora un espacio. |
| `DELETE` | `OLD.nro_reserva` | La reserva pierde un espacio. Si era el último, el conteo devuelve 0. |
| `UPDATE OF nro_reserva` | `OLD.nro_reserva` y `NEW.nro_reserva` | El detalle sale de una reserva y entra en otra. Si el número se mantiene, el contador ya está actualizado. |
| `TRUNCATE` | Todas las reservas | Al vaciar la tabla de detalles, todas las cantidades pasan a 0. |

Se usa **`AFTER ... FOR EACH ROW`** para contar con el cambio aplicado y poder identificar la reserva mediante `OLD` o `NEW`. Para `TRUNCATE`, un **`AFTER ... FOR EACH STATEMENT`** actualiza los contadores en una sola ejecución. Una reserva nueva arranca en 0 por el valor predeterminado. Cambiar únicamente `ocupado`, `id_esp` o `tipo_esp` mantiene la cantidad de detalles de la misma reserva.

Si se renumera una reserva, `ON UPDATE CASCADE` cambia `nro_reserva` en sus detalles y activa el trigger de actualización. El recuento se guarda bajo el número nuevo. Si se elimina una reserva y sus detalles se borran en cascada, el `UPDATE` del contador ya no encuentra la fila eliminada.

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

La función vuelve a contar **solo las reservas afectadas**. El índice `reserva_espacio(nro_reserva)` propuesto en el ejercicio 1 puede acelerar ese conteo. El `PERFORM ... FOR NO KEY UPDATE` bloquea esas filas de `reserva` antes de contar. Con el aislamiento predeterminado de PostgreSQL, si dos transacciones modifican la misma reserva, la segunda espera y ejecuta el conteo después de que termine la primera.

En la fecha indicada, ejecutá los puntos 1, 2 y 3 dentro de una misma transacción. Para evitar cambios en los detalles entre la actualización del punto 2 y la instalación de los triggers, ejecutá `BEGIN` y `LOCK TABLE reserva_espacio IN SHARE ROW EXCLUSIVE MODE` antes del punto 1, y `COMMIT` después del punto 3.
