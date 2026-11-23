
# Introducción
> **Idea corta:** evitar filas duplicadas para poder ejecutar un script muchas veces sin errores.

# Índice

1. [Cuándo usarlo](#cuándo-usarlo)
2. [Patrón INSERT ... SELECT ... WHERE NOT EXISTS](#patrón-insert--select--where-not-exists)
3. [Alternativa corta: ON CONFLICT](#alternativa-corta-on-conflict)
4. [Mostrar un mensaje si ya existe](#mostrar-un-mensaje-si-ya-existe)
5. [Varias filas a la vez](#varias-filas-a-la-vez)
6. [Qué método elegir](#qué-método-elegir)
7. [Errores comunes](#errores-comunes)

---

# Cuándo usarlo

- Scripts de datos iniciales (catálogos, roles, configuración).
- Migraciones que se pueden ejecutar más de una vez.
- Cargas de datos donde no quieres duplicados.

---

# Patrón INSERT ... SELECT ... WHERE NOT EXISTS

```sql
INSERT INTO usuarios (id, nombre)
SELECT v.id, v.nombre
FROM (VALUES (1, 'Ana')) AS v(id, nombre)
WHERE NOT EXISTS (
    SELECT 1 FROM usuarios u WHERE u.id = v.id
);
```

## Qué hace cada parte

| Parte | Para qué sirve |
|---|---|
| `VALUES (1, 'Ana')` | Crea una "tabla temporal" con tus datos |
| `AS v(id, nombre)` | Pone nombre a la tabla (`v`) y a las columnas |
| `NOT EXISTS (...)` | Pregunta: "¿ya existe este id?" |
| `SELECT 1` | Solo importa si hay fila o no, no el contenido |
| `WHERE ...` | Si ya existe, no inserta nada |

## Por qué se hace así

Un `INSERT ... VALUES` normal **no permite `WHERE`**. Por eso el `VALUES` se convierte en un `SELECT`, que sí permite filtrar.

- **Primera ejecución:** el id no existe → se inserta.
- **Segunda ejecución:** el id ya existe → no se hace nada.

> Este patrón funciona también en Oracle y MySQL (con pequeños cambios). Sirve cuando la condición **no** es una clave única.

---

# Alternativa corta: ON CONFLICT

```sql
INSERT INTO usuarios (id, nombre)
VALUES (1, 'Ana')
ON CONFLICT (id) DO NOTHING;
```

- Necesita que `id` sea **clave primaria** o tenga **índice único**.
- Es más corta y más segura si dos procesos insertan a la vez.
- Solo existe en PostgreSQL (y alguna otra base de datos), no en todas.

## Actualizar si ya existe (upsert)

```sql
INSERT INTO usuarios (id, nombre)
VALUES (1, 'Ana María')
ON CONFLICT (id) DO UPDATE
SET nombre = EXCLUDED.nombre;
```

`EXCLUDED` es la fila nueva que se intentó insertar.

---

# Mostrar un mensaje si ya existe

## Opción 1: dejar que la base de datos dé el error

Si `id` es clave primaria, un `INSERT` normal falla solo:

```sql
INSERT INTO usuarios (id, nombre) VALUES (1, 'Ana');
-- ERROR: duplicate key value violates unique constraint
```

Es lo más simple, pero el mensaje es técnico.

## Opción 2: tu propio mensaje y parar el script

```sql
DO $$
BEGIN
    IF EXISTS (SELECT 1 FROM usuarios WHERE id = 1) THEN
        RAISE EXCEPTION 'El usuario con id % ya existe', 1;
    END IF;

    INSERT INTO usuarios (id, nombre) VALUES (1, 'Ana');
END $$;
```

- Si existe → se detiene y muestra tu mensaje.
- Si no existe → inserta.

## Opción 3: solo avisar y seguir

```sql
DO $$
BEGIN
    IF EXISTS (SELECT 1 FROM usuarios WHERE id = 1) THEN
        RAISE NOTICE 'El usuario % ya existe, no se inserta', 1;
    ELSE
        INSERT INTO usuarios (id, nombre) VALUES (1, 'Ana');
    END IF;
END $$;
```

El mensaje se muestra y el script **continúa**.

### Resumen de mensajes

| Quieres... | Usa |
|---|---|
| Que pare con error | `RAISE EXCEPTION` |
| Solo avisar y seguir | `RAISE NOTICE` |
| Silencio total | `ON CONFLICT DO NOTHING` |

> En Oracle (PL/SQL) sería `RAISE_APPLICATION_ERROR(-20001, 'mensaje')`.

---

# Varias filas a la vez

Con `NOT EXISTS`:

```sql
INSERT INTO usuarios (id, nombre)
SELECT v.id, v.nombre
FROM (VALUES
    (1, 'Ana'),
    (2, 'Luis'),
    (3, 'Marta')
) AS v(id, nombre)
WHERE NOT EXISTS (
    SELECT 1 FROM usuarios u WHERE u.id = v.id
);
```

Con `ON CONFLICT`:

```sql
INSERT INTO usuarios (id, nombre)
VALUES
    (1, 'Ana'),
    (2, 'Luis'),
    (3, 'Marta')
ON CONFLICT (id) DO NOTHING;
```

Solo se insertan las filas que faltan. Las que ya existen se ignoran.

---

# Qué método elegir

| Situación | Recomendado |
|---|---|
| `id` es clave primaria o único | `ON CONFLICT DO NOTHING` |
| La condición no es una clave única | `WHERE NOT EXISTS` |
| Debe funcionar también en Oracle o MySQL | `WHERE NOT EXISTS` |
| Quieres mensaje de error propio | `DO $$ ... RAISE EXCEPTION` |
| Quieres actualizar si existe | `ON CONFLICT DO UPDATE` |

---

# Errores comunes

- **`ON CONFLICT` sin índice único:** da error, porque PostgreSQL no sabe qué columna comparar.
- **`NOT EXISTS` sin índice único:** si dos procesos insertan a la vez, pueden colarse duplicados.
- **Olvidar el alias:** `AS v(id, nombre)` es obligatorio para poder usar `v.id`.
- **Tipos de dato:** si `VALUES` da problemas de tipo, añade un cast: `(VALUES (1, 'Ana'::text))`.

---

# Referencias

- [INSERT (PostgreSQL)](https://www.postgresql.org/docs/current/sql-insert.html)
- [Errores y mensajes: RAISE](https://www.postgresql.org/docs/current/plpgsql-errors-and-messages.html)
