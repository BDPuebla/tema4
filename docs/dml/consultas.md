# Consultas

Las consultas en SQL son sentencias que permiten recuperar datos de una base de datos. Se utilizan principalmente con la instrucción SELECT para obtener información de una o varias tablas.

Por ejemplo, para obtener todos los registros de una tabla llamada "clientes", se puede utilizar la siguiente consulta:

```sql
SELECT * FROM clientes;
```

Recuperar los datos correctos de una base de datos es fundamental para el análisis y la toma de decisiones. Las consultas pueden ser simples, como la anterior, o más complejas, involucrando múltiples tablas, condiciones y funciones agregadas.

Es importante también considerar el uso de filtros y condiciones para obtener los datos especificcos que se necesiten. Además, el uso de índices y optimización de consultas puede mejorar significativamente el rendimiento de las mismas, especialmente en bases de datos grandes.

Por ejemplo:

```sql
-- Obtener los clientes con un apellido específico
SELECT * FROM clientes WHERE apellido = 'Pérez';
```

También se pueden realizar consultas que involucren varias tablas mediante el uso de JOINs, lo que permite combinar datos relacionados de diferentes tablas en una sola consulta.

```sql
-- Obtener los pedidos realizados por un cliente específico
SELECT pedidos.id, pedidos.fecha, clientes.nombre, clientes.apellido
FROM pedidos
JOIN clientes ON pedidos.cliente_id = clientes.id
WHERE clientes.apellido = 'Pérez';
```

Más adelante, se explorarán técnicas avanzadas de consultas, incluyendo subconsultas, funciones agregadas y agrupamiento de resultados, que son esenciales para realizar análisis más complejos y obtener información valiosa a partir de los datos almacenados en la base de datos.