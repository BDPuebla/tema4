# Where (Cláusula de filtrado)

La cláusula `WHERE` se utiliza para filtrar los registros que se van a incluir en el resultado de una consulta. Se coloca después de la cláusula `FROM` y antes de la cláusula `ORDER BY`.

Ejemplo:

```sql
SELECT nombre, apellido, email
FROM clientes
WHERE ciudad = 'Madrid';
```

Esta clausula se basa en utilizar expresiones lógicas para determinar qué registros cumplen con la condición especificada. Por ejemplo, podemos utilizar operadores de comparación como `=`, `>`, `<`, `>=`, `<=`, `<>` (diferente de), así como operadores lógicos como `AND`, `OR` y `NOT`.

El uso de la cláusula `WHERE` es fundamental para obtener resultados específicos y relevantes de una base de datos, ya que permite filtrar los datos según criterios definidos por el usuario.

## Uso de operadores de comparación

Veamos algunos ejemplos de cómo utilizar operadores de comparación en la cláusula `WHERE`:

```sql
-- Obtener clientes con un apellido específico
SELECT * FROM clientes
WHERE apellido = 'Pérez';
```

!!! info
    El operador '=' se utiliza para comparar valores y obtener registros que coincidan exactamente con el valor especificado. Sin embargo, para realizar comparaciones más flexibles, podemos utilizar otros operadores como `LIKE`, que permite buscar patrones en los valores de las columnas.

## Uso de operadores lógicos

Los operadores lógicos permiten combinar múltiples condiciones en la cláusula `WHERE`. Por ejemplo, podemos utilizar `AND` para requerir que se cumplan varias condiciones al mismo tiempo, o `OR` para permitir que se cumpla al menos una de las condiciones.

Por ejemplo:

```sql
-- Obtener clientes que vivan en Madrid y tengan un apellido específico
SELECT * FROM clientes
WHERE ciudad = 'Madrid' AND apellido = 'Pérez';
```

En este caso, solo se recuperarán los registros de clientes que cumplan ambas condiciones: vivir en Madrid y tener el apellido 'Pérez'.

### Uso de operadores de patrón

También podemos utilizar operadores de patrón como `LIKE` para buscar registros que coincidan con un patrón específico. Por ejemplo, si queremos obtener todos los clientes cuyo apellido comience con la letra 'P', podemos hacerlo de la siguiente manera:

```sql
SELECT * FROM clientes
WHERE apellido LIKE 'P%';
```

En este caso se utiliza el símbolo `%` como un comodín que representa cualquier secuencia de caracteres, permitiéndonos buscar apellidos que comiencen con 'P'.

Si queremos un patrón más específico, podemos utilizar el símbolo `_` para representar un solo carácter. Por ejemplo, si queremos obtener todos los clientes cuyo apellido tenga exactamente cinco letras y comience con 'P', podemos hacerlo así:

```sql
SELECT * FROM clientes
WHERE apellido LIKE 'P____';
```

### Operadores IN y BETWEEN

Vamos a ver en más detalle dos operadores útiles en la cláusula `WHERE`: `IN` y `BETWEEN`.

El operador `IN` permite especificar una lista de valores y recuperar los registros que coincidan con cualquiera de esos valores. Por ejemplo, si queremos obtener todos los clientes que vivan en Madrid, Barcelona o Valencia, podemos hacerlo de la siguiente manera:

```sql
SELECT * FROM clientes
WHERE ciudad IN ('Madrid', 'Barcelona', 'Valencia');
```

El operador `BETWEEN` permite especificar un rango de valores y recuperar los registros que se encuentren dentro de ese rango. Por ejemplo, si queremos obtener todos los clientes cuyo monto de compra esté entre 100 y 500, podemos hacerlo así:

```sql
SELECT * FROM clientes
WHERE monto_compra BETWEEN 100 AND 500;
```

También podemos combinar estos operadores con otros operadores lógicos para crear consultas más complejas y obtener resultados más específicos.

### Uso de subconsultas en la cláusula WHERE

Otro aspecto importante es que podemos utilizar subconsultas en la cláusula `WHERE` para filtrar los registros según los resultados de otra consulta. Esto nos permite realizar consultas más complejas y obtener resultados más específicos.

Por ejemplo, si queremos obtener todos los clientes que hayan realizado pedidos con un monto mayor a 100, podemos hacerlo de la siguiente manera:

```sql
SELECT * FROM clientes
WHERE id IN (
    SELECT cliente_id FROM pedidos
    WHERE monto > 100
);
```

En este caso, la subconsulta devuelve los `cliente_id` de los pedidos con un monto mayor a 100, y la consulta principal recupera los registros de los clientes que coincidan con esos IDs. Esto nos permite filtrar los resultados de manera más precisa y obtener información relevante de nuestra base de datos.