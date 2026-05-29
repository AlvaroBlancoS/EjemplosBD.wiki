Antes que nada, dejo la lista de las tablas para practicar y debes escoger en store para practicar: [Lista de las tablas](https://github.com/AlvaroBlancoS/EjemplosBD/wiki/Lista-de-las-tablas)

## Introducción

`INSERT INTO` se utiliza para agregar nuevos registros a una tabla.

Es una de las operaciones fundamentales en SQL junto con:

- `SELECT`
- `UPDATE`
- `DELETE`

---

# 1. INSERT INTO básico

## Sintaxis

```sql
INSERT INTO tabla (columna1, columna2)
VALUES (valor1, valor2);
```

---

## Ejemplo práctico

Usando la tabla:

```sql
store.category
```

Ejemplo:

```sql
INSERT INTO store.category (category_name)
VALUES
('Gaming'),
('Sports'),
('Music');
```

---

## ¿Qué sucede?

Se insertan tres nuevos registros en la tabla.

Resultado esperado:

| id | category_name |
|---|---|
| 1 | Electronics |
| 2 | Books |
| 3 | Home |
| 4 | Gaming |
| 5 | Sports |
| 6 | Music |

---

# 2. INSERT evitando duplicados

En muchos escenarios necesitamos insertar información solamente si no existe previamente.

Para esto se utiliza:

```sql
WHERE NOT EXISTS
```

---

# 3. INSERT INTO + SELECT + NOT EXISTS

## Sintaxis

```sql
INSERT INTO tabla (columna)
SELECT valor
WHERE NOT EXISTS (
    SELECT 1
    FROM tabla
    WHERE condicion
);
```

---

## Ejemplo práctico

```sql
INSERT INTO store.category (category_name)
SELECT 'Electronics'
WHERE NOT EXISTS (
    SELECT 1
    FROM store.category
    WHERE category_name = 'Electronics'
);
```

---

# 4. Explicación paso a paso

## Paso 1

```sql
SELECT 'Electronics'
```

Genera una fila temporal con ese valor.

---

## Paso 2

```sql
WHERE NOT EXISTS (...)
```

Pregunta:

> ¿Existe ya un registro con ese valor?

---

## Paso 3

```sql
SELECT 1
FROM store.category
WHERE category_name = 'Electronics'
```

Busca coincidencias.

---

# 5. Resultado lógico

## Si existe

```text
EXISTS = TRUE
NOT EXISTS = FALSE
```

→ No inserta nada.

---

## Si no existe

```text
EXISTS = FALSE
NOT EXISTS = TRUE
```

→ Inserta el registro.

---

# 6. ¿Por qué se usa SELECT 1?

Porque solamente interesa validar existencia.

No importa el contenido de las columnas.

Por rendimiento y claridad normalmente se utiliza:

```sql
SELECT 1
```

aunque también funcionaría:

```sql
SELECT *
```

---

# 7. Casos de uso comunes

Este patrón es muy utilizado en:

- Seeds de datos
- Scripts idempotentes
- Migraciones
- ETL
- Catálogos
- Tablas maestras
- Configuraciones iniciales

---

# 8. Ejemplo real con productos

```sql
INSERT INTO store.product
(
    product_name,
    price,
    id_category,
    id_currency
)
SELECT
    'Mouse Wireless',
    35.00,
    1,
    1
WHERE NOT EXISTS (
    SELECT 1
    FROM store.product
    WHERE product_name = 'Mouse Wireless'
);
```

---

# 9. Ventajas

| Método | Ventaja |
|---|---|
| INSERT normal | Simple y directo |
| INSERT + NOT EXISTS | Evita duplicados |

---

# 10. Recomendación práctica

Usa:

## INSERT normal

Cuando:
- sabes que el registro no existe
- quieres insertar siempre

---

## INSERT con NOT EXISTS

Cuando:
- el script puede ejecutarse varias veces
- quieres evitar duplicados
- trabajas con datos maestros

---

# Resumen

## INSERT básico

```sql
INSERT INTO tabla VALUES (...);
```

Inserta siempre.

---

## INSERT protegido

```sql
INSERT INTO tabla
SELECT ...
WHERE NOT EXISTS (...);
```

Inserta solamente si el registro no existe.
