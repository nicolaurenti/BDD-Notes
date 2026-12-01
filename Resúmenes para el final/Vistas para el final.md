---
tags:
  - tp5
---

# Vistas para el final

## Diseñar la vista

Una vista ordinaria define una consulta que se evalúa al usarla. Modelá primero qué representa cada fila y elegí las columnas que debe exponer. Si el requisito pide una fila por producto que cumple una condición en otras tablas, partí de `PRODUCTO` y usá `EXISTS` para la condición. Así evitás duplicar productos y podés conservar la actualizabilidad automática en PostgreSQL.

## Determinar qué se puede modificar

**PostgreSQL.** Una vista simple puede ser automáticamente actualizable si el `FROM` principal contiene una sola tabla o vista actualizable. A nivel superior, `DISTINCT`, `GROUP BY`, `HAVING`, agregados, operaciones de conjuntos y `LIMIT` son impedimentos. Una expresión calculada puede ser de solo lectura dentro de una vista que tiene otras columnas actualizables.

**SQL estándar, criterio de cátedra.** Para una vista de ensamble, buscá qué claves se preservan. Con una FK de `RenglonEntrega` a `Pelicula`, cada renglón encuentra a lo sumo una película y su clave queda preservada si se proyecta completa. Una película puede aparecer en varios renglones. Analizá la propagación por operación y por tabla, incluyendo columnas obligatorias omitidas y demás restricciones de base.

Para simular un `UPDATE`, separá **filas alcanzadas**, **aceptación** y **visibilidad final**. Solo se alcanzan filas visibles por el filtro de la vista antes de la operación. En un `INSERT`, revisá cómo se completan las columnas de la base que quedaron fuera de la vista.

## Aplicar opción de chequeo

`WITH CHECK OPTION` exige que las filas nuevas o modificadas satisfagan los filtros que corresponda verificar. Sin esa opción, una operación válida en la base puede dejar la fila fuera de la vista. Los chequeos de la tabla base se aplican en cualquier caso.

- **LOCAL.** Controla el filtro de la vista actual. Las vistas inferiores aplican los chequeos que tengan definidos.
- **CASCADED.** Controla también los filtros de las vistas inferiores automáticamente actualizables, aunque carezcan de opción de chequeo. Es el valor por defecto al escribir solo `WITH CHECK OPTION`.

Si una vista inferior filtra `horas >= 5000` y una superior agrega `horas < 10000`, insertar 3000 por la superior puede proceder con `LOCAL` si la inferior carece de chequeo y la fila satisface las restricciones base. La fila queda en la tabla, fuera de ambas vistas. Con `CASCADED`, la inserción se rechaza.

## Implementar propagación explícita

Para un `INSTEAD OF … FOR EACH ROW`, elegí la tabla base que tiene sentido modificar y localizá la fila por su clave completa en `OLD`. Implementá el cambio con `NEW` según corresponda. Devolvé `OLD` en borrados exitosos y `NEW` en altas o modificaciones exitosas. Devolver `NULL` indica que no se efectuó el cambio para esa fila. En una vista agregada, solo propagá operaciones cuya interpretación esté definida.

## Consignas para practicar

- TP5, ejercicios 2 a 5 y 9. Actualizabilidad, opción de chequeo y visibilidad.
- TP5, ejercicios 6 y 7. Vistas de ensamble y propagación.
- 23/11/2023, ejercicio 5. Clave preservada y eliminación con trigger.
- 01/10/2026, ejercicio 3. Vista actualizable con chequeo y borrado mediante `INSTEAD OF`.

[PostgreSQL 16 · CREATE VIEW](https://www.postgresql.org/docs/16/sql-createview.html)
