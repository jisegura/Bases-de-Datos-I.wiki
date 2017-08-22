### Consultas SQL – Parte 1

Considere los esquemas de las Figura 1 y 2​, correspondiente a una Base de Datos de un Sistema de
Voluntariado y de un Centro de Distribución de Películas, respectivamente.
Para los enunciados solicitados plantee las consultas SQL correspondientes. Existen una resolución de
algunos ejercicios que es sólo a modo de sugerencia, pueden existir más de una solución para algunas
consultas.

***

### Ejercicio 01 - Consultas con DISTINCT
1. Listar los códigos de las distintas tareas que están realizando efectivamente los voluntarios.

```sql
SELECT DISTINCT id_tarea
FROM voluntario;
```

2. Realice un listado con las distintas instituciones y tareas que ha desarrollado un voluntario en su
historia. Ordene por el identificador del voluntario.

***

### Ejercicio 02 - Consultas con condiciones y ordenamiento

1. Muestre los apellidos, nombres, y e_mail de los voluntarios que llevan aportadas más de 1.000
horas, ordenados por apellido.

```sql
SELECT apellido, nombre, e_mail
FROM voluntario
WHERE horas_aportadas > 1000
ORDER BY apellido;
```

2. Muestre el apellido y teléfono de todos los voluntarios de las instituciones 20 y 50 en orden
alfabético por apellido y nombre.

3. Muestre el apellido, nombre y el e-mail de todos los voluntarios cuyo teléfono comienza con
'011'. Coloque de encabezado de las columnas los títulos 'Apellido y Nombre' y 'Dirección de
mail'.

4. Liste los apellidos, nombres y e-mails de los empleados con cuentas de gmail y cuyo sueldo sea
superior a $ 1000.

5. Muestre el apellido, la tarea y las horas aportadas de todos los voluntarios cuyas tareas sean de
“SA_REP” o “ST_CLERK” y cuyas horas aportadas no sean iguales a 2.500, 3.500 ni 7.000.

***

### Ejercicio 03 - Consultas con IS [NOT] NULL

1. Muestre apellido, nombre e identificador de todos los empleados que no cobran porcentaje de
comisión (cero o nulo).

```sql
SELECT apellido, nombre, id_empleado
FROM empleado
WHERE porc_comision IS NULL
OR porc_comision = 0
ORDER BY 1;
```

2. Muestre los datos de los distribuidores internacionales que no tienen registrado teléfono.

3. Seleccione la clave y el nombre de los departamentos sin jefe.

4. Muestre los datos completos de las instituciones que posean director.

5. Muestre el apellido y el identificador de la tarea de todos los voluntarios que no tienen
coordinador.

6. Muestre el apellido, las horas aportadas y el porcentaje donación para todos los voluntarios que
aportan horas (aporte > 0 o distinto de nulo). Ordene los datos de forma descendente según las
horas aportadas y porcentajes de donaciones.

***

### Ejercicio 04 - Uso de las funciones de fecha

1. Muestre el nombre, apellido, la tarea y la fecha de nacimiento como año, mes y día de los
voluntarios que nacieron en mayo.

```sql
SELECT apellido, nombre, id_tarea, to_char(fecha_nacimiento, 'YYYY-MM-DD') as
"Fecha Nacimiento"
FROM voluntario
WHERE EXTRACT(month from fecha_nacimiento) = 5;
```

2. Hacer un listado de los cumpleaños de todos los voluntarios (ordenado por día y mes) donde se
muestre el nombre y apellido (concatenados y separado por una coma) y su fecha de
cumpleaños, ordenado de acuerdo al mes y día de cumpleaños en orden ascendente.

***

### Ejercicio 05 - Funciones de grupo y consultas con GROUP BY y HAVING

1. Obtener el sueldo total de todos los empleados

```sql
SELECT SUM(sueldo)
FROM empleado;
```

2. Obtener la cantidad de voluntarios que tiene cada institución.

```sql
SELECT id_institucion, COUNT(*)
FROM voluntario
GROUP BY id_institucion;
```

3. Muestre el voluntario más joven y el mas viejo.

4. Cree una consulta para mostrar para cada voluntario que ha cambiado de tareas, la cantidad de
veces que lo ha hecho.

5. Recupere la cantidad mínima, máxima y promedio de horas aportadas por los voluntarios de más
de 25 años.

6. Listar la cantidad de películas que hay por cada idioma.

7. Calcular la cantidad de empleados por departamento.

8. Liste los identificadores de aquellos coordinadores que coordinan más de 8 voluntarios.

9. Muestre el identificador de las instituciones y la cantidad de voluntarios que trabajan en ellas.
Solo las instituciones que tengan más de 10 voluntarios.

10. Mostrar los códigos de películas que han recibido entre 3 y 5 entregas. (cantidad de entregas NO
cantidad de películas entregadas)

***

### Ejercicio 06 - Consultas con LIMIT

1. Seleccionar los datos de las 10 primeras direcciones ordenadas de acuerdo a su identificador.

2. Si se desea paginar la consulta que selecciona los datos de las tareas cuyo nombre comience
con O, A o C, y hay 5 registros por página, muestre la consulta que llenaría los datos para la 3er.
página.

***

### Figura 1

![figura 1](http://imageshack.com/a/img924/8505/Mgzeaj.png)

***

### Figura 2

![figura 1](http://imageshack.com/a/img922/3406/ySklMh.png)