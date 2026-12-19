
# ONEELIA POS - Products & Inventory Database

Version: 1.0

## 1. Product Architecture

Products support multiple variants.

Example:

Product: Dinner Set

- Variant 1: 12 Pieces
- Variant 2: 24 Pieces

Each variant has its own SKU, barcode,
cost price, selling price and stock.

Products without variants will also have
one default variant.

## 2. Database Tables

1. categories
2. brands
3. products
4. product_variants
5. product_barcodes
6. units
7. warehouses
8. inventory_balances
9. stock_movements

## 3. Product Rules

- Every product belongs to a business.
- Every product belongs to a category.
- A product may have a brand.
- Every product has at least one variant.
- Each variant has a unique SKU within its business.
- Each barcode must be unique within its business.
- Each variant can have different prices.
- Stock is tracked by warehouse and variant.

## 4. Inventory Rules

- Inventory balances store current quantities.
- Stock movements record every stock change.
- Sales reduce stock.
- Purchases increase stock.
- Returns and adjustments create stock movements.
- Stock transfers record both outgoing and incoming movements.
- Stock movements must not be silently edited or deleted.

## 5. Tenant Security

All business-owned records must include business_id.

Foreign keys must prevent records belonging
to different businesses from being linked.

The server must validate business and
warehouse access for every operation.

## 6. Financial Data Types

- Cost price: DECIMAL(18,2)
- Selling price: DECIMAL(18,2)
- Quantity: DECIMAL(18,3)
- Reorder level: DECIMAL(18,3)

## 7. First Pilot Business

Oneelia Porcelain Centre
Anuradhapura, Sri Lanka

Example brands:
- Dankotuwa
- Noritake Lanka
- Royal Fernwood

## 8. Future Extensions

- Stock Transfers
- Stock Adjustments
- Stock Counts
- Purchase Integration
- Sales Integration
- Inventory Valuation
