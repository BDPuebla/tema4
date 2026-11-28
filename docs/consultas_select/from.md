# From

La palabra clave `FROM` se utiliza en las consultas SELECT para especificar la tabla o tablas de las cuales se van a recuperar los datos. Es un componente esencial de la consulta, ya que define la fuente de los datos que se desean obtener.

Es importante tener en cuenta que la cláusula `FROM` puede incluir una o varias tablas, y también se pueden utilizar alias para renombrar las tablas en la consulta. Esto es especialmente útil cuando se trabaja con múltiples tablas y se desea simplificar la referencia a ellas.

Veamos un ejemplo básico de cómo utilizar la cláusula `FROM` en una consulta SELECT:

```sql
SELECT nombre, apellido, email
FROM clientes;
```

En este caso consultamos las columnas `nombre`, `apellido` y `email` de la tabla `clientes`. La cláusula `FROM` indica que los datos se obtendrán de la tabla `clientes`.

## Uso de varias tablas

Como hemos comentado, es posible utilizar varias tablas en la cláusula `FROM`. Esto permite realizar consultas más complejas y combinar datos de diferentes fuentes.

Por ejemplo, si queremos obtener el nombre de los clientes y el nombre de los productos que han comprado, podemos hacerlo de la siguiente manera:

```sql
SELECT clientes.nombre, productos.nombre
FROM clientes, productos
WHERE clientes.id = productos.cliente_id;
```

En este caso se utiliza lo que llamamos un "producto cartesiano" de las tablas `clientes` y `productos`, y luego se filtran los resultados utilizando la cláusula `WHERE` para obtener solo aquellos registros donde el `id` del cliente coincida con el `cliente_id` en la tabla de productos.

También es posible utilizar la cláusula `FROM` junto con JOINs para combinar datos de múltiples tablas de manera más eficiente y legible. Por ejemplo:

```sql
SELECT clientes.nombre, productos.nombre
FROM clientes
JOIN productos ON clientes.id = productos.cliente_id;
```

El uso de JOIN lo veremos en detalle más adelante, pero es una forma más clara y eficiente de combinar datos de varias tablas en una consulta SELECT.

### Aliases de tablas

Otro apartado importante es el uso de aliases para renombrar las tablas en la consulta. Esto es útil para simplificar la referencia a las tablas, especialmente cuando se trabaja con nombres largos o cuando se utilizan múltiples tablas.

El uso de un alias es importante cuandos e mezclan varias tablas en una consulta, ya que permite diferenciar entre columnas con el mismo nombre en diferentes tablas. Por ejemplo, si tenemos dos tablas llamadas `clientes` y `pedidos`, ambas con una columna llamada `id`, podemos utilizar aliases para diferenciarlas:

```sql
SELECT c.nombre, p.fecha
FROM clientes c
JOIN pedidos p ON c.id = p.cliente_id;
```

Como vemos en este ejemplo, hemos utilizado los aliases `c` para la tabla `clientes` y `p` para la tabla `pedidos`. Esto nos permite referirnos a las columnas de cada tabla de manera más clara y concisa en la consulta.

## Uso de Subconsultas en la cláusula FROM

Hasta ahora, nos hemos referido a la cláusula `FROM` como un lugar donde se especifican las tablas de las cuales se van a recuperar los datos. Sin embargo, también es posible utilizar subconsultas en la cláusula `FROM`, lo que nos permite crear consultas más complejas y obtener resultados más específicos.

Veamos un ejemplo de cómo utilizar una subconsulta en la cláusula `FROM`:

```sql
SELECT sub.nombre, sub.total_ventas
FROM (
    SELECT clientes.nombre, SUM(pedidos.monto) AS total_ventas
    FROM clientes
    JOIN pedidos ON clientes.id = pedidos.cliente_id
    GROUP BY clientes.nombre
) AS sub;
```

En este ejemplo, hemos creado una subconsulta que calcula el total de ventas por cliente y la hemos utilizado en la cláusula `FROM` de la consulta principal. La subconsulta se ha renombrado como `sub`, lo que nos permite referirnos a sus columnas en la consulta principal.

Más adelante, veremos en detalle cómo utilizar subconsultas en diferentes partes de una consulta SELECT, incluyendo la cláusula `FROM`, para obtener resultados más complejos y específicos a partir de los datos almacenados en la base de datos.