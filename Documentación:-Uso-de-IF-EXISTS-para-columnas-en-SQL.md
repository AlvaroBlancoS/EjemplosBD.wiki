# Documentación: Uso de `IF EXISTS` para columnas en SQL

Este documento explica cómo comprobar si una columna existe en una tabla antes de ejecutar acciones sobre ella, usando SQL y `information_schema`.

---

## 1. Introducción

En SQL, al intentar modificar o eliminar una columna que no existe, se produce un error. Para evitar esto, podemos usar `IF EXISTS` junto con `information_schema.columns` para verificar la existencia de la columna antes de realizar cualquier acción.

---

## 2. Sintaxis general

```sql
IF EXISTS (
    SELECT 1
    FROM information_schema.columns
    WHERE table_schema = '<esquema>'
      AND table_name = '<tabla>'
      AND column_name = '<columna>'
)
```

### Explicación:

* `IF EXISTS`: Condición que evalúa si la consulta devuelve al menos una fila.
* `SELECT 1`: No se necesita el contenido real, solo la existencia de la fila.
* `information_schema.columns`: Catálogo del sistema que contiene la metadata de todas las columnas.
* `table_schema`: Esquema de la tabla (por ejemplo, `public` en PostgreSQL).
* `table_name`: Nombre de la tabla que quieres verificar.
* `column_name`: Nombre de la columna que quieres verificar.

---

## 3. Ejemplo práctico en PostgreSQL

```sql
DO $$
BEGIN
    IF EXISTS (
        SELECT 1
        FROM information_schema.columns
        WHERE table_schema = 'public'
          AND table_name = 'empleados'
          AND column_name = 'apellido'
    ) THEN
        ALTER TABLE empleados
        RENAME COLUMN apellido TO apellidos;
    END IF;
END $$;
```

### Explicación del ejemplo:

1. Se verifica si existe la columna `apellido` en la tabla `empleados` dentro del esquema `public`.
2. Si existe, se renombra la columna a `apellidos`.
3. Si no existe, no ocurre nada, evitando errores.

---

## 4. Beneficios

* Evita errores en scripts de migración.
* Permite ejecutar el mismo script múltiples veces sin fallar.
* Facilita la gestión de la base de datos de manera segura.

---

## 5. Referencias

* [[PostgreSQL Documentation: information_schema](https://www.postgresql.org/docs/current/infoschema.html)](https://www.postgresql.org/docs/current/infoschema.html)
* [[SQL ALTER TABLE RENAME COLUMN](https://www.postgresql.org/docs/current/sql-altertable.html)](https://www.postgresql.org/docs/current/sql-altertable.html)