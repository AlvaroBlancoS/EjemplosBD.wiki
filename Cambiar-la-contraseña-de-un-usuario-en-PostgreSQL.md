# Cambiar la contraseña de un usuario en PostgreSQL

Documentación sencilla: cómo guardar una contraseña **cifrada (hash)** y cómo cambiarla.

---

## 1. Ejemplo de tabla de usuarios

```sql
CREATE TABLE users (
    id            SERIAL PRIMARY KEY,
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(150) NOT NULL UNIQUE,
    password      TEXT         NOT NULL,
    created_date  TIMESTAMP    NOT NULL DEFAULT NOW(),
    updated_date  TIMESTAMP
);
```

### Columnas

| Columna | Tipo | Para qué sirve |
|---|---|---|
| `id` | SERIAL | Número único. Se genera solo (1, 2, 3...). |
| `name` | VARCHAR(100) | Nombre del usuario. |
| `email` | VARCHAR(150) | Correo. Es único y sirve para encontrar al usuario. |
| `password` | TEXT | Contraseña **cifrada** (hash). Nunca en texto plano. |
| `created_date` | TIMESTAMP | Fecha de creación. Se rellena sola. |
| `updated_date` | TIMESTAMP | Fecha del último cambio. |

### Notas

- La tabla se llama `users` (con **s**) porque `user` es una **palabra reservada** de PostgreSQL y da problemas.
- Se añade `email` porque el `UPDATE` de este documento busca al usuario por email.
- Se corrigen los nombres `created_data` / `udated_data` a `created_date` / `updated_date`.

### Insertar un usuario de prueba

```sql
INSERT INTO users (name, email, password)
VALUES ('Ana', 'ana@correo.com', crypt('hola123', gen_salt('bf', 10)));
```

---

## 2. Cambiar la contraseña y guardarla cifrada

### Paso 1: activar la extensión `pgcrypto`

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

- `pgcrypto` tiene las funciones de cifrado.
- `IF NOT EXISTS` evita error si ya estaba activada.
- Se hace **una sola vez por base de datos**.

### Paso 2: cambiar la contraseña

```sql
UPDATE users
   SET password     = crypt('nueva_password', gen_salt('bf', 10)),
       updated_date = NOW()
 WHERE email = 'ana@correo.com';
```

### Qué hace cada parte

| Parte | Qué hace |
|---|---|
| `gen_salt('bf', 10)` | Crea un **salt**: texto aleatorio que hace único cada hash. `bf` = Blowfish (bcrypt). `10` = coste (cuántas veces se repite el cálculo). |
| `crypt(password, salt)` | Mezcla la contraseña con el salt y devuelve el **hash**. |
| `updated_date = NOW()` | Guarda la fecha y hora del cambio. |
| `WHERE email = ...` | Solo cambia al usuario con ese email. **Nunca olvides el `WHERE`**, o cambias la contraseña de todos. |

### Cómo se ve en la base de datos

```
$2a$10$Xk3jQ9...  (60 caracteres)
```

- Si guardas dos veces la misma contraseña, el hash será **distinto**. Es normal: el salt es aleatorio.
- El hash **no se puede descifrar**. Solo se puede comprobar si una contraseña coincide.

---

## 3. Comprobar la contraseña (login)

```sql
SELECT id, name
  FROM users
 WHERE email = 'ana@correo.com'
   AND password = crypt('nueva_password', password);
```

- Si devuelve una fila: la contraseña es **correcta**.
- Si no devuelve nada: es **incorrecta**.
- Se usa el hash guardado como salt, porque el salt ya va dentro del hash.

---

## 4. Uso desde un programa (variables)

En una aplicación, la contraseña y el email llegan como variables:

```sql
UPDATE users
   SET password     = crypt(${changePassword}, gen_salt('bf', 10)),
       updated_date = NOW()
 WHERE email = ${addEmail};
```

- `${changePassword}`: la nueva contraseña.
- `${addEmail}`: el email del usuario.

> **Seguridad:** usa **parámetros preparados** (`?` o `:nombre`, según tu librería). No pegues texto directamente en la consulta, o alguien puede hacer una **inyección SQL**.

---

## 5. Resumen rápido

1. Activar `pgcrypto` (una vez).
2. Guardar con `crypt(password, gen_salt('bf', 10))`.
3. Comprobar con `crypt(password_escrita, password_guardada)`.
4. Usar parámetros preparados.
5. Coste recomendado: **10 o 12**.
