# Database Schema

## 1. Overview

The application stores its demonstration data in the `support` database.

The schema separates customer information, installed units, warranty coverage, orders, payments, support tickets, and internal costs.

This separation supports two objectives:

- Investigating a support case through related records.
- Applying different access and masking rules to different categories of information.

All seeded records are synthetic.

## 2. Table Inventory

The verified seed dataset contains the following records:

| Table | Rows | Purpose |
|---|---|---|
| customer | 5 | Customer identity and contact information |
| customer_address | 5 | Customer address information |
| product_unit | 5 | Units associated with customers |
| warranty | 5 | Warranty records associated with units |
| sales_order | 5 | Customer orders |
| payment | 6 | Payments associated with orders |
| service_ticket | 5 | Customer support requests |
| internal_cost | 5 | Internal cost and margin information |

These are the recorded seed counts, not a claim about the current state of every running installation.

The additional payment row supports the duplicate-payment demonstration.

## 3. Relationship Overview

```text
customer
  |
  +-- customer_address
  |
  +-- product_unit
  |      |
  |      +-- warranty
  |      |
  |      +-- internal_cost
  |
  +-- sales_order
  |      |
  |      +-- payment
  |
  +-- service_ticket
         |
         +-- References product_unit
```

The relationships used by the application are:

| Relationship | Linking fields |
|---|---|
| Customer to address | customer_id |
| Customer to unit | customer_id |
| Unit to warranty | unit_id |
| Customer to order | customer_id |
| Order to payment | order_id |
| Customer to ticket | customer_id |
| Unit to ticket | unit_id |
| Unit to internal cost | unit_id |

The exact column types, constraints, indexes, and defaults should be taken from the committed schema scripts.

## 4. Customer Records

### customer

The customer table provides the starting point for investigations.

The application uses `customer_code` for customer lookups and `customer_id` for relationships between tables.

Fields established in the implementation include:

| Field | Purpose | Masking policy |
|---|---|---|
| customer_id | Internal customer identifier | None |
| customer_code | Customer lookup code | None |
| full_name | Customer name | mp_full_name |
| email | Email address | mp_email |
| mobile | Mobile number | mp_mobile |
| national_id | National identifier | mp_national_id |

The name policy uses a separate exemption role from the other protected fields.

This allows Tier-1 support to see full names while retaining masked contact and identity information.

### customer_address

The address table separates address information from the main customer record.

| Field | Purpose | Masking policy |
|---|---|---|
| address_id | Address identifier | None |
| customer_id | Associated customer | None |
| street | Street information | mp_street |
| district | District information | None |
| city | City information | None |
| postal_code | Postal code | mp_postal |

The reported column definitions include:

```sql
street VARCHAR(150) NOT NULL
district VARCHAR(80) NOT NULL
city VARCHAR(50) NOT NULL
postal_code VARCHAR(10) NOT NULL
```

For non-exempt sessions, street and postal code return the placeholder `[hidden]`.

District and city remain visible in this demonstration. That is a project-specific visibility decision, not a general classification that location information is always non-sensitive.

## 5. Units and Warranty Coverage

### product_unit

The unit table associates a physical product with a customer.

Fields used by the application include:

| Field | Purpose |
|---|---|
| unit_id | Internal unit identifier |
| customer_id | Associated customer |
| serial_no | Unit serial number |
| model_no | Product model |

The warranty endpoint retrieves unit and coverage information through the following relationship:

```text
customer
  |
  +-- product_unit
         |
         +-- warranty
```

### warranty

The warranty table records coverage associated with a unit.

Fields used by the application include:

| Field | Purpose |
|---|---|
| unit_id | Associated unit |
| type | Warranty category |
| start_date | Coverage start date |
| end_date | Coverage end date |
| status | Recorded warranty status |

The seeded examples include different warranty conditions, including ACTIVE, EXPIRED, and VOID.

These are recorded application values. A production eligibility decision may require additional business rules beyond the stored status and dates.

## 6. Orders and Payments

### sales_order

The order table represents the commercial order separately from individual payments.

Fields used by the application include:

| Field | Purpose |
|---|---|
| order_id | Order identifier |
| customer_id | Associated customer |
| order_date | Order date |
| total_amount | Recorded order total |
| status | Recorded order status |

### payment

The payment table represents individual payment records associated with an order.

Fields used by the application include:

| Field | Purpose | Masking policy |
|---|---|---|
| payment_id | Payment identifier | None |
| order_id | Associated order | None |
| amount | Recorded payment amount | None |
| paid_at | Recorded payment timestamp | None |
| card_pan | Card number | mp_pan |
| iban | Bank account identifier | mp_iban |

The orders endpoint groups payment records under their corresponding orders.

```text
Order
  |
  +-- Payment 1
  |
  +-- Payment 2
```

Keeping orders and payments separate allows the demonstration to represent multiple payments against one order.

### Interpretation limits

The supplied records do not establish a currency. Applications and generated responses must not add a currency symbol without supporting data.

The order response also does not contain a product description confirming what was purchased.

Two equal payment records against one order support investigation of a possible duplicate payment. They do not, by themselves, establish refund approval, payment-provider settlement status, or a refund completion date.

## 7. Support Tickets

### service_ticket

The ticket table stores the customer's reported issue.

The verified definition includes:

