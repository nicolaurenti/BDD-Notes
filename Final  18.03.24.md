# Final BDI — 18/03/2024 (Reprogramado)

## Primer esquema — Eventos y premios

Considere el siguiente esquema de BD ([script](https://drive.google.com/file/d/1Hf0uooZnz1E09WX0M1mGabmf6hrrBIqk/view?usp=drive_link)) según la descripción brindada y resuelva los siguientes ejercicios en PostgreSQL.

![[Final 18.03.24 - Eventos.png]]

## Ejercicio 1

Cree las siguientes vistas, planteando soluciones automáticamente actualizables según PostgreSQL, siempre que sea posible.

**Vista V1_a:** Que contenga el identificador, nombre y edad de los participantes que sólo han recibido premios en eventos realizados en su mismo país.

**Vista V1_b:** Que contenga los datos de los profesionales que son entrenadores y han participado como jurados de eventos durante los últimos 3 años.

**Vista V1_c:** Por cada año de los eventos: listar el identificador, nombre, país e importe total de lo percibido en premios por cada participante en tal año.

## Ejercicio 2

Complete los espacios indicados entre `[ ]` en las siguientes sentencias SQL a fin de responder a las consultas especificadas a continuación. **Justifique y ejemplifique** en cada caso.

**a)** Participantes que han sido premiados en todos los eventos realizados el año anterior.

```sql
select [1]
from participante p
where not exists (select [2]
                         not exists (select [3] where [4] ));
```

**b)** Para cada participante, obtener la cantidad de eventos en los que ha obtenido alguna posición en el podio (1º a 3º puesto) y el importe promedio obtenido en tales premios. No se deben considerar los casos donde el entrenador del participante haya sido miembro del jurado en el que obtuvo el premio.

```sql
select [5]
from participante [6] group by [7];
```

## Ejercicio 3

Considere que en la tabla `participante` se ha agregado un campo correspondiente al importe total recibido en premios denominado `total_premios`. Provea algún mecanismo en PostgreSQL (implementación completa y eficiente) para:

**a)** Actualizar el campo según el estado actual de la base.

**b)** Para mantenerlo actualizado automáticamente siempre. Explique su solución.

## Segundo esquema — Diccionario de idiomas

Considere el siguiente esquema que representa un diccionario de idiomas ([script](https://drive.google.com/file/d/1wRAFDkwhR-jVmJWXGbtrtCJMm0uDiOvi/view?usp=sharing)), en el que existen palabras, cada una perteneciente a un idioma y con una traducción (otra palabra) en otro idioma.

![[Final 18.03.24 - Diccionario.png]]

## Ejercicio 4

Establezca, utilizando el recurso declarativo SQL más restrictivo en cada caso, las restricciones de integridad que aseguren que:

**a)** Los pares `<palabra-original, palabra-traducida>` aparecen una sola vez (es decir, el par inverso no aparece).

**b)** Una palabra de un idioma se traduce en otro idioma.

**c)** Cada palabra debe pertenecer al menos a un idioma.

## Ejercicio 5

Responda las siguientes preguntas y detalle los conceptos teóricos que crea necesarios. Ejemplifique en cada caso sobre el **primer esquema dado**.

**a)** ¿Qué diferencias existen entre un trigger `for each row` y un trigger `for statement`? ¿Y entre un trigger `before` y `after`? (Considere las implicancias en su implementación).

**b)** Considere que se implementa un trigger en PostgreSQL para permitir inserciones sobre una vista `VISTA_T`. ¿Cómo debe declararse el trigger y qué debe retornar la función? ¿Qué ocurre con la ejecución del trigger y con la operación de inserción que lo activó si una de las operaciones incluidas en la función falla?

**c)** ¿Para poder crear una vista a partir de otras tablas o vistas subyacentes, un usuario debe poseer todos los privilegios sobre las mismas?
