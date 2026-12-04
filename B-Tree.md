---
tags:
  - tp7
---

# B-tree

Un **árbol B+** es un árbol balanceado de búsqueda en el que cada nodo puede tener varios hijos. En el TP7 se estudia el B+ para entender el acceso ordenado. En PostgreSQL, el método que se elige con `USING btree` organiza las entradas de forma semejante para estas búsquedas.

## Cómo encuentra una fila o un intervalo

La raíz y los nodos internos tienen **claves separadoras** que indican qué rama seguir. Las hojas están al mismo nivel y guardan las claves en orden con referencias a las filas. Las hojas vecinas se pueden recorrer en secuencia. Si una hoja se llena, se divide y el padre incorpora una referencia a la nueva página. Si la división alcanza la raíz, el árbol puede ganar un nivel.

```text
               Separador 40
              /            \
Hoja [10, 20, 30]   ↔   Hoja [40, 50, 60]
```

Para buscar el **40**, se baja a la hoja de la derecha. Para buscar las claves **desde 30 inclusive hasta antes de 50**, se baja a la hoja que contiene el 30, se avanza a la siguiente y se corta al llegar al 50. El resultado es **30 y 40**. Esa misma propiedad permite que el índice entregue filas en un orden compatible con algunos `ORDER BY`.

## Índices compuestos en el final

Con un índice sobre **`(nro_doc, tipo_doc, fecha_desde)`**, primero se ubica el bloque del contacto por igualdad en las dos columnas de documento. Dentro de ese bloque se recorre el rango de fechas. En PostgreSQL 16, las igualdades sobre el prefijo y el primer rango delimitan el tramo. Las condiciones sobre columnas posteriores pueden comprobarse en el índice y ahorrar visitas a la tabla, aunque no acoten ese tramo de la misma manera.

| Predicado | Qué permite justificar |
| --- | --- |
| `nro_doc = 1001 AND tipo_doc = 'DNI'` | El prefijo identifica el bloque de reservas de ese contacto. |
| Los mismos documentos y un rango en `fecha_desde` | El rango se recorre dentro del bloque del contacto. |
| Solo un rango por `fecha_desde` | Para ubicar el intervalo directamente, conviene evaluar un índice que comience por la fecha. |

En el **final del 05/12/2024**, tanto la fecha de venta como la cantidad vendida tenían un rango. En un índice `(fecha_venta, cantidad_vendida)`, la fecha acota el intervalo y la cantidad permite descartar entradas dentro del tramo. Si te dan estadísticas, usalas para explicar por qué conviene empezar por una columna u otra.

## Cómo se implementa

```sql
CREATE INDEX idx_reserva_contacto_fecha
ON public.reserva USING btree (nro_doc, tipo_doc, fecha_desde);
```

Este ejemplo sirve para una consulta que combina **contacto y fechas**. En el inciso 1.a de depósitos se busca por contacto sin filtrar por fecha, así que basta evaluar `(nro_doc, tipo_doc)`. En el 1.b se filtra globalmente por fecha, así que la fecha es el comienzo natural de ese índice. Antes de agregar cualquiera, revisá qué prefijos cubren las PK. Si el plan elige un escaneo secuencial porque espera recuperar muchas filas, eso puede ser más barato que usar el índice.

[PostgreSQL 16 · Implementación de B-tree](https://www.postgresql.org/docs/16/btree-implementation.html) · [Índices compuestos](https://www.postgresql.org/docs/16/indexes-multicolumn.html)
