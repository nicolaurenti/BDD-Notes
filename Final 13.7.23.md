
## Ejercicio 1

Considere las restricciones de integridad sobre el esquema dado que se especifican en a) y b). En cada caso:  

1. Impleméntela con el recurso declarativo más restrictivo, según SQL estándar. Justifique el tipo de restricción considerada.  

	a) Se debe utilizar un check de tabla ya que no alcanza una sola tupla para cumplir con la consigna
	
```mysql
	
	ALTER TABLE proyecto
	ADD CONSTRAINT max_presup_x_area CHECK ( 
		NOT EXISTS (
			SELECT 1
			FROM proyecto p 
			WHERE p.presupuesto > 5000000
			GROUP BY(cod_area)
			HAVING COUNT(*)>3
		)
	);
```
	
	b) Se debe utilizar assertion porque se debe consultar varias tablas
	
```postgresql
	CREATE ASSERTION max_responsable 
	CHECK (
		NOT EXISTS(
			SELECT 1 
			FROM area a
			JOIN proyecto p ON a.cod_area = p.cod_area
			JOIN responsable r ON a.dni_tipo_resp = r.dni_tipo AND 
			a.dni_nro_resp = r.dni_nro
			WHERE p.fecha_fin >= p.fecha_inicio + INTERVAL '2' YEAR AND
			a.cant_empleados > 30 AND r.titulo IS DISTINCT FROM 'Ingeniero'
		)
	);
```

2. Indique y justifique los eventos críticos que sean requeridos para efectuar el controlar en PostgreSQL. Escriba las declaraciones de los triggers (sin las funciones).
	a)
	Eventos criticos:
	* Insert en proyecto
	* Update de cod_area
	* Update de presupuesto

```postgresql
CREATE TRIGGER tr_max_presup_x_area
AFTER INSERT OR UPDATE OF cod_area, presupuesto ON proyecto
FOR EACH ROW
EXECUTE PROCEDURE fn_max_presup_x_area();
```

	b)
	Evento critico:
	* Update de cod_area
	* Update de dni_tipo_resp
	* Update de dni_nro_resp
	* Update de fecha_inicio
	* Update de fecha_fin
	* Update de cant_empleados
	* Update de titulo
	* Insert en area
	* Insert en proyecto
	* Insert en responsable

```postgresql
CREATE TRIGGER tr_max_30_empl
AFTER INSERT OR UPDATE OF dni_tipo, dni_nro, titulo ON responsable
FOR EACH ROW
EXECUTE PROCEDURE fn_max_30_empl();

CREATE TRIGGER tr_max_30_empl
AFTER INSERT OR UPDATE OF cod_area, cant_empleados, dni_tipo_resp, dni_nro_resp ON area
FOR EACH ROW
EXECUTE PROCEDURE fn_max_30_empl();

CREATE TRIGGER tr_max_30_empl
AFTER INSERT OR UPDATE OF cod_area, presupuesto, fecha_inicio, fecha_fin ON proyecto
FOR EACH ROW
EXECUTE PROCEDURE fn_max_30_empl();
```
  a) No puede haber más de 3 proyectos de presupuesto mayor a 5.000.000 en una misma área.  

  b) Los responsables de áreas con más de 30 empleados y con al menos un proyecto de 2 o más años de duración deben poseer título de ingeniero.
  
## Ejercicio 2

Sobre el esquema dado se requiere listar los diferentes nombres e identificadores de los proyectos con 5 o más etapas finalizadas antes de la fecha actual. Indique cuál/es de las siguientes consultas SQL permite/n resolver correctamente lo pedido en cualquier caso y justifique abajo las opciones descartadas.  _(Nota: tenga en cuenta que las opciones incorrectas pueden llegar a restar puntaje)_  
![[Pasted image 20261209190618.png]]

a.

```postgresql
select distinct p.nombre, p.id_proy, p.cod_area  
 from etapa e join proyecto p on e.id_proy= p.id_proy and e.cod_area= p.cod_area group by p.cod_area, p.id_proyhaving count(*) >= 5 and e.fecha_fin < current_date;
```


b.

```postgresql
select nombre, id_proy, cod_area from proyecto  
 where (id_proy, cod_area)     in (select id_proy, cod_area from etapa           where fecha_fin < current_date )  group by cod_area, id_proyhaving count(*) >= 5;
```

c.

```postgresql
 select e.id_proy, e.cod_area, nombre from etapa e  
  where fecha_fin < current_date  and nombre= (select nombre from proyecto p                              where p.id_proy= e.id_proy)  
  group by e.id_proy, e.id_area  having count(*) >= 5;
```

d.

```postgresql
select distinct p.nombre, p.id_proy, p.cod_area  
 from etapa e natural join proyecto p  where e.fecha_fin < current_date  group by p.cod_area, p.id_proy, p.nombre  having count(*) >= 5;
```
e.

```postgresql
select distinct p.nombre, p.id_proy, p.cod_area  
 from etapa e join proyecto p on e.id_proy= p.id_proy and e.cod_area= p.cod_area where e.fecha_fin < current_date group by p.cod_area, p.id_proy, p.nombre having count(*) >= 5;
```
## Ejercicio 3

Provea una implementación completa en PostgreSQL, utilizando el recurso que considere más adecuado de modo que, a partir del esquema dado permita lo siguiente. En cada caso explique brevemente su solución.

**a)** mantener actualizado de manera automática un atributo _cant_recursos_ (agregado previamente a la tabla ETAPA)_,_  el cual contabiliza la cantidad de recursos utilizados en cada etapa de los distintos proyectos. 

**b)** completar los datos de una tabla _etapas_proyecto_fecha_ (previamente creada) con el identificador, presupuesto y nombre de los proyectos iniciados a partir de una fecha, que es provista por el usuario, junto con la cantidad de etapas que posee cada uno.   Nota: tenga en cuenta que en _etapas_proyecto_fecha_ sólo deben existir los datos correspondientes a la fecha dada y que no puede utilizar sentencias de bucle (for, loop, etc.) para resolverlo.
## Ejercicio 4

Resuelva las siguientes consultas SQL sobre el esquema de Películas (unc_esq_peliculas) :

**a)** Obtener nombre e identificador del departamento que posee el mayor promedio de porc_comision entre sus empleados.    
Escriba su solución e incluya el resultado generado a partir de los datos en la Base.

**b)** Listar los datos de las películas de idioma español que no poseen entregas por parte de distribuidores nacionales.   
Escriba su solución e indique la cantidad películas listadas a partir de los datos en la Base.
## Ejercicio 5
Considere que sobre el [esquema de Películas](https://drive.google.com/file/d/1u8cRXLwPSaPiIQprSCM6KFhMoKNTxX8p/view) (unc_esq_peliculas) se han definido las siguientes vistas en PostgreSQL:

```postgresql
CREATE OR REPLACE VIEW  V1 AS  
SELECT * from Distribuidor  
WHERE id_distribuidor > 1000 ;
```

```postgresql
CREATE OR REPLACE VIEW  V2 AS  
SELECT * from V1  
WHERE tipo = 'N'  
WITH CASCADED CHECK OPTION;
```

```postgresql
CREATE OR REPLACE VIEW  V3 AS  
SELECT * from V1  
WHERE nombre LIKE 'Dis%'  
WITH LOCAL CHECK OPTION;
```

y que la tabla Distribuidor se encuentra inicialmente poblada con la siguientes tuplas:

| id_distribuidor | nombre  | direccion | telefono   | tipo |
|-----------------|---------|-----------|------------|------|
| 1200            | Distr X | dir 1200  | 02494567890 | I    |
| 1300            | Distr Y | dir 1300  | 02234567890 | N    |

1. Para cada una de las siguientes sentencias, ejecutadas en el orden dado, indique si procede o falla y justifique. 

2. Mencione para cada uno de los objetos involucrados, cuál es su estado final luego de ejecutadas las 4 operaciones.  
  

**a)** 
```postgresql
UPDATE V3  SET nombre = 'Distr 0249'  WHERE telefono LIKE '0249%' ;   
```

**b)** 
```postgresql
UPDATE V2  SET tipo = 'N'  WHERE telefono LIKE '0249%' ;
```

**c)** 
```postgresql
INSERT INTO V3 (id_distribuidor, nombre, direccion, telefono, tipo) VALUES ( 800, 'Distr Z', 'dir Z' , '022844567890', 'I') ;
```
 

**d)** 
```postgresql
INSERT INTO V2 (id_distribuidor, nombre, direccion, telefono, tipo) 
VALUES (300 , 'Distr N', 'dir N' , '022614567890', 'N') ;
```

## Ejercicio 6

Responda de manera clara y ejemplifique en cada caso a partir del esquema dado (de ser necesario puede plantear alguna modificación sobre el mismo):

**a)** ¿Qué es una restricción de integridad referencial (RIR)? ¿Qué control realiza el DBMS a partir de la declaración de una RIR? ¿Qué condición/es debe/n cumplir los atributos involucrados en una RIR?

**b)** ¿Qué es una acción referencial? Indique las opciones disponibles en PostgreSQL y discuta sobre las que pueden provocar rechazo y las de efecto reparador. 

**c)** ¿Cómo afecta la presencia de nulos en el chequeo de restricciones, en general? ¿qué ocurre si hay valores nulos en una RIR con más de un atributo?