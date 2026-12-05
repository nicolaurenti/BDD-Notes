
Para las consultas expresadas en a) y b): 
1) Escriba la sentencia SQL optimizada que la resuelve
2) Si se conoce que existen índices por cada clave primaria del esquema, qué otros índices considera necesarios para responder con mayor eficiencia a las consultas planteadas? Justifique

a) Seleccionar los tipos de espacios que han sido reservados por todos los contactos.
b) Seleccionar los 10 espacios más reservados en el último año.

1)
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


1)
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