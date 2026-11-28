# Sintaxis Consultas Select

Para comenzar a trabajar con consultas SELECT en SQL, es importante entender la sintaxis básica que se utiliza para recuperar datos de una base de datos. La estructura general de una consulta SELECT es la siguiente:

```sql
SELECT columna1, columna2, ...
FROM nombre_tabla
WHERE condición
GROUP BY columna
HAVING condición
ORDER BY columna ASC|DESC;
```

Donde:

- `SELECT`: Especifica las columnas que se desean recuperar de la tabla. Esto es lo que llamamos la proyección de los datos.
* `FROM`: Indica la tabla de la cual se van a obtener los datos. También se pueden especificar múltiples tablas utilizando JOINs. Este apartado también se conoce como la fuente de los datos.
* `WHERE`: Permite filtrar los registros que cumplen con una condición específica. Solo se recuperarán los registros que cumplan con esta condición. Este apartado se conoce como la selección de los datos.
* `GROUP BY`: Agrupa los registros que tienen valores idénticos en una o más columnas. Esto es útil para realizar agregaciones y obtener resultados resumidos.
* `HAVING`: Filtra los grupos de registros que cumplen con una condición específica después de haber sido agrupados.
* `ORDER BY`: Ordena los resultados de la consulta en orden ascendente (ASC) o descendente (DESC) según los valores de una o más columnas.

El uso de estas cláusulas permite construir consultas SELECT más complejas y obtener resultados específicos según las necesidades del usuario. A continuación, se presentarán ejemplos prácticos de cómo utilizar cada una de estas cláusulas en consultas SELECT.

```sql
SELECT nombre, apellido, email
FROM clientes
WHERE ciudad = 'Madrid'
ORDER BY nombre ASC;
```

En esta consulta, se seleccionan las columnas `nombre`, `apellido` y `email` de la tabla `clientes`, filtrando los registros donde la ciudad sea 'Madrid' y ordenando los resultados por el nombre en orden ascendente.

También es posible realizar consultas que involucren múltiples tablas mediante el uso de JOINs, lo que permite combinar datos relacionados de diferentes tablas en una sola consulta.

```sql
SELECT pedidos.id, pedidos.fecha, clientes.nombre, clientes.apellido
FROM pedidos
JOIN clientes ON pedidos.cliente_id = clientes.id
WHERE clientes.ciudad = 'Madrid'
ORDER BY pedidos.fecha DESC;
```

Más adelante se verá en detalle el uso de los JOINs y cómo aprovechar al máximo las capacidades de las consultas SELECT para obtener información valiosa a partir de los datos almacenados en la base de datos.