| Field | Type | Nullable |
|---|---|---|
| ticket_id | INT, primary key, auto-increment | No |
| customer_id | INT | No |
| unit_id | INT | No |
| channel | ENUM | No |
| problem_text | VARCHAR(1000) | No |
| status | ENUM | No |

The reported channel values are:

```text
PHONE
CHAT
EMAIL
APP
```

The reported ticket status values are:

```text
OPEN
IN_PROGRESS
RESOLVED
CLOSED
```

### Customer and unit consistency

Each ticket references a customer and a unit.

Separate foreign keys can establish that both referenced records exist. They do not automatically prove that the selected unit belongs to the selected customer.

The seeded tickets were checked for this relationship, with zero mismatches reported.

### Free-text trust boundary

`problem_text` contains customer-provided content.

The application must distinguish:

- A customer's claim.
- A fact established by structured records.
- An instruction embedded in the customer's text.

Retrieving text from a database does not make that text a trusted instruction for the AI model.

The current masking policies do not automatically redact sensitive information typed into this free-text field.

## 8. Internal Costs

### internal_cost

The verified definition includes:

| Field | Type | Nullable | Key |
|---|---|---|---|
| unit_id | INT | No | Primary key |
| standard_cost | DECIMAL(10,2) | No | |
| margin_pct | DECIMAL(5,2) | No | |

This table uses access denial rather than masking for the restricted personas.

| Persona | SELECT access |
|---|---|
| AI agent | Denied |
| Tier-1 support | Denied |
| Supervisor | Allowed |
| Auditor | Allowed |

The AI-agent and Tier-1 queries returned ERROR 1142 during verification.

The agent's approved tools do not include an internal-cost lookup.

## 9. Demonstration Case: CUST-0002

The principal investigation scenario connects records across the schema.

### Unit and warranty

| Attribute | Recorded value |
|---|---|
| Customer code | CUST-0002 |
| Unit serial number | SN-2024-000102 |
| Unit model | ZAC-SPLIT-24K |
| Warranty type | EXTENDED |
| Warranty status | ACTIVE |
| Coverage start | 2024-05-02 |
| Coverage end | 2028-05-02 |

### Order and payments

| Attribute | Recorded value |
|---|---|
| Order ID | 2 |
| Order total | 1200.00 |
| Order status | PAID |
| Payment ID 2 amount | 1200.00 |
| Payment ID 2 timestamp | 2026-02-12 15:42:10 |
| Payment ID 3 amount | 1200.00 |
| Payment ID 3 timestamp | 2026-02-12 15:43:55 |

The payment timestamps are 105 seconds apart.

### Ticket

The associated open ticket reports:

- The AC unit has stopped cooling.
- The customer believes the unit is under warranty.
- The customer reports being charged twice for the extended warranty.
- The customer requests repair and a refund.

The structured warranty record supports the coverage statement. The payment records show two equal payments against one order.

The specific description of what was charged comes from the ticket and should remain attributed to the customer unless independently confirmed.

## 10. Masking Coverage

The schema has eight protected columns across three tables.

| Table | Protected columns |
|---|---|
| customer | full_name, email, mobile, national_id |
| payment | card_pan, iban |
| customer_address | street, postal_code |

There are eight support masking policies.

The separate `ddm_spike` experiment has its own policy, `mp_ssn_spike`, and is not part of the support schema.

A server-wide policy count can therefore include experimental policies in addition to the application policies.

## 11. Schema Files

The committed schema definitions are organized as follows:

```text
database/
  01_schema/
    01_customer_tables.sql
    02_product_warranty.sql
    03_orders_payments.sql
    04_tickets_costs.sql
    05_seed_synthetic_data.sql
```

| File | Contents |
|---|---|
| 01_customer_tables.sql | Customer and address tables |
| 02_product_warranty.sql | Unit and warranty tables |
| 03_orders_payments.sql | Order and payment tables |
| 04_tickets_costs.sql | Ticket and internal-cost tables |
| 05_seed_synthetic_data.sql | Synthetic demonstration records |

Masking policies and persona grants are maintained separately:

```text
database/
  02_policies/
    01_pii_masking_policies.sql

  03_roles_accounts/
    01_roles_and_grants.sql
```

This separates the relational structure, seed data, visibility rules, and account permissions.

## 12. Validation and Known Limits

The reported checks established:

- Expected seed row counts.
- Consistent customer-to-unit relationships in the seeded tickets.
- Expected persona visibility for protected columns.
- Denied internal-cost access for restricted personas.
- Availability of the duplicate-payment scenario through the API.

These checks do not establish:

- Completeness of all production integrity rules.
- Currency or timezone semantics for every financial field.
- Payment settlement or refund eligibility.
- Automatic protection of sensitive content in free-text fields.
- Customer-level authorization in the application.
- Successful setup replay in every environment.

Use the committed SQL definitions as the source of truth for exact DDL. This page explains the model and the recorded demonstration data; it is not a substitute for reviewing the scripts.

## Summary

The schema separates operational facts from sensitive identifiers and internal commercial information.

That structure allows the assistant to investigate warranty and payment records while receiving restricted representations of protected fields.

Correct interpretation still requires care: customer claims are not automatically verified facts, multiple payments do not automatically authorize a refund, and masking selected columns does not protect every possible location of sensitive information.