---
tags:
  - tp8
---

# Concurrencia y recuperación para el final

## Reconocer anomalías en una planificación

Una transacción agrupa operaciones. **Atomicidad** exige todo o nada. **Consistencia** exige preservar las reglas de integridad. **Aislamiento** limita los efectos observables del entrelazado. **Durabilidad** protege los cambios confirmados frente a fallas.

| Problema | Cómo detectarlo en el plan |
| --- | --- |
| Lectura sucia | Una transacción lee un dato escrito por otra antes de que confirme. |
| Lectura no repetible | La misma fila se vuelve a leer con otro valor por un cambio confirmado entre ambas lecturas. |
| Fantasma | Al repetir una búsqueda por condición cambia el conjunto de filas por inserciones, borrados o cambios confirmados que afectan esa condición. |
| Actualización perdida | Dos transacciones calculan sobre el mismo valor y una escritura sobreescribe el efecto de la otra. |

En un ejercicio de saldos, anotá lo que leyó cada transacción por separado. Calculá su siguiente escritura desde ese valor y actualizá el dato compartido en el momento del `write`.

## Grafo de precedencia y bloqueos

Dibujá un nodo por transacción. Agregá `Ti → Tj` si una operación de Ti antecede a una de Tj sobre el mismo ítem y al menos una escribe. Los pares lectura-lectura no generan aristas. Un ciclo impide la **serializabilidad por conflictos**. Si el grafo es acíclico, sus ordenamientos topológicos son los órdenes seriales equivalentes.

Un bloqueo **compartido** permite otras lecturas protegidas. Un bloqueo **exclusivo** impide que otra transacción tome un bloqueo incompatible sobre el mismo ítem. En **2PL**, cada transacción primero adquiere bloqueos y después los libera. A partir del primer desbloqueo ya no puede adquirir otro. Al simular, si una solicitud espera, posponé las operaciones siguientes de esa transacción. Un ciclo de esperas indica interbloqueo. El grafo de espera describe quién bloquea a quién en ese momento.

## Aislamiento en PostgreSQL

- `READ UNCOMMITTED` se comporta como `READ COMMITTED`. En `READ COMMITTED`, cada consulta lee una instantánea al comenzar. Dos consultas de la misma transacción pueden observar estados confirmados diferentes.
- `REPEATABLE READ` mantiene una instantánea para la transacción y en PostgreSQL también evita fantasmas en lecturas repetidas. Todavía puede haber anomalías de serialización.
- `SERIALIZABLE` exige un efecto equivalente a alguna ejecución serial. PostgreSQL puede abortar una transacción al detectar un conflicto de serialización. En ese caso se reintenta la transacción completa.

[PostgreSQL 16 · Aislamiento de transacciones](https://www.postgresql.org/docs/16/transaction-iso.html)

## Resolver un ejercicio de log

El log registra cambios y estados de las transacciones. Con escritura anticipada del log (WAL), el registro de un cambio debe quedar persistido antes de que se escriba la página de datos que lo contiene. El checkpoint delimita el trabajo de recuperación según las garantías del algoritmo.

Marcá el último registro disponible y el checkpoint que corresponda. Clasificá cada transacción por `START`, `COMMIT` y `ABORT` visibles al corte. Aplicá la estrategia indicada y las garantías del checkpoint del enunciado.

| Estrategia del TP | Antes de la falla | Recuperación |
| --- | --- | --- |
| Diferida, `NO UNDO/REDO` | Las escrituras no llegan a la base antes de confirmar. | Rehacé los cambios confirmados que puedan faltar. |
| Inmediata, `UNDO/NO REDO` | Pueden persistir escrituras sin confirmar. Al confirmar se asegura la persistencia de los cambios. | Deshacé los cambios pendientes de transacciones sin confirmar. |
| Inmediata, `UNDO/REDO` | Pueden persistir cambios sin confirmar y faltar cambios confirmados. | Identificá qué cambios deshacer y cuáles rehacer. |

Para **UNDO**, recorré las escrituras que deban deshacerse en orden inverso y usá el valor anterior. Para **REDO**, aplicá los valores nuevos en orden del log según el algoritmo dado. Si el checkpoint del ejercicio garantiza que los cambios de las transacciones ya confirmadas quedaron en disco, podés excluirlas. Una transacción activa en ese punto pudo haber escrito antes del checkpoint y requerir revisar esos registros.

## Consignas para practicar

- TP8, parte 1, ejercicios 1 a 4. Anomalías, grafo, bloqueos y aislamiento.
- TP8, parte 2, ejercicios 1 a 3. Checkpoints, estrategias y valores finales.
- 18/07/2019, ejercicio 6. Serializabilidad, recuperación y bloqueos ante un plan dado.
- Octubre de 2020, pregunta 8. Resolver `UNDO/REDO` con checkpoints y un corte explícito.
