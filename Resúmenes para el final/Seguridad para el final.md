---
tags:
  - tp6
---

# Seguridad para el final

## Leer un privilegio completo

Registrá **otorgante, receptor, objeto, operación, columnas y capacidad de delegar**. Poder ejecutar `SELECT` o `UPDATE` y poder concederlos son capacidades distintas. `WITH GRANT OPTION` habilita la delegación del mismo privilegio dentro del alcance recibido. `ALL PRIVILEGES` concede los privilegios otorgables sobre el objeto. Eliminar la tabla como objeto es una facultad del propietario.

Una concesión por columna, como `GRANT UPDATE (tarea) ON instalacion TO doc`, limita las columnas modificables. En PostgreSQL, una sentencia que lee columnas en el filtro o en la expresión del `SET` también necesita `SELECT` sobre las columnas leídas. Un privilegio sobre toda la tabla cubre sus columnas y puede seguir autorizando una operación aunque se quite una concesión separada sobre una columna.

## Revocar y seguir las dependencias

- `REVOKE SELECT ON tabla FROM usuario` retira la concesión indicada. `REVOKE GRANT OPTION FOR SELECT ON tabla FROM usuario` retira la delegación y conserva el permiso de lectura de esa concesión.
- `CASCADE` retira las concesiones posteriores que dependen del permiso u opción revocada. Si el receptor tiene otra vía válida, puede conservar el permiso efectivo.
- `RESTRICT` impide la revocación si hay concesiones dependientes que habría que retirar. Es la opción predeterminada en PostgreSQL.

**Ejemplo.** A da `SELECT` con opción a B. B da `SELECT` a C y A también da `SELECT` directamente a C. Si A le quita a B solo la opción con `CASCADE`, B conserva la lectura y pierde la capacidad de transmitirla por esa concesión. C conserva la lectura por el otorgamiento directo de A.

## Roles y PUBLIC

Otorgá permisos a un rol y concedé la pertenencia al rol a los usuarios. Para calcular el acceso efectivo, sumá concesiones directas, las obtenidas por roles que el usuario pueda usar según la configuración y las de `PUBLIC`, que abarca a todos los roles. Revocar a `PUBLIC` deja en pie las concesiones directas o por membresía. PostgreSQL no permite `WITH GRANT OPTION` para `PUBLIC`.

`WITH ADMIN OPTION` permite administrar la pertenencia a un rol. `WITH GRANT OPTION` permite delegar privilegios de objetos. Si la consigna pide acceso a un subconjunto de filas o columnas mediante una vista, otorgá el permiso sobre la vista y considerá quién conserva acceso directo a las tablas.

## Resolver la secuencia del examen

1. Partí del propietario y los privilegios iniciales. Dibujá una flecha por otorgamiento, con su alcance y su opción.
2. Antes de cada `GRANT`, comprobá que el otorgante pueda delegar esa operación y esas columnas. Solo incorporá las concesiones que efectivamente se realizaron.
3. Ante un `REVOKE`, seguí las dependencias. Volvé a calcular los permisos efectivos con los caminos que queden.

## Consignas para practicar

- TP6, ejercicio 1. Grafo, delegación por columna y revocaciones.
- TP6, ejercicios 2 y 3. Roles, `PUBLIC` y secuencia acumulativa.
- 05/12/2024, ejercicio 7. Permisos de usuarios y roles, revocaciones y opción de otorgamiento.

[PostgreSQL 16 · REVOKE](https://www.postgresql.org/docs/16/sql-revoke.html)
