
# ONEELIA POS – Database Migration Plan

**Project:** ONEELIA POS  
**Document:** Database Migration Plan  
**Version:** 1.0  
**Status:** Planning  
**Project Owner:** Lahiru Wijesundara

---

## 1. Purpose

This document defines the implementation order for creating the ONEELIA POS database using Laravel Migrations and MySQL.

The database must support:

- Multi-tenant SaaS architecture.
- Multiple businesses.
- Multiple branches per business.
- Multiple users and role-based permissions.
- Product variants and multiple barcodes.
- Inventory and stock movement history.
- Sales, purchases and financial transactions.
- Subscription management.
- Secure tenant data isolation.

## 2. Database Technology

- Database: MySQL
- Storage Engine: InnoDB
- Backend Framework: Laravel
- Primary Keys: BIGINT UNSIGNED
- Public Identifiers: UUID or ULID where appropriate.
- Monetary Values: DECIMAL(18,2)
- Quantity Values: DECIMAL(18,3)
- Database Relationships: Foreign Keys.
- Database Changes: Laravel Migrations.

The exact Laravel, PHP and MySQL versions must be selected and tested before implementation.

## 3. Migration Development Principles

1. Create migrations in dependency order.
2. Every business-owned record must include business_id where applicable.
3. Enforce tenant isolation through database constraints and application authorization.
4. Never trust business_id or branch_id supplied directly by the browser.
5. Use database transactions for sales, purchases and stock updates.
6. Financial and stock transaction history must be preserved.
7. Avoid permanently deleting important financial records.
8. Add indexes for frequently searched fields.
9. Test every migration before proceeding to the next stage.
10. Keep all migration files under Git version control.

## 4. Migration Stages

### Stage 1 – Core Platform and Business Management

Tables:

1. users
2. businesses
3. branches
4. roles
5. permissions
6. business_users
7. branch_users
8. role_permissions
9. platform_admins
10. audit_logs
11. business_settings
12. branch_settings

Objectives:

- User authentication.
- Business registration.
- Business and branch management.
- User membership management.
- Role-based access control.
- Platform administration.
- Audit history.

### Stage 2 – Products and Inventory

Tables:

1. categories
2. brands
3. units
4. products
5. product_variants
6. product_barcodes
7. warehouses
8. inventory_balances
9. stock_movements

Objectives:

- Product management.
- Product variants.
- Automatic Default Variant creation.
- Multiple barcodes per variant.
- SKU management.
- Multiple warehouses.
- Branch-based inventory.
- Stock movement history.
- Stock adjustments and transfers.

Important rules:

- Every product must have at least one variant.
- A product may have only one Default Variant.
- A variant may have multiple barcodes.
- A barcode must be unique within its business.
- A variant may have one primary barcode.
- Stock movements must preserve the complete stock history.
- Inventory balances must reconcile with stock movements.

### Stage 3 – Suppliers and Purchases

Planned tables:

1. suppliers
2. purchases
3. purchase_items
4. purchase_payments
5. purchase_returns
6. purchase_return_items

Objectives:

- Supplier management.
- Purchase invoices.
- Goods receiving.
- Purchase item pricing.
- Supplier payments.
- Purchase returns.
- Automatic inventory updates.

### Stage 4 – Customers and Sales

Planned tables:

1. customers
2. sales
3. sale_items
4. sale_payments
5. sales_returns
6. sales_return_items
7. payment_methods

Objectives:

- Customer management.
- POS checkout.
- Barcode-based product selection.
- Multiple payment methods.
- Cash, card and split payments.
- Credit sales.
- Invoice generation.
- Sales returns and refunds.

### Stage 5 – Cash Management and Finance

Planned tables:

1. cash_registers
2. cash_sessions
3. cash_transactions
4. expense_categories
5. expenses
6. customer_ledger
7. supplier_ledger

Objectives:

- Cash register management.
- Opening and closing cash balances.
- Cash reconciliation.
- Business expenses.
- Customer outstanding balances.
- Supplier outstanding balances.
- Financial transaction history.

### Stage 6 – Subscription Management

Planned tables:

1. subscription_plans
2. subscriptions
3. subscription_invoices
4. subscription_payments
5. payment_gateways

Objectives:

- Monthly and yearly subscriptions.
- Subscription plan management.
- Trial periods.
- Subscription expiry.
- Payment tracking.
- Business activation and suspension.

### Stage 7 – System and Advanced Features

Planned tables:

1. business_types
2. tax_rates
3. discounts
4. notifications
5. system_settings
6. offline_sync_logs
7. backup_logs

Objectives:

- Business configuration.
- Tax configuration.
- Discount management.
- Notifications.
- Offline synchronization.
- Backup monitoring.
- System-wide configuration.

Additional tables may be introduced after detailed design and review.

## 5. Database Integrity Rules

### Tenant Isolation

- Business data must belong to the correct business.
- Branch data must belong to the correct business.
- Related records must not reference another business's records.
- Server-side authorization must verify every business and branch operation.

### Product and Variant Rules

- Products must have at least one variant.
- Each product may have only one Default Variant.
- Each variant must belong to its parent product.
- SKU values must be unique within the business.

### Barcode Rules

- Multiple barcodes are allowed per variant.
- Barcode values must be unique within a business.
- Each variant may have only one primary barcode.

### Inventory Rules

- Stock movements are the permanent inventory history.
- Inventory balances represent current stock quantities.
- Stock updates must be performed inside database transactions.
- Stock transfers must record both outgoing and incoming movements.
- Stock movement records must not be casually edited or deleted.

### Financial Rules

- Use DECIMAL for prices and monetary values.
- Sales and purchase records must preserve historical item descriptions and prices.
- Financial transactions must be processed atomically.
- Important transaction records must remain available for auditing.

## 6. Testing Plan

Each migration stage must pass the following checks:

1. Migration runs successfully.
2. Database tables are created correctly.
3. Primary keys and foreign keys work.
4. Unique constraints work.
5. Tenant isolation is verified.
6. Rollback is tested where appropriate.
7. Relationships are tested.
8. Data integrity is verified.

No stage should be considered complete until its tests pass.

## 7. Implementation Order

The implementation process will follow this order:

1. Finalize database architecture.
2. Review and normalize table structures.
3. Select compatible software versions.
4. Create Laravel project.
5. Configure MySQL connection.
6. Implement Stage 1 migrations.
7. Test Stage 1.
8. Implement Stage 2 migrations.
9. Test Stage 2.
10. Continue through the remaining stages.
11. Build application features after their database foundations are ready.

## 8. Important Development Policy

ONEELIA POS is intended to become a commercial SaaS platform.

Database design must prioritize:

- Security.
- Scalability.
- Data integrity.
- Performance.
- Maintainability.
- Backup and recovery.
- Future expansion.
- Multi-business support.

All migration code must be reviewed and tested before production deployment.

---

**End of Document**
