# Bases de Datos I — Ingeniería, Plan 2023

Martes, 29 de abril de 2025

## Ejercicio 1

El siguiente DERExt fue planteado para representar la información de un sistema de tanques de almacenamiento de diferentes productos.

![[Final 29.4.25 - DERExt.png]]

**a)** Se les ha preguntado a los diseñadores si se encuentra representado lo siguiente. Indique sí o no en cada caso.

1. ¿Que cada operación se puede realizar en varios tanques?
2. ¿Que se registra el volumen inicial y final de cada tanque cuando tiene un producto en un determinado período?
3. ¿Que un producto puede estar en un sólo tanque en un período determinado?
4. ¿Que existen operarios que trabajan para la empresa y otros que son externos, es decir, pertenecen a otra empresa y se contratan para determinadas tareas?
5. ¿Que cada tanque en un determinado período contiene un sólo producto?
6. Que un producto puede estar en un solo tanque en un período determinado.
7. ¿Que cada calibración pertenece a un único tanque?

**b)** Si se quisiera registrar la fecha y hora en la que se realiza cada operación en cada tanque, se podría modelar con:

1. Un atributo compuesto con fecha y hora en la entidad Operación.
2. Agregar una relación ternaria con cardinalidades (0,N) en cada entidad, relacionando Operación, Producto y una nueva entidad “Fecha” con los atributos fecha y hora.
3. Un atributo compuesto con fecha y hora en la entidad Producto.
4. Un atributo compuesto con fecha y hora en la relación realiza.
5. Una relación 1:N entre la agregación y una entidad nueva con los atributos fecha y hora (con fecha como identificador) con la cardinalidad N del lado de la nueva entidad.
6. Ninguna opción es correcta.

## Ejercicio 2

Justifique cada una de sus anteriores elecciones.

## Ejercicio 3

El siguiente DERExt fue planteado para representar la información de un sistema de tanques de almacenamiento de diferentes productos.

![[Final 29.4.25 - DERExt.png]]

En el proceso de transformación del DEREXT al modelo relacional se han derivado las siguientes relaciones, señale las que **NO** están correctas.

**Nota:** las respuestas incorrectas restan del puntaje.

| Opción | Relación y restricciones | PK | AK | FK |
| --- | --- | --- | --- | --- |
| a | OP_INTERNO (id_operario) | id_operario | | |
| b | PERIODO (id_periodo, fecha_inicio) | id_periodo | | |
| c | OP_EXTERNO (id_operario, empresa)<br>OP_EXTERNO (id_operario) &lt;&lt; OPERARIO (id_operario) | id_operario | | id_operario |
| d | CALIBRACION (id_calibracion, fecha, cpacidad_real, **vaciado_minimo**) | id_calibracion | | |
| e | participa (id_operacion, id_tanque, id_operario)<br>participa(id_tanque) &lt;&lt; TANQUE (id_tanque)<br>participa(id_operacion) &lt;&lt; OPERACION(id_operacion)<br>participa(operario) &lt;&lt; OPERARIO(id_operario) | id_operacion, id_tanque | | id_operacion, id_tanque, id_operario |
| f | tiene (id_tanque, id_periodo, **id_producto**, **fecha_fin**)<br>tiene(id_tanque) &lt;&lt; TANQUE (id_tanque)<br>tiene(id_periodo) &lt;&lt; PERIODO (id_periodo)<br>tiene (id_producto) &lt;&lt; PRODUCTO (id_producto) | id_tanque, id_periodo | | id_tanque, id_periodo, id_producto |
| g | realiza (id_operacion, id_tanque)<br>realiza(id_tanque) &lt;&lt; TANQUE (id_tanque)<br>realiza(id_operacion) &lt;&lt; OPERACION(id_operacion) | id_operacion, id_tanque | | id_operacion, id_tanque |
| h | OPERARIO (id_operario, documento, tipo_doc, nro_doc, nombre, apellido, tipo) | id_operario | documento | |
| i | PRODUCTO (id_producto, nombre_prod, densidad) | id_producto | | |
| j | TANQUE (id_tanque, nombre_tanque, capacidad_nominal, id_operacion)<br>TANQUE(id_operacion) &lt;&lt; OPERACION (id_operacion) | id_tanque | | id_operacion |
| k | OPERACION (id_operacion, nombre_operacion, descripcion) | id_operacion | nombre_operacion | |

## Ejercicio 4

Justifique cada una de sus anteriores elecciones.

## Ejercicio 5

Dado el [script de tablas](https://drive.google.com/file/d/1xlDkNEmTzFksmQXr7dCQeTMkomhQwr1v/view?usp=sharing) complete y/o corrija (en caso de ser necesario) en Vertabelo el esquema de tablas y restricciones de integridad (de clave, referencial y de nulidad) para el siguiente diagrama de entidades y relaciones. Incluya los siguientes archivos:

1. Imagen del esquema en PNG: nombrado como `DERE_IMG_X.png` (donde X debe completarse con su apellido). El tipo de imagen seleccionado debe ser png.
2. Script SQL generado por Vertabelo nombrado como `DERE_ESQ_X.sql` (donde X debe completarse con su apellido).

**Nota:** nombre adecuadamente los constraint de PK, FK, AK.

![[Final 29.4.25 - DERExt.png]]

### Script de tablas dado

```sql
-- Created by Vertabelo (http://vertabelo.com)
-- Last modification date: 2025-02-26 23:05:56.094

-- tables
-- Table: CALIBRACION
CREATE TABLE CALIBRACION (
    id_calibracion int  NOT NULL,
    fecha date  NOT NULL,
    capacidad_real numeric(10,3)  NOT NULL,
    vaciado_min numeric(10,3)  NOT NULL
);

-- Table: OPERACION
CREATE TABLE OPERACION (
    id_operacion int  NOT NULL,
    nombre_operacion varchar(40)  NOT NULL,
    descripcion text  NOT NULL
);

-- Table: OPERARIO
CREATE TABLE OPERARIO (
    id_operario int  NOT NULL,
    nombre varchar(60)  NOT NULL,
    apllido varchar(60)  NOT NULL
);

-- Table: OP_EXTERO
CREATE TABLE OP_EXTERO (
    empresa varchar(200)  NOT NULL
);

-- Table: OP_INTERNO
CREATE TABLE OP_INTERNO (

);

-- Table: PERIODO
CREATE TABLE PERIODO (
    id_periodo int  NOT NULL,
    fecha_inicio date  NOT NULL
);

-- Table: PRODUCTO
CREATE TABLE PRODUCTO (
    id_producto int  NOT NULL,
    nombre_prod varchar(40)  NOT NULL,
    densidad numeric(5,2)  NOT NULL
);

-- Table: TANQUE
CREATE TABLE TANQUE (
    id_tanque int  NOT NULL,
    nombretanque varchar(120)  NOT NULL,
    capacidad_nominal numeric(10,3)  NOT NULL,
    CONSTRAINT TANQUE_pk PRIMARY KEY (id_tanque)
);
```

## Ejercicio 6

Para el [sistema de librería](https://drive.google.com/file/d/1QgvGL3Pde2QsqqRKiIYXjqzdo4QpjmIR/view?usp=sharing) es necesario buscar aquellos libros que poseen volúmenes nuevos (condición = 1), plantee la consulta SQL que muestra los datos completos de dichos libros (ISBN, titulo, edicion, encuadernación, nombre y apellido del autor).

**Nota:** tenga en cuenta que los libros no se deben repetir.

[Link al script de creación de tablas](https://drive.google.com/file/d/1kuueyU8bs-UjHkn5eywb3jAQ1yUYWR0i/view?usp=drive_link)

## Ejercicio 7

Para el [sistema de librería](https://drive.google.com/file/d/1QgvGL3Pde2QsqqRKiIYXjqzdo4QpjmIR/view?usp=drive_link) es necesario buscar aquellos volúmenes nuevos (condición = 1) que poseen más de 10 copias en stock sin vender (Id_venta y precio_vendido nulo), plantee la consulta SQL que muestra los datos completos de dichos libros (ISBN, titulo, edicion, encuadernación, nombre y apellido del autor, nro. inventario, fecha de compra y precio de venta).

[Link al script de creación de tablas](https://drive.google.com/file/d/1kuueyU8bs-UjHkn5eywb3jAQ1yUYWR0i/view?usp=drive_link)

## Ejercicio 8

![[Final 29.4.25 - DERExt.png]]

**a)** Para el DERExt de la figura, si se desean colocar acciones referenciales para las operaciones de UPDATE en la tabla **REALIZA**, ¿cuál/es sería/n la/s opción/es válida/s y cuál/es no?

- `ON UPDATE SET NULL`
- `ON UPDATE CASCADE`
- `ON UPDATE RESTRICT`
- `ON UPDATE SET DEFAULT`

**b)** Para el DERExt de la figura, si se desean colocar acciones referenciales para las operaciones de DELETE en la tabla **CALIBRACION**, ¿cuál/es sería/n la/s opción/es conveniente/s para respetar la semántica del modelo y cuál/es no?

- `ON DELETE SET NULL`
- `ON DELETE CASCADE`
- `ON DELETE RESTRICT`
- `ON DELETE SET DEFAULT`

## Ejercicio 9

Sea la relación **R (A, B, C, D, E, G)** con **DF = {A → B; A,E → C,G; C → D; B → A}**.

**a)** ¿Cuál es el resultado de (E,A,D)⁺?

**b)** ¿Cuál/es son la/s clave/s de R?

**c)** ¿En qué FN se encuentra la R?

## Ejercicio 10

Dada la relación **R(T, U, V, W, X, Y, Z)** que satisface **DFs {T → U; T,W → X,Y; U → V; X → Y; W → Z; V → T}**.

**a)** Identificar la/s clave/s candidata/s de R.

**b)** Normalice R hasta 3FN describiendo los conceptos teóricos de cada una de las formas normales.

**c)** Lleve a FNBC las relaciones resultantes de b.
