# Store 
```sql
-- =========================
-- SCHEMA
-- =========================
CREATE SCHEMA IF NOT EXISTS store;

-- =========================
-- TABLE: currency
-- =========================
CREATE TABLE store.currency (
    id SERIAL PRIMARY KEY,
    code VARCHAR(3) NOT NULL UNIQUE,
    currency_name VARCHAR(50) NOT NULL,
    symbol VARCHAR(5) NOT NULL
);

-- =========================
-- TABLE: category
-- =========================
CREATE TABLE store.category (
    id SERIAL PRIMARY KEY,
    category_name VARCHAR(100) NOT NULL
);

-- =========================
-- TABLE: product
-- =========================
CREATE TABLE store.product (
    id SERIAL PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price NUMERIC(10,2) NOT NULL,

    id_category INTEGER NOT NULL,
    id_currency INTEGER NOT NULL,

    CONSTRAINT fk_product_category
        FOREIGN KEY (id_category)
        REFERENCES store.category(id),

    CONSTRAINT fk_product_currency
        FOREIGN KEY (id_currency)
        REFERENCES store.currency(id)
);

-- =========================
-- TABLE: sales
-- =========================
CREATE TABLE store.sales (
    id_sale SERIAL PRIMARY KEY,

    id_product INTEGER NOT NULL,
    quantity INTEGER NOT NULL,

    id_currency INTEGER NOT NULL,
    store_id INTEGER NOT NULL,

    sale_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,

    CONSTRAINT fk_sales_product
        FOREIGN KEY (id_product)
        REFERENCES store.product(id),

    CONSTRAINT fk_sales_currency
        FOREIGN KEY (id_currency)
        REFERENCES store.currency(id)
);

-- =========================
-- INSERT: currency
-- =========================
INSERT INTO store.currency (code, currency_name, symbol)
VALUES
('USD', 'US Dollar', '$'),
('EUR', 'Euro', '€'),
('MXN', 'Mexican Peso', '$');

-- =========================
-- INSERT: category
-- =========================
INSERT INTO store.category (category_name)
VALUES
('Electronics'),
('Books'),
('Home');

-- =========================
-- INSERT: product
-- =========================
INSERT INTO store.product (product_name, price, id_category, id_currency)
VALUES
('Laptop Lenovo', 1200.00, 1, 1),
('Keyboard Mechanical', 150.00, 1, 1),
('SQL Book', 40.00, 2, 2),
('Coffee Maker', 80.00, 3, 2),
('Office Chair', 200.00, 3, 3);

-- =========================
-- INSERT: sales
-- =========================
INSERT INTO store.sales (id_product, quantity, id_currency, store_id)
VALUES
(1, 2, 1, 1),  -- Electronics
(2, 1, 1, 1),  -- Electronics
(3, 5, 2, 1),  -- Books
(4, 3, 2, 1),  -- Home
(5, 4, 3, 1);  -- Home

COMMIT;

BEGIN;
```