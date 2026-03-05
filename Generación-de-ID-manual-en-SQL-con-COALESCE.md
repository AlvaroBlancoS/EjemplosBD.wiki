# Generación de ID manual en SQL con COALESCE

## Tabla de ejemplo: productos

```sql
CREATE TABLE productos (
    id INTEGER PRIMARY KEY,
    nombre VARCHAR(50),
    precio NUMERIC(10,2)
);
```

## Inserción de productos con id automático

Si la columna `id` **no tiene auto-generación**, podemos usar `COALESCE`:

```sql
INSERT INTO productos (id, nombre, precio)
VALUES (
    COALESCE((SELECT MAX(id) + 1 FROM productos), 1),
    'Nombre del producto',
    0.0
);
```

**Explicación:**

* `MAX(id) + 1` → Calcula el siguiente id disponible.
* `COALESCE(..., 1)` → Si la tabla está vacía (`MAX(id)` = NULL), empieza desde 1.
* Permite mantener ids únicos incluso sin `SERIAL`.

## Ejemplo de inserciones

```sql
INSERT INTO productos (id, nombre, precio)
VALUES (COALESCE((SELECT MAX(id) + 1 FROM productos), 1), 'Camiseta', 19.99);

INSERT INTO productos (id, nombre, precio)
VALUES (COALESCE((SELECT MAX(id) + 1 FROM productos), 1), 'Zapatos', 49.90);

INSERT INTO productos (id, nombre, precio)
VALUES (COALESCE((SELECT MAX(id) + 1 FROM productos), 1), 'Sombrero', 15.50);
```

## Nota importante

* Este método **funciona bien en entornos con pocas inserciones concurrentes**.
* En sistemas con muchas conexiones simultáneas, se recomienda usar **`SERIAL` / `IDENTITY` / secuencias** para garantizar unicidad.
