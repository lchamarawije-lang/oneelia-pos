
# ONEELIA POS - Database ER Diagram

Version: 1.0
Status: Initial Core Database Design

This document describes the core database relationships
of the ONEELIA POS multi-tenant SaaS platform.

## 1. Core Database ER Diagram

```mermaid
erDiagram

    USERS ||--o{ BUSINESS_USERS : joins
    BUSINESSES ||--o{ BUSINESS_USERS : has

    BUSINESSES ||--o{ BRANCHES : owns
    BUSINESSES ||--o{ ROLES : defines

    ROLES ||--o{ BUSINESS_USERS : assigned
    BUSINESS_USERS ||--o{ BRANCH_USERS : receives
    BRANCHES ||--o{ BRANCH_USERS : allows

    ROLES ||--o{ ROLE_PERMISSIONS : has
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : grants

    USERS ||--o| PLATFORM_ADMINS : assigned
    USERS ||--o{ AUDIT_LOGS : creates
    BUSINESSES ||--o{ AUDIT_LOGS : records

    USERS {
        bigint id PK
        string name
        string email UK
        string password
    }

    BUSINESSES {
        bigint id PK
        string business_code UK
        string name
        string status
        string default_currency
    }

    BRANCHES {
        bigint id PK
        bigint business_id FK
        string branch_code
        string name
        boolean is_main
        boolean is_active
    }

    ROLES {
        bigint id PK
        bigint business_id FK
        string name
        boolean is_system
    }

    PERMISSIONS {
        bigint id PK
        string name UK
        string module
    }

    BUSINESS_USERS {
        bigint id PK
        bigint business_id FK
        bigint user_id FK
        bigint role_id FK
        string status
    }

    BRANCH_USERS {
        bigint id PK
        bigint business_id FK
        bigint branch_id FK
        bigint business_user_id FK
    }

    ROLE_PERMISSIONS {
        bigint id PK
        bigint role_id FK
        bigint permission_id FK
    }

    PLATFORM_ADMINS {
        bigint id PK
        bigint user_id FK
        string admin_level
        boolean is_active
    }

    AUDIT_LOGS {
        bigint id PK
        bigint business_id FK
        bigint branch_id FK
        bigint user_id FK
        string action
        json old_values
        json new_values
    }
```

## 2. Relationship Rules

1. One user can belong to multiple businesses.
2. One business can have multiple branches.
3. One business can have multiple users.
4. Each business user receives a business role.
5. Users can be restricted to selected branches.
6. Each role can have multiple permissions.
7. Platform administrators are managed separately.
8. Important user activities are recorded in audit logs.

## 3. Multi-Tenant Security

All business-owned records must be scoped
to the authenticated business membership.

The server must validate business and branch
access before processing any request.

Composite foreign keys must prevent
cross-business relationships.

## 4. Database Design Standards

- MySQL InnoDB
- BIGINT UNSIGNED primary keys
- DECIMAL(18,2) for monetary values
- DECIMAL(18,3) for quantities
- Foreign key constraints
- Unique business-scoped identifiers
- Indexed business_id fields

## 5. Future ER Diagram Extensions

The following modules will be added in later stages:

- Products and Inventory
- Stock Movements
- Sales and Payments
- Purchases and Suppliers
- Customers and Returns
- Finance and Expenses
- SaaS Subscriptions

## 6. Project

ONEELIA POS
Multi-Tenant SaaS POS Platform

Project Owner: Lahiru Wijesundara
