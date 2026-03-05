# SQL Condicional: Sumando y Extrayendo Categorías

Este documento explica un ejemplo de consulta SQL que realiza sumas condicionales y extrae etiquetas asociadas a diferentes categorías de productos en una tienda.

---

## Consulta SQL Ejemplo

```sql
-- Objetivo: sumar cantidad vendida por categoría y mostrar la moneda
SELECT
    COALESCE(SUM(CASE WHEN c.category_name = 'Electronics' THEN s.quantity END), 0) AS totalElectronics,
    MAX(CASE WHEN c.category_name = 'Electronics' THEN u.currency END) AS electronicsCurrency,
    COALESCE(SUM(CASE WHEN c.category_name = 'Books' THEN s.quantity END), 0) AS totalBooks,
    MAX(CASE WHEN c.category_name = 'Books' THEN u.currency END) AS booksCurrency
FROM sales s
JOIN products p 
    ON p.id = s.product_id
LEFT JOIN categories c 
    ON c.id = p.category_id
LEFT JOIN currency u
    ON u.id = s.currency_id
WHERE s.store_id = 1;
```

---

## Explicación paso a paso

### 1. Agregaciones Condicionales

```sql
COALESCE(SUM(CASE WHEN c.category_name = 'Electronics' THEN s.quantity END), 0) AS totalElectronics
```

* `CASE WHEN ... THEN ... END` → selecciona solo las ventas que cumplen la condición.
* `SUM(...)` → suma la cantidad vendida.
* `COALESCE(..., 0)` → evita valores nulos si no hay ventas.

```sql
MAX(CASE WHEN c.category_name = 'Electronics' THEN u.currency END) AS electronicsCurrency
```

* Extrae la moneda de la venta asociada a la categoría.
* `MAX()` se usa porque solo necesitamos un valor, aunque haya múltiples registros.

### 2. Joins entre Tablas

* `JOIN products p ON p.id = s.product_id` → conecta ventas con productos.
* `LEFT JOIN categories c ON c.id = p.category_id` → trae la categoría del producto.
* `LEFT JOIN currency u ON u.id = s.currency_id` → trae la moneda de la venta.

### 3. Filtro de Datos

```sql
WHERE s.store_id = 1;
```

* Filtra los registros por una tienda específica.

---

## Resumen para apuntes

1. `COALESCE(SUM(...), 0)` → suma condicional y evita valores nulos.
2. `MAX(CASE WHEN ...)` → extrae la etiqueta o unidad asociada.
3. `JOIN` → relaciona tablas de datos.
4. `LEFT JOIN` → permite traer datos aunque falten registros en la tabla relacionada.
5. `WHERE` → filtra por condiciones específicas.

---

Este patrón se puede aplicar a cualquier conjunto de datos donde quieras sumar valores según condiciones y obtener etiquetas o unidades asociadas.
