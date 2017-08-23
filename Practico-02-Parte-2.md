### Consultas SQL – Parte 2

***

### Ejercicio 01 -​ ​Consultas​ ​(avanzadas)​ ​a​ ​la​ ​base​ ​de​ ​datos​ ​mediante​ ​SQL

>Considere el esquema mostrado en la Figura 1 del “Practico 2-P1”, correspondiente a una Base de
>Datos de Voluntariado y resuelva las siguientes consultas en SQL.

1. Hacer un resumen de cuantas veces ha cambiado de tareas un voluntario. Indicar el número,
nombre y apellido del voluntario.

2. Liste los datos de contacto (nombre, apellido, e-mail y teléfono) de todos los voluntarios que
hayan desarrollado tareas de hasta 5000 hs (max_horas-min_horas) y que las hayan finalizado
antes del 24/07/1998.

3. Indique cuáles son las instituciones que no poseen voluntarios cuyo aporte en horas es mayor o
igual que el máximo de horas de la tarea que realiza. Indique el nombre, id y dirección completa
de cada institución.

4. Liste en orden alfabético los nombres de los países que nunca han tenido acción de voluntarios
(no tener en cuenta los voluntarios actuales).

5. Indicar cuáles son las tareas que no se están desarrollando.

6. Realizar un resumen por país, indicando el nombre del país y la cantidad de voluntarios mayores
de edad. Tener en cuenta solo aquellos voluntarios que pertenezcan a instituciones con más de
4 voluntarios y cuya diferencia entre el máximo y el mínimo de horas aportadas de los voluntarios
(atributo horas_aportadas) de la institución, no supere a 5000.

7. Liste para cada voluntario su nro., nombre y apellido junto con el apellido de su
coordinador.

8. Listar el id, nombre y apellido de los voluntarios de instituciones asentadas en el continente
‘Europeo’ y que además cumplen con el rol de director de alguna institución. Ordene el resultado
alfabéticamente.

9. Listar el id, nombre y máxima cantidad de horas de aquellas tareas que se están ejecutando solo
una vez y que actualmente la estén realizando voluntarios de la ciudad ‘Munich’. Ordene los
datos por id de tarea.

10. Determinar los ids, nombres y apellidos de los voluntarios que son coordinadores y cuyas
instituciones donde se desempeñan se encuentren en ‘Estados Unidos’. Ordene los datos por los
ids.

11. Determinar las direcciones de las instituciones que poseen director, donde se hayan
desarrollado tareas que actualmente las estén ejecutando voluntarios de otras instituciones.

12. Liste el nombre y apellido de los voluntarios que pertenecen a instituciones de la provincia
‘Washington’ y donde el director de la institución ha cumplido con 2 o más tareas.

13. Indicar el id y el nombre de las instituciones que tenga más de 4 voluntarios con tareas de no
más de 3500 horas estimadas, o que las horas aportadas no superen las 4000.

14. Listar nombre, apellido y teléfono de los 5 voluntarios que han participado en la mayor cantidad
de tareas.

15. Listar los datos completos de las tareas que se esten ejecutando en instituciones del ​país ‘Reino
Unido’.

16. Listar los datos completos de las instituciones en las que se estén ejecutando más del 20% del
total de las tareas.

>Considere el esquema mostrado en la Figura 2 del “Practico 2-P1”, correspondiente a la Base de Datos
>de Películas y resuelva las siguientes consultas en SQL.

17. Liste el nombre de los distribuidores que hayan entregado películas en idioma Farsi durante el
año 1998.

18. Liste las películas que nunca han sido entregadas por un distribuidor nacional..

19. Liste el apellido y nombre de los empleados que trabajan en departamentos residentes en el país
y donde el jefe de departamento posee más del 40% de comisión.

20. Indicar los departamentos (nombre e identificador completo) que tienen más de 3 empleados con
tareas con sueldo mínimo menor a 6000. Mostrar el resultado ordenado por distribuidor.

***

### Ejercicio 02 - ​Interpretación​ ​de​ ​resultados​ ​en​ ​consultas​ ​en​ ​las​ ​que​ ​intervienen​ ​valores​ ​nulos.

1. Considere la siguiente tabla:

```sql
CREATE TABLE Equipo (
	Id int NOT NULL,
	puntos int,
	descripcion varchar(20),
	CONSTRAINT pk_equipo PRIMARY KEY (Id)
);
```
con los siguientes datos:

```sql
INSERT INTO Equipo(id, puntos) VALUES (1, null);
INSERT INTO Equipo(id, puntos) VALUES (2, null);
INSERT INTO Equipo(id, puntos) VALUES (3, null);
INSERT INTO Equipo(id, puntos) VALUES (4, null);
```

  1. Que retornan las siguientes consultas?

    1. ```sql
       SELECT avg(puntos), count(puntos), count(*)
       FROM Equipo;
       ```

    2. ```sql
       SELECT id, ‘Su descripción es ’|| descripcion
       FROM equipo
       WHERE puntos NOT IN (select distinct puntos from equipo);
       ```

    3. ```sql
       SELECT *
       FROM equipo
       WHERE puntos NOT IN (select distinct puntos from equipo);
       ```

    4. ```sql
       SELECT *
       FROM equipo e1 JOIN equipo e2
       ON (e1.puntos = e2.puntos);
       ```

  2. Modifique las consultas 1 y 2 para que devuelva los valores nulos como ceros o blancos.

2. Cuales son los voluntarios que no selecciona la siguiente consulta?

```sql
SELECT nro_voluntario, apellido, nombre
FROM VOLUNTARIO
WHERE NOT (porcentaje BETWEEN 0.15 AND 0.30);
```

3. Estas dos consultas arrojan los mismos resultados? O sino, cuáles son las diferencias?

```sql
SELECT I.id_institucion, count(*)
FROM institucion I LEFT JOIN voluntario V
ON (I. id_institucion = V. id_institucion)
GROUP BY I.id_institucion;
```

```sql
SELECT V.id_institucion, count(*)
FROM institucion I LEFT JOIN voluntario V
ON (I. id_institucion = V. id_institucion)
GROUP BY V.id_institucion;
```