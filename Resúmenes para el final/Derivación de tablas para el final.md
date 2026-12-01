---
tags:
  - tp1
---

# Derivación de tablas para el final

## Del diagrama a las tablas

Identificá primero la clave que distingue a cada entidad. Convertí sus atributos simples en columnas y descomponé los compuestos si el diagrama distingue sus partes. Un atributo multivaluado requiere una tabla propia con una FK al dueño y una clave que identifique cada valor dentro de ese dueño.

| Relación del diagrama | Derivación habitual |
| --- | --- |
| **1:N** | Poné la FK en el lado N. Usá `NOT NULL` si cada fila de ese lado debe estar asociada. |
| **1:1** | Una FK con `UNIQUE` impide compartir la misma fila referenciada. Elegí el lado según la participación y usá `NOT NULL` cuando ese lado deba participar. Una FK obligatoria en un lado no garantiza participación del otro. |
| **N:M** | Creá una tabla con las FK y los atributos del vínculo. Si cada par se registra una sola vez, la clave combina ambas FK. Si el vínculo puede repetirse, buscá el discriminante que distingue cada ocurrencia. |
| **Entidad débil** | Combiná la clave del dueño con la clave parcial de la entidad débil. La clave del dueño también es FK. |
| **Supertipo y subtipos** | En la derivación con una tabla por tipo, cada subtipo usa la misma clave del supertipo como PK y FK. Revisá por separado si la especialización es total y si admite pertenencia a varios subtipos. Las FK por sí solas garantizan la existencia del supertipo. |
| **Agregación** | Si otra entidad se relaciona con un vínculo, referenciá la clave de la tabla que identifica ese vínculo completo. |

En una relación ternaria, derivá una tabla con las tres FK y determiná su clave a partir de las cardinalidades. Separarla en tres vínculos binarios puede admitir combinaciones que el diagrama nunca autorizó.

## Pasar al DDL

- **Clave primaria y alternativas.** Usá una sola `PRIMARY KEY` por tabla, con todas sus columnas si es compuesta. Para una clave alternativa obligatoria, combiná `UNIQUE` y `NOT NULL`.
- **FK compuesta.** Respetá la correspondencia entre columnas y referenciá la clave completa. Si `Oficina` se identifica por `(id_ofic, nro_zona)`, un alquiler de oficina tiene que referenciar ambos atributos con una sola FK.
- **Tipos y nulidad.** Usá `integer` para enteros, `numeric(p,s)` para decimales exactos, `date` para fechas y `varchar(n)` o `char(n)` según la longitud indicada. Justificá la nulidad a partir de la participación o de la posibilidad de desconocer el dato.
- **Orden del script.** Creá las tablas referenciadas primero o agregá las FK con `ALTER TABLE … ADD CONSTRAINT` al final. En datos de prueba, cargá primero las filas referenciadas. En `UPDATE` y `DELETE`, un filtro por clave completa apunta a lo sumo a una fila.

## Consignas para practicar

- TP1, ejercicios 1 a 4. Derivá el modelo, escribí el DDL y distinguí operaciones sobre una fila, un subconjunto y toda la tabla.
- 18/07/2019, ejercicio 1. Agregá las PK y FK de `TRABAJA` a tablas existentes y justificá las acciones referenciales.
- 29/04/2025, puntos 3 a 5, examen identificado como BD1 Plan 2023. Detectá errores de derivación y completá un esquema con PK, claves alternativas y FK.
