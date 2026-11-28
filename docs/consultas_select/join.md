# Join

En SQL, un JOIN es una operación que permite combinar filas de dos o más tablas basándose en una relación entre ellas. Los JOINs son fundamentales para trabajar con bases de datos relacionales, ya que permiten obtener información de múltiples tablas en una sola consulta.

El uso de JOINs es especialmente útil cuando se desea recuperar datos relacionados que se encuentran distribuidos en diferentes tablas. Por ejemplo, si tenemos una tabla de `clientes` y una tabla de `pedidos`, podemos utilizar un JOIN para obtener información sobre los pedidos realizados por cada cliente.

A diferencia del producto cartesiano, que combina todas las filas de las tablas involucradas, los JOINs permiten establecer condiciones específicas para combinar las filas, lo que resulta en un conjunto de resultados más relevante y manejable.

Veamos un ejemplo básico de cómo utilizar un JOIN en una consulta SELECT:

```sql
SELECT clientes.nombre, pedidos.fecha
FROM clientes
JOIN pedidos ON clientes.id = pedidos.cliente_id;
```

Este join combina las tablas `clientes` y `pedidos` basándose en la relación entre la columna `id` de la tabla `clientes` y la columna `cliente_id` de la tabla `pedidos`. Como resultado, obtendremos una lista de nombres de clientes junto con las fechas de sus pedidos.

## Tipos de JOINs

Existen varios tipos de JOINs en SQL, cada uno con un propósito específico:

* **INNER JOIN**: Devuelve solo las filas que tienen coincidencias en ambas tablas.
* **LEFT JOIN (o LEFT OUTER JOIN)**: Devuelve todas las filas de la tabla de la izquierda y las filas coincidentes de la tabla de la derecha. Si no hay coincidencia, se rellenan con NULL.
* **RIGHT JOIN (o RIGHT OUTER JOIN)**: Devuelve todas las filas de la tabla de la derecha y las filas coincidentes de la tabla de la izquierda. Si no hay coincidencia, se rellenan con NULL.
* **FULL JOIN (o FULL OUTER JOIN)**: Devuelve todas las filas cuando hay una coincidencia en una de las tablas. Si no hay coincidencia, se rellenan con NULL.
* **CROSS JOIN**: Devuelve el producto cartesiano de las dos tablas, combinando cada fila de la primera tabla con cada fila de la segunda tabla.
* **OUTER JOIN**: Es un término general que se refiere a LEFT JOIN, RIGHT JOIN y FULL JOIN, ya que todos ellos devuelven filas incluso cuando no hay coincidencias en una de las tablas.

Para ayudarnos a entender este apartado, podemos observar el siguiente diagrama que representa los diferentes tipos de JOINs y cómo se combinan las filas de las tablas involucradas:

<figure>
  <img src="../../img/joins.jpeg" alt="Diagrama de JOINs" width="600" height="400">
  <figcaption>Diagrama de los diferentes tipos de JOINs</figcaption>
</figure>

El uso de Joins es importante para poder relacionar la información de diferentes tablas y obtener resultados más completos y útiles en nuestras consultas SQL. A medida que avancemos en el aprendizaje de SQL, veremos cómo utilizar JOINs de manera efectiva para resolver problemas complejos y obtener información valiosa a partir de nuestros datos.

Veamos algunos ejemplos de cómo utilizar los diferentes tipos de JOINs en consultas SQL:

```sql
-- INNER JOIN
SELECT clientes.nombre, pedidos.fecha
FROM clientes
INNER JOIN pedidos ON clientes.id = pedidos.cliente_id;

-- LEFT JOIN
SELECT clientes.nombre, pedidos.fecha
FROM clientes
LEFT JOIN pedidos ON clientes.id = pedidos.cliente_id;

-- RIGHT JOIN
SELECT clientes.nombre, pedidos.fecha
FROM clientes
RIGHT JOIN pedidos ON clientes.id = pedidos.cliente_id;

-- FULL JOIN
SELECT clientes.nombre, pedidos.fecha
FROM clientes
FULL JOIN pedidos ON clientes.id = pedidos.cliente_id;

-- CROSS JOIN
SELECT clientes.nombre, pedidos.fecha
FROM clientes
CROSS JOIN pedidos;
```