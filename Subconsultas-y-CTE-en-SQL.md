# Opción 1: Subconsulta

``` sql
SELECT *
FROM (
    SELECT
        c.name AS name_clients,
        p.name AS name_products
    FROM product p
    INNER JOIN client c
        ON c.product_id = p.client_id
) AS pc
WHERE pc.name_clients = 'Juanito';
```

### Ventajas

-   Permite reutilizar columnas calculadas.
-   Hace consultas complejas más legibles.
-   Permite acceder a las columnas mediante `pc.nombre_columna`.

------------------------------------------------------------------------

# opción 2: CTE (Common Table Expression)

``` sql
WITH pc AS (
    SELECT
        c.name AS name_clients,
        p.name AS name_products
    FROM product p
    INNER JOIN client c
        ON c.product_id = p.client_id
)
SELECT *
FROM pc
WHERE pc.name_clients = 'Juanito';
```

## ¿Cuándo usar una CTE?

-   Consultas largas.
-   Varias subconsultas.
-   Consultas recursivas.
-   Mejorar la legibilidad.

------------------------------------------------------------------------

# Comparativa

  Característica   Subconsulta   CTE
  ---------------- ------------- -----------
  Legibilidad      Buena         Excelente
  Reutilizable     No            Sí
  Muy usada        Sí            Sí

------------------------------------------------------------------------

# Regla para recordar

> Si quieres escribir `pc.nombre_columna`, **`pc` debe ser una tabla o
> una subconsulta con alias**, nunca un alias de varias columnas.

------------------------------------------------------------------------

# Chuleta rápida

``` sql
-- Subconsulta
SELECT *
FROM (
    SELECT ...
) AS alias
WHERE alias.columna = valor;

-- CTE
WITH alias AS (
    SELECT ...
)
SELECT *
FROM alias
WHERE alias.columna = valor;
```
