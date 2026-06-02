# Introducción

PostgreSQL ofrece varias formas de obtener información sobre las columnas de una tabla.

# 1. information_schema

```sql
SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'mi_tabla'
ORDER BY ordinal_position;
```

# 2. pg_catalog

```sql
SELECT attname AS column_name,
       format_type(atttypid, atttypmod) AS data_type
FROM pg_attribute
WHERE attrelid = 'mi_tabla'::regclass
  AND attnum > 0
  AND NOT attisdropped
ORDER BY attnum;
```

# 3. psql

```sql
\d mi_tabla
\d+ mi_tabla
```

# Detectar espacios en datos

```sql
SELECT *
FROM mi_tabla
WHERE nombre <> TRIM(nombre);
```

# Obtener columnas dinámicamente

```sql
SELECT column_name
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'mi_tabla';
```
