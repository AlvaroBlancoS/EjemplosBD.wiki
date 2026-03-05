# Uso de AUTO INCREMENT / SERIAL / IDENTITY en SQL

## Introducción

Las columnas de tipo **AUTO INCREMENT**, **SERIAL** o **IDENTITY** permiten que la base de datos genere automáticamente un valor único para cada fila insertada, generalmente usado como clave primaria (`id`).

## Ejemplo en PostgreSQL (SERIAL)

```sql
CREATE TABLE usuarios (
    id SERIAL PRIMARY KEY,
    nombre VARCHAR(50)
);
```

### Inserciones

```sql
-- No es necesario especificar el id
INSERT INTO usuarios (nombre) VALUES ('Ana');
INSERT INTO usuarios (nombre) VALUES ('Luis');

-- La base de datos genera ids: 1, 2, ...
```

### Inserción manual de id (opcional)

```sql
INSERT INTO usuarios (id, nombre) VALUES (10, 'Carlos');
```

> Nota: Si se inserta un valor manual, asegúrate de que sea único para no generar conflicto con el auto-incremento.

## Ejemplo en MySQL (AUTO_INCREMENT)

```sql
CREATE TABLE usuarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(50)
);

INSERT INTO usuarios (nombre) VALUES ('Ana');  -- id = 1
INSERT INTO usuarios (nombre) VALUES ('Luis'); -- id = 2
```

## Ejemplo en SQL Server (IDENTITY)

```sql
CREATE TABLE usuarios (
    id INT IDENTITY(1,1) PRIMARY KEY,
    nombre NVARCHAR(50)
);

INSERT INTO usuarios (nombre) VALUES ('Ana'); -- id = 1
INSERT INTO usuarios (nombre) VALUES ('Luis'); -- id = 2
```

## Resumen

* **Ventaja:** La base de datos asegura unicidad y secuencia sin intervención manual.
* **Uso:** Ideal para columnas `id` de tipo entero. No se recomienda insertar manualmente a menos que sea necesario.
* **Tipos según DB:**

  * PostgreSQL → SERIAL / BIGSERIAL
  * MySQL → AUTO_INC
