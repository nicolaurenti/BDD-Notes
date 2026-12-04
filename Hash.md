---
tags:
  - tp7
---

# Hash

Un **índice hash** aplica una función al valor de la clave y usa el resultado para localizar una **cubeta**, es decir, un grupo de entradas del índice. Es un candidato cuando la búsqueda principal es por **igualdad exacta**. Por ejemplo, puede buscar candidatos para `e_mail = 'ana@example.test'` sin recorrer las demás cubetas.

## Colisiones y costo

Dos valores diferentes pueden producir el mismo código hash. A eso se le llama **colisión**. En PostgreSQL, el índice guarda el código en lugar del valor original, así que el motor comprueba en la tabla si el valor de cada fila candidata realmente coincide. Si una cubeta queda muy cargada, puede requerir páginas adicionales y la búsqueda puede costar más. La distribución de valores y la cantidad de filas que devuelve la condición importan al justificarlo.

| Consulta | ¿Sirve el acceso hash? |
| --- | --- |
| `e_mail = 'ana@example.test'` | Sí. Un B-tree también puede resolver esa igualdad. |
| `fecha_desde >= DATE '2026-01-01'` | El acceso por cubeta no recorre intervalos de valores. |
| `ORDER BY fecha_desde` | El orden de las cubetas no proporciona el orden por fecha. |

## Cómo se implementa en PostgreSQL

```sql
CREATE INDEX idx_contacto_email_hash
ON public.contacto USING hash (e_mail);
```

En PostgreSQL 16, el método hash admite **una sola columna** y **no impone unicidad**. Por eso no sirve como índice compuesto para `(nro_doc, tipo_doc)` ni como soporte de una PK. En el final de ventas de diciembre de 2024, los filtros por fecha y cantidad son rangos, por lo que el orden de un B-tree sí permite acotar un intervalo.

Un **`Hash Join`** es un algoritmo de ensamble. Durante la ejecución construye una tabla hash con una entrada del ensamble y consulta esa estructura con la otra. Puede aparecer en el plan aunque las tablas no tengan un índice hash.

[PostgreSQL 16 · Índices hash](https://www.postgresql.org/docs/16/hash-intro.html)
