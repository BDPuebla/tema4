# Proyecciones (SELECT)

Hemos podido ver que las consultas SELECT son fundamentales para recuperar datos de una base de datos. En esta sección, nos centraremos en la proyección de datos, que se refiere a la selección de columnas específicas que deseamos obtener en los resultados de nuestra consulta.

Por ejemplo, si queremos obtener solo el nombre y el email de los clientes, podemos usar la siguiente consulta:

```sql
SELECT nombre, email FROM clientes;
```

Cada uno de los elementos que se especifican después de la palabra clave SELECT representa una columna que queremos incluir en el resultado de la consulta. Esto nos permite obtener únicamente la información relevante, evitando la recuperación de datos innecesarios y mejorando el rendimiento de nuestras consultas.

En el caso de querer obtener todas las columnas de una tabla, podemos utilizar el asterisco (*) como un comodín:

```sql
SELECT * FROM clientes;
```

## Aliases de columnas

Es importante mencionar que podemos utilizar aliases para renombrar las columnas en los resultados de nuestra consulta. Esto es útil para mejorar la legibilidad de los resultados o para evitar conflictos de nombres cuando se combinan datos de múltiples tablas.

Por ejemplo, si queremos renombrar la columna `nombre` a `Nombre del Cliente`, podemos hacerlo de la siguiente manera:

```sql
SELECT nombre AS "Nombre del Cliente", email FROM clientes;
```

Esto mostrará los resultados con la columna `nombre` renombrada como `Nombre del Cliente`, mientras que la columna `email` mantendrá su nombre original.

## Expresiones en la proyección

Es importante mencionar, que cuando se realiza una proyección, también podemos incluir expresiones en lugar de solo columnas. Esto nos permite realizar cálculos o transformaciones directamente en la consulta.

Por ejemplo, si queremos obtener el nombre completo de los clientes concatenando el nombre y el apellido, podemos hacerlo de la siguiente manera:

```sql
SELECT nombre || ' ' || apellido AS "Nombre Completo", email FROM clientes;
```

En este caso, estamos utilizando el operador de concatenación (`||`) para combinar el nombre y el apellido en una sola columna llamada `Nombre Completo`. Esto nos permite obtener información más útil y personalizada directamente desde la consulta.

Tamién podemos realizar operaciones matemáticas, como sumar, restar, multiplicar o dividir valores de columnas numéricas. Por ejemplo, si tenemos una columna `precio` y queremos calcular el precio con el impuesto del 21%, podemos hacerlo así:

```sql
SELECT precio, precio * 0.21 AS "Precio con Impuestos" FROM productos;
```

Aunque lo veremos más adelante, también podemos utilizar funciones agregadas en la proyección, como `SUM`, `AVG`, `COUNT`, entre otras, para obtener resultados resumidos de nuestros datos.

Por ejemplo, si queremos obtener el total de ventas y el promedio de ventas de una tabla `ventas`, podemos hacerlo de la siguiente manera:

```sql
SELECT SUM(monto) AS "Total de Ventas", AVG(monto) AS "Promedio de Ventas" FROM ventas;
```