
# ONEELIA POS
## Stage 2.1 – Products & Inventory Database Schema

Version: 1.0
Status: Design Draft

---

## 1. General Database Standards

- Database Engine: MySQL InnoDB
- Internal Primary Keys: BIGINT UNSIGNED
- Monetary Values: DECIMAL(18,2)
- Inventory Quantities: DECIMAL(18,3)
- Timestamps: DATETIME
- Character Set: utf8mb4
- All business-owned tables must include business_id.
- All tenant relationships must be protected by database constraints and server-side authorization.

## 2. Categories

Table: categories

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| name | VARCHAR(150) | Required |
| is_active | BOOLEAN | Default TRUE |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Unique:
- business_id + name

## 3. Brands

Table: brands

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| name | VARCHAR(150) | Required |
| is_active | BOOLEAN | Default TRUE |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Unique:
- business_id + name

## 4. Units

Table: units

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| name | VARCHAR(100) | Required |
| abbreviation | VARCHAR(20) | Required |
| is_active | BOOLEAN | Default TRUE |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Unique:
- business_id + name
- business_id + abbreviation

Examples:
- Piece (pc)
- Kilogram (kg)
- Gram (g)
- Litre (L)
- Box (box)

## 5. Products

Table: products

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| category_id | BIGINT UNSIGNED | Nullable |
| brand_id | BIGINT UNSIGNED | Nullable |
| name | VARCHAR(200) | Required |
| description | TEXT | Nullable |
| has_variants | BOOLEAN | Default FALSE |
| is_active | BOOLEAN | Default TRUE |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Indexes:
- business_id + name
- business_id + category_id
- business_id + brand_id

## 6. Product Variants

Table: product_variants

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| product_id | BIGINT UNSIGNED | Foreign Key |
| unit_id | BIGINT UNSIGNED | Foreign Key |
| variant_name | VARCHAR(150) | Required |
| sku | VARCHAR(100) | Required |
| cost_price | DECIMAL(18,2) | Default 0 |
| selling_price | DECIMAL(18,2) | Default 0 |
| reorder_level | DECIMAL(18,3) | Default 0 |
| is_active | BOOLEAN | Default TRUE |
| is_default | BOOLEAN | Default FALSE |
| default_product_id | BIGINT UNSIGNED | Generated, nullable |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Unique:
- business_id + sku
- business_id + id

A product must have at least one variant.

For products without options, the application automatically creates one Default Variant.

The Default Variant is a normal product variant and supports SKU, barcode, pricing and stock.

Each product can have only one Default Variant.

Database enforcement:
- Use a generated nullable column named default_product_id.
- When is_default = TRUE, default_product_id stores product_id.
- When is_default = FALSE, default_product_id stores NULL.
- Add a UNIQUE constraint on business_id + default_product_id.
- This allows multiple non-default variants while preventing multiple default variants for the same product.

Generated column definition:

default_product_id:
CASE WHEN is_default = TRUE THEN product_id ELSE NULL END

Unique index:
business_id + default_product_id

This ensures only one Default Variant per product.

The application must also ensure that every product has at least one variant.

## 7. Product Barcodes

Table: product_barcodes

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| product_variant_id | BIGINT UNSIGNED | Foreign Key |
| barcode | VARCHAR(100) | Required |
| barcode_type | VARCHAR(30) | Required |
| is_primary | BOOLEAN | Default FALSE |
| primary_variant_id | BIGINT UNSIGNED | Generated, nullable |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Barcode Types:
- manufacturer
- supplier
- internal

Unique:
- business_id + barcode


One product variant can have multiple barcodes.

Each barcode must be unique within its business.

Each product variant can have only one primary barcode.

Database enforcement:
- Add a generated nullable column named primary_variant_id.
- When is_primary = TRUE, primary_variant_id stores product_variant_id.
- When is_primary = FALSE, primary_variant_id stores NULL.
- Add a UNIQUE constraint on business_id + primary_variant_id.
- This permits multiple non-primary barcodes while preventing duplicate primary barcodes for one variant.

Generated column definition:

primary_variant_id:
CASE WHEN is_primary = TRUE THEN product_variant_id ELSE NULL END

Unique index:
business_id + primary_variant_id

This ensures only one Primary Barcode per product variant.

Application validation:
- When a primary barcode is assigned, any previous primary barcode for that variant must be safely replaced.
- A barcode must belong to a variant in the same business.
- Barcode values must be normalized before duplicate checking.

## 8. Warehouses

Table: warehouses

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| branch_id | BIGINT UNSIGNED | Foreign Key |
| name | VARCHAR(150) | Required |
| is_active | BOOLEAN | Default TRUE |
| created_at | DATETIME | Nullable |
| updated_at | DATETIME | Nullable |

Unique:
- business_id + branch_id + name

A branch can have multiple warehouses.

## 9. Inventory Balances

Table: inventory_balances

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| warehouse_id | BIGINT UNSIGNED | Foreign Key |
| product_variant_id | BIGINT UNSIGNED | Foreign Key |
| quantity | DECIMAL(18,3) | Default 0 |
| updated_at | DATETIME | Required |

Unique:
- business_id + warehouse_id + product_variant_id

This table stores the current stock balance.

## 10. Stock Movements

Table: stock_movements

| Field | Data Type | Rules |
|---|---|---|
| id | BIGINT UNSIGNED | Primary Key |
| business_id | BIGINT UNSIGNED | Foreign Key |
| warehouse_id | BIGINT UNSIGNED | Foreign Key |
| product_variant_id | BIGINT UNSIGNED | Foreign Key |
| movement_type | VARCHAR(30) | Required |
| quantity | DECIMAL(18,3) | Required |
| unit_cost | DECIMAL(18,2) | Default 0 |
| reference_type | VARCHAR(50) | Nullable |
| reference_id | BIGINT UNSIGNED | Nullable |
| notes | TEXT | Nullable |
| created_at | DATETIME | Required |

Movement Types:
- opening_stock
- purchase
- sale
- sales_return
- purchase_return
- adjustment
- transfer_in
- transfer_out

Positive quantity increases stock.
Negative quantity decreases stock.

Stock movement records must be immutable.

## 11. Database Relationships

- businesses → categories
- businesses → brands
- businesses → units
- businesses → products
- businesses → warehouses
- categories → products
- brands → products
- products → product_variants
- units → product_variants
- product_variants → product_barcodes
- branches → warehouses
- warehouses → inventory_balances
- product_variants → inventory_balances
- warehouses → stock_movements
- product_variants → stock_movements

## 12. Tenant Isolation and Security


## 12. Tenant Isolation and Security

ONEELIA POS is a multi-tenant SaaS platform.

Every business-owned record must belong to exactly one business.

### 12.1 Composite Unique Keys

The following tables must have a UNIQUE constraint on:

- business_id + id

Tables:
- categories
- brands
- units
- products
- product_variants
- product_barcodes
- warehouses
- inventory_balances
- stock_movements

### 12.2 Composite Foreign Keys

Relationships between business-owned records must validate both business_id and the referenced record ID.

Required relationships:

- products → categories
- products → brands
- product_variants → products
- product_variants → units
- product_barcodes → product_variants
- warehouses → branches
- inventory_balances → warehouses
- inventory_balances → product_variants
- stock_movements → warehouses
- stock_movements → product_variants

For each relationship, use a composite foreign key containing:
- business_id
- referenced record ID

The referenced table must have a matching composite UNIQUE key.

### 12.3 Application Security

The application must:

- Verify authenticated user membership.
- Verify branch access.
- Never trust business_id supplied by the browser.
- Obtain the active business from the authenticated user's authorized membership.
- Validate ownership before every create, update or delete.
- Prevent users from accessing another business's data.
- Apply tenant filtering to all business-related queries.

### 12.4 Deletion Rules

- Financial and stock history must not be deleted through normal application operations.
- Use RESTRICT for important inventory relationships.
- Use soft deletion for records where appropriate.
- Do not allow deleting a business-owned parent record while dependent records exist.

### 12.5 Database Security

Database constraints and application authorization must work together.

Application-level checks alone are not sufficient for tenant isolation.

## 13. Inventory Processing Rules

- 
## 13. Inventory Processing Rules

### 13.1 Stock Balance

The inventory_balances table stores the current stock quantity for each product variant in each warehouse.

Unique constraint:
- business_id + warehouse_id + product_variant_id

### 13.2 Stock Movement Ledger

The stock_movements table stores every inventory change permanently.

Movement rules:
- Positive quantity increases stock.
- Negative quantity decreases stock.
- Zero quantity movements are not allowed.
- Every stock change must create a corresponding stock movement record.

### 13.3 Atomic Stock Processing

All stock operations must run inside a database transaction.

The transaction must:
1. Validate the business and warehouse.
2. Validate the product variant.
3. Lock the relevant inventory balance row.
4. Calculate the new stock quantity.
5. Prevent negative stock when the business setting does not allow it.
6. Insert the stock movement.
7. Update the inventory balance.
8. Commit the transaction.

If any operation fails, the entire transaction must roll back.

### 13.4 Stock History Protection

- Stock movement records must not be edited or deleted through normal application operations.
- Corrections must be recorded using a new adjustment movement.
- Each movement must retain its reference information where applicable.
- Inventory balance must be reconcilable against the stock movement ledger.

### 13.5 Stock Transfers

A stock transfer between warehouses must create two movements in one database transaction:

- Transfer Out: negative quantity from the source warehouse.
- Transfer In: positive quantity to the destination warehouse.

Both movements must reference the same stock transfer document.

### 13.6 Concurrency Protection

The application must use database row locking when updating inventory balances.

This prevents simultaneous sales or purchases from incorrectly changing stock quantities.

### 13.7 Negative Stock Setting

Each business must have a configurable setting:

- allow_negative_stock = TRUE or FALSE

If disabled, the system must reject transactions that would reduce stock below zero.

## 14. Future Extensions

- Stock transfers
- Stock adjustments
- Stock counts
- Purchase integration
- Sales integration
- Batch and expiry tracking
- Serial number tracking
- Inventory valuation
- Low-stock notifications

---

Document: ONEELIA POS Products & Inventory Schema
Version: 1.0
