# Introducción

Cuando trabajamos con una base de datos ya existente o muy grande, es habitual preguntarse:

- ¿Qué claves primarias tiene una tabla?
- ¿Qué claves foráneas existen?
- ¿Qué tablas dependen de otra?
- ¿Qué restricciones tiene una tabla?

PostgreSQL ofrece un esquema especial llamado **`information_schema`**, que contiene información sobre todos los objetos de la base de datos.

Gracias a él podemos consultar:

- Tablas
- Columnas
- Restricciones
- Claves primarias
- Claves foráneas
- Índices
- Vistas
- etc.

---

# ¿Qué es `information_schema`?

`information_schema` es un conjunto de vistas estándar SQL que contienen metadatos de la base de datos.

No almacena los datos de las tablas, sino información sobre su estructura.

Por ejemplo:

```sql
SELECT *
FROM information_schema.tables;
```

Devuelve todas las tablas existentes.

---

# Consultar las restricciones de una tabla

Consulta:

```sql
SELECT *
FROM information_schema.constraint_column_usage
WHERE table_name = 'product';
```

## ¿Qué hace?

Muestra todas las restricciones asociadas a una tabla.

Por ejemplo, supongamos esta tabla:

```sql
CREATE TABLE product (
    id BIGSERIAL PRIMARY KEY,
    category_id BIGINT REFERENCES category(id),
    name VARCHAR(100)
);
```

La consulta podría devolver:

| table_name | column_name | constraint_name |
|------------|-------------|-----------------|
| product | id | product_pkey |
| product | category_id | product_category_id_fkey |

---

## ¿Qué significa?

La tabla tiene dos restricciones.

### Clave primaria

```
product
---------
id
```

```
product_pkey
```

La columna **id** es la clave primaria.

---

### Clave foránea

```
product.category_id
            │
            ▼
category.id
```

La columna **category_id** referencia a la tabla **category**.

---

# ¿Qué es `constraint_column_usage`?

Esta vista indica:

> ¿Qué columnas participan en una restricción?

Puede mostrar restricciones como:

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- CHECK

Es una de las vistas más útiles para inspeccionar la estructura de una base de datos.

---

# Consultar todas las claves foráneas que apuntan a una tabla

Consulta:

```sql
SELECT
    tc.table_schema,
    tc.table_name,
    kcu.column_name,
    ccu.table_schema AS foreign_table_schema,
    ccu.table_name AS foreign_table_name,
    ccu.column_name AS foreign_column_name
FROM information_schema.table_constraints AS tc
JOIN information_schema.key_column_usage AS kcu
    ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage AS ccu
    ON ccu.constraint_name = tc.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY'
AND ccu.table_name = 'category';
```

Esta consulta permite descubrir qué tablas tienen una clave foránea hacia una tabla determinada.

Es una de las consultas más útiles para analizar bases de datos existentes.

---

# Explicación paso a paso

## 1. table_constraints

```sql
information_schema.table_constraints
```

Contiene todas las restricciones.

Ejemplo:

| constraint_name | constraint_type | table_name |
|-----------------|-----------------|------------|
| product_pkey | PRIMARY KEY | product |
| product_category_id_fkey | FOREIGN KEY | product |

---

## 2. key_column_usage

```sql
information_schema.key_column_usage
```

Indica qué columna utiliza cada restricción.

Ejemplo:

| constraint_name | column_name |
|-----------------|------------|
| product_category_id_fkey | category_id |

---

## 3. constraint_column_usage

```sql
information_schema.constraint_column_usage
```

Indica la tabla y columna referenciada por la clave foránea.

Ejemplo:

| constraint_name | table_name | column_name |
|-----------------|------------|------------|
| product_category_id_fkey | category | id |

---

# ¿Qué consigue el JOIN?

Supongamos estas tablas:

```
category
---------
id

product
---------
id
category_id
```

Existe la relación:

```
product.category_id
        │
        ▼
category.id
```

Después del JOIN obtenemos:

| table_name | column_name | foreign_table_name | foreign_column_name |
|------------|------------|--------------------|---------------------|
| product | category_id | category | id |

Es decir:

```
product.category_id
        │
        ▼
category.id
```

Toda la información queda reunida en una única consulta.

---

# ¿Por qué se filtra por FOREIGN KEY?

```sql
WHERE tc.constraint_type = 'FOREIGN KEY'
```

Porque solamente interesan las relaciones entre tablas.

Se ignoran restricciones como:

- PRIMARY KEY
- UNIQUE
- CHECK

---

# ¿Qué significa?

```sql
AND ccu.table_name = 'category'
```

Aquí se indica la tabla referenciada.

Si cambiamos por:

```sql
AND ccu.table_name = 'country'
```

La consulta mostrará todas las tablas que tengan una clave foránea hacia **country**.

---

# Ejemplo completo

Supongamos la siguiente base de datos:

```
category
---------
id

product
---------
id
category_id

stock
---------
id
category_id

offer
---------
id
category_id
```

Relaciones:

```
product.category_id ─────────► category.id

stock.category_id ───────────► category.id

offer.category_id ───────────► category.id
```

La consulta devolvería:

| Tabla | Columna | Referencia |
|--------|---------|------------|
| product | category_id | category.id |
| stock | category_id | category.id |
| offer | category_id | category.id |

Lo que significa que las tres tablas dependen de **category**.

---

# Casos de uso

Estas consultas son muy útiles para:

## Conocer dependencias

Antes de eliminar una tabla.

```
¿Quién depende de esta tabla?
```

---

## Eliminar registros

Antes de borrar un registro podemos comprobar si existen claves foráneas que lo estén utilizando.

---

## Documentar una base de datos

Permite generar automáticamente la documentación de relaciones.

---

## Analizar una base de datos desconocida

Muy útil cuando heredamos un proyecto.

---

## Crear diagramas entidad-relación (ERD)

Muchas herramientas utilizan consultas similares para construir automáticamente el diagrama de la base de datos.

---

# Resumen

## Primera consulta

```sql
SELECT *
FROM information_schema.constraint_column_usage
WHERE table_name = 'product';
```

Sirve para conocer todas las restricciones asociadas a una tabla.

---

## Segunda consulta

```sql
SELECT
    tc.table_schema,
    tc.table_name,
    kcu.column_name,
    ccu.table_schema AS foreign_table_schema,
    ccu.table_name AS foreign_table_name,
    ccu.column_name AS foreign_column_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage ccu
    ON tc.constraint_name = ccu.constraint_name
WHERE tc.constraint_type = 'FOREIGN KEY'
AND ccu.table_name = 'category';
```

Sirve para descubrir todas las tablas que tienen una clave foránea hacia una tabla determinada.

Es una consulta imprescindible cuando se trabaja con bases de datos grandes o proyectos heredados.

---

# Conclusiones

Las vistas del esquema `information_schema` son una herramienta fundamental para inspeccionar la estructura de una base de datos sin necesidad de consultar directamente las tablas del sistema de PostgreSQL.

Dominar estas consultas facilita tareas como:

- Comprender relaciones entre tablas.
- Analizar dependencias.
- Generar documentación.
- Evitar errores al eliminar tablas o registros.
- Mantener proyectos grandes de forma segura.

Son consultas muy utilizadas por administradores de bases de datos (DBA) y desarrolladores backend.