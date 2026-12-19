
# ONEELIA POS - Database Architecture

## 1. Project Overview

ONEELIA POS is a multi-tenant SaaS Point of Sale system.

The platform will support multiple businesses, branches, users and business operations.

## 2. Database Technology

- Database: MySQL
- Storage Engine: InnoDB
- Backend: Laravel
- Primary Keys: BIGINT UNSIGNED
- Monetary Values: DECIMAL(18,2)
- Quantity Values: DECIMAL(18,3)

## 3. Multi-Tenant Architecture

ONEELIA POS will use a shared database with shared tables.

Tenant-specific records will contain a business_id.

Each business must only access its own data.

Tenant isolation must be enforced on the server side.

## 4. Core Database Tables

### Business Management
- businesses
- business_settings
- branches

### User Management
- users
- business_users
- branch_users
- roles
- permissions
- role_permissions
- platform_admins

### Security
- audit_logs
- user_sessions

### Inventory
- products
- categories
- brands
- product_variants
- product_barcodes
- warehouses
- inventory_balances
- stock_movements

### Sales
- customers
- sales
- sale_items
- sale_payments
- sales_returns
- sales_return_items

### Purchases
- suppliers
- purchases
- purchase_items
- purchase_payments

### Finance
- expenses
- expense_categories
- customer_ledger
- supplier_ledger

### SaaS Subscriptions
- subscription_plans
- subscriptions
- subscription_invoices
- subscription_payments

## 5. Database Security

- Enforce business-level data isolation.
- Use authenticated user membership.
- Apply role-based permissions.
- Restrict unauthorized branch access.
- Maintain audit logs.
- Protect financial transaction records.

## 6. Inventory Rules

Stock movements must be recorded as ledger entries.

Inventory balances represent current stock quantities.

Sales, purchases, returns and transfers must update stock through database transactions.

## 7. Financial Rules

Use DECIMAL data types for money.

Preserve historical product names and prices in sale items.

Process sales and payments atomically.

## 8. Development Plan

1. Core Database
2. Products and Inventory
3. Sales and POS
4. Purchases and Suppliers
5. Finance and Reports
6. SaaS Subscriptions
7. Testing and Security

## 9. First Pilot Business

Oneelia Porcelain Centre
Anuradhapura, Sri Lanka

## 10. Project Owner

Lahiru Wijesundara

## 11. Project Status

Database design and initial development.
