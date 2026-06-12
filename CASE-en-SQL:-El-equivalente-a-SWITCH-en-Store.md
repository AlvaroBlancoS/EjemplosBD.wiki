# Introducción
Antes que nada, dejo la lista de las tablas para practicar y debes escoger en store para practicar: [Lista de las tablas](https://github.com/AlvaroBlancoS/EjemplosBD/wiki/Lista-de-las-tablas)

En muchos lenguajes de programación como Java, C# o JavaScript existe la estructura `switch`, que permite ejecutar diferentes acciones según el valor de una variable.

En SQL no existe una instrucción `switch` como tal, pero se utiliza la expresión `CASE`, que cumple una función equivalente y permite devolver distintos resultados según una condición.

---

# Sintaxis básica

```sql
CASE columna
    WHEN valor1 THEN resultado1
    WHEN valor2 THEN resultado2
    ELSE resultado_por_defecto
END
```

### Equivalencia conceptual

```javascript
switch(categoryId) {
    case 1:
        return "Electronics";
    case 2:
        return "Books";
    case 3:
        return "Home";
    default:
        return "Other";
}
```

En SQL:

```sql
CASE categoryId
    WHEN 1 THEN 'Electronics'
    WHEN 2 THEN 'Books'
    WHEN 3 THEN 'Home'
    ELSE 'Other'
END
```

---

# Ejemplo 1: Traducción de categorías

Supongamos que la tabla `product` almacena únicamente el identificador de la categoría.

```sql
SELECT
    p.product_name,
    CASE p.id_category
        WHEN 1 THEN 'Electronics'
        WHEN 2 THEN 'Books'
        WHEN 3 THEN 'Home'
        ELSE 'Other'
    END AS category_description
FROM store.product p;
```

## ¿Qué hace esta consulta?

Para cada producto:

1. Lee el valor de `id_category`.
2. Evalúa cada condición `WHEN`.
3. Devuelve el texto asociado al valor encontrado.
4. Si no encuentra coincidencias, devuelve el valor definido en `ELSE`.

### Resultado esperado

| product_name | category_description |
|-------------|----------------------|
| Laptop      | Electronics          |
| Novel       | Books                |
| Sofa        | Home                 |
| Unknown     | Other                |

---

# Ejemplo 2: Clasificación por rangos de precio

La expresión `CASE` también permite evaluar condiciones complejas utilizando operadores lógicos.

```sql
SELECT
    product_name,
    price,
    CASE
        WHEN price < 100 THEN 'Cheap'
        WHEN price BETWEEN 100 AND 500 THEN 'Medium'
        ELSE 'Expensive'
    END AS price_range
FROM store.product;
```

## ¿Qué hace esta consulta?

Clasifica cada producto según su precio:

| Condición | Resultado |
|------------|------------|
| Menor que 100 | Cheap |
| Entre 100 y 500 | Medium |
| Mayor que 500 | Expensive |

### Resultado esperado

| product_name | price | price_range |
|-------------|--------|-------------|
| Mouse       | 25     | Cheap |
| Monitor     | 250    | Medium |
| Laptop      | 1200   | Expensive |

---

# CASE Simple vs CASE Condicional

Existen dos formas principales de utilizar `CASE`.

## CASE Simple

Compara un valor contra una lista de opciones.

```sql
CASE status
    WHEN 'A' THEN 'Active'
    WHEN 'I' THEN 'Inactive'
    ELSE 'Unknown'
END
```

Ideal cuando se compara una única columna.

---

## CASE Condicional

Permite utilizar expresiones booleanas complejas.

```sql
CASE
    WHEN score >= 90 THEN 'Excellent'
    WHEN score >= 70 THEN 'Good'
    WHEN score >= 50 THEN 'Pass'
    ELSE 'Fail'
END
```

Ideal para reglas de negocio y clasificación de datos.

---

# Buenas prácticas

✅ Utilizar nombres descriptivos mediante `AS`.

```sql
CASE ...
END AS customer_status
```

✅ Incluir siempre un bloque `ELSE`.

```sql
ELSE 'Unknown'
```

✅ Utilizar el formato condicional cuando existan rangos o expresiones complejas.

---

# Resumen

La expresión `CASE` es el mecanismo estándar de SQL para implementar lógica condicional similar a un `switch`.

Permite:

- Traducir códigos a descripciones.
- Clasificar registros.
- Aplicar reglas de negocio.
- Generar columnas calculadas dinámicamente.
- Mejorar la legibilidad de las consultas.

En términos prácticos:

```text
switch (Java/C#/JavaScript)
        ↓
CASE (SQL)
```