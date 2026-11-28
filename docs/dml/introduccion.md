# El Lenguaje de Manipulación de Datos (DML)

El Lenguaje de Manipulación de Datos (DML) es un subconjunto del Lenguaje de Consulta Estructurado (SQL) que se utiliza para interactuar con bases de datos relacionales. A través del DML, los usuarios pueden realizar operaciones como insertar, actualizar, eliminar y consultar datos dentro de las tablas de una base de datos.

Este tipo de sentencias son fundamentales para la gestión de datos, ya que permiten a los usuarios modificar y recuperar información de manera eficiente.

A diferencia de las sentencias DDL (Data Definition Language), que se utilizan para definir y modificar la estructura de las tablas y otros objetos de la base de datos, las sentencias DML se centran en la manipulación de los datos almacenados en esas estructuras.

A continuación, se muestran algunos ejemplos de las operaciones más comunes que se pueden realizar con DML:

```sql
-- Insertar un nuevo registro en la tabla "clientes"
INSERT INTO clientes (nombre, apellido, email) VALUES ('Juan', 'Pérez', 'juan.perez@example.com');

-- Actualizar un registro existente en la tabla "clientes"
UPDATE clientes SET email = 'juan.perez.nuevo@example.com' WHERE nombre = 'Juan' AND apellido = 'Pérez';

-- Eliminar un registro de la tabla "clientes"
DELETE FROM clientes WHERE nombre = 'Juan' AND apellido = 'Pérez';

-- Consultar todos los registros de la tabla "clientes"
SELECT * FROM clientes;
```

En este tema nos centraremos en estas últimas operaciones, ya que son las más utilizadas en la manipulación de datos dentro de una base de datos relacional. A través de ejemplos prácticos, se demostrará cómo utilizar cada una de estas sentencias DML para realizar tareas comunes en la gestión de datos.

