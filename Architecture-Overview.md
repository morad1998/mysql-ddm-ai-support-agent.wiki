# Architecture Overview

## 1. Purpose

The application demonstrates how an AI support assistant can investigate customer, warranty, and payment records through a restricted database account.

The architecture separates three responsibilities:

1. Database privileges determine which tables an account may read.
2. Masking policies determine the representation of protected column values.
3. Application tools define the operations available to the AI model.

The implementation uses synthetic data and is intended for technical demonstration and learning. It is not a production security certification.

## 2. System Components

| Component | Responsibility | Implementation |
|---|---|---|
| Browser interface | Collect questions and display results | HTML, CSS, JavaScript |
| HTTP server | Serve the interface and API routes | Node.js built-in http module |
| Agent orchestrator | Manage model requests and tool execution | TypeScript |
| Model integration | Submit conversations and receive tool requests or answers | Native OCI CLI |
| Language model | Select tools and generate responses | Cohere Command A through OCI Generative AI |
| Data-access layer | Execute predefined database queries | mysql2 |
| Database | Store relational records and enforce privileges and masking | MySQL Enterprise Server |

The browser interface has no compilation or bundling step. It is served by the API server.

## 3. Logical Architecture

```text
Browser
  |
  | POST /demo/ask
  v
Node.js HTTP server
  |
  v
runAgent(code, question)
  |
  | Conversation and tool definitions
  v
OCI CLI
  |
  v
OCI Generative AI / Cohere Command A
  |
  | Requested tool calls
  v
Agent tool dispatcher
  |
  | Approved customer API requests
  v
Customer routes
  |
  v
mysql2 connection pool
  |
  | Database identity: svc_ai_agent
  v
MySQL support database
  |
  | Table privileges and column masking
  v
Restricted query results
  |
  v
Tool results returned to the model
  |
  v
Final answer and tool trace returned to the browser
```

The model requests tool execution. Application code performs the actual operations.

The model is not given a general-purpose SQL execution tool.

## 4. Two Distinct Data Paths

### 4.1 Restricted investigation path

The normal investigation routes use the `svc_ai_agent` database account.

This account:

- Can read seven support tables.
- Cannot read `internal_cost`.
- Does not hold either masking-exemption role.
- Receives masked representations of the eight protected columns.

The model receives the results returned through this path.

### 4.2 Privileged demonstration path

The side-by-side comparison uses a separate endpoint:

```text
GET /demo/compare/:code
```

It executes the same customer query using two separate connections:

```text
Comparison request
  |
  +-- svc_ai_agent connection
  |      |
  |      +-- Restricted customer representation
  |
  +-- svc_supervisor connection
         |
         +-- Unmasked customer representation
```

The response contains `masked` and `real` objects.

Security warning: this endpoint deliberately exposes unmasked synthetic records.

It is not one of the model's four tools. However, its presence means the application as a whole must not be described as exposing only masked data.

Before using real data, this capability must be removed, disabled, or independently authorized. A demo-only comment does not enforce access control.

## 5. Database Structure

The `support` schema contains eight tables.

| Table | Purpose |
|---|---|
| customer | Customer identifiers and contact information |
| customer_address | Address records associated with customers |
| product_unit | Units associated with customers |
| warranty | Warranty records associated with units |
| sales_order | Customer order records |
| payment | Payment records associated with orders |
| service_ticket | Customer support requests |
| internal_cost | Internal unit cost and margin data |

The principal relationships are:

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

`service_ticket` references both a customer and a unit.

Separate foreign keys establish that the referenced records exist. They do not, by themselves, establish that the ticket's unit belongs to its referenced customer. The seeded records were checked for that consistency.

## 6. Database Personas and Exemption Roles

Four persona roles provide table access:

- `r_ai_agent`
- `r_tier1`
- `r_supervisor`
- `r_auditor`

Two additional roles act as masking-exemption badges:

- `r_name_visible`
- `r_pii_exempt`

The badge roles carry no table privileges of their own.

| Account | Active default roles |
|---|---|
| svc_ai_agent | r_ai_agent |
| svc_tier1 | r_tier1, r_name_visible |
| svc_supervisor | r_supervisor, r_name_visible, r_pii_exempt |
| svc_auditor | r_auditor, r_name_visible, r_pii_exempt |

The separate name badge allows Tier-1 support to see full names without also exposing complete contact, identity, payment, and protected address values.

The Auditor currently shares the Supervisor's unmasked visibility. Hashed Auditor reporting remains an open design item.

## 7. Masking Enforcement

Eight columns have attached masking policies.

| Table | Column | Restricted representation |
|---|---|---|
| customer | full_name | First name and final-word initial |
| customer | email | First character and domain |
| customer | mobile | Fixed mask prefix and last four digits |
| customer | national_id | Fixed mask prefix and last four digits |
| payment | card_pan | Built-in mask_pan output |
| payment | iban | Masked prefix and last four characters |
| customer_address | street | [hidden] |
| customer_address | postal_code | [hidden] |

`full_name` checks `r_name_visible`. The other seven policies check `r_pii_exempt`.

The following equivalent example generates three masking characters using `CHAR(42)`:

```sql
CREATE MASKING POLICY mp_email(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE CONCAT(
    LEFT(c, 1),
    REPEAT(CHAR(42), 3),
    '@',
    SUBSTRING_INDEX(c, '@', -1)
  )
END;
```

This example is a documentation equivalent, not a claim that the repository's stored policy definition has been changed.

The application returns the database result rather than retrieving privileged values and masking them afterward.

Masking is not equivalent to anonymization. Partial identifiers, unprotected columns, and related records can still reveal information.

## 8. API Surface

### Customer investigation routes

| Method | Route | Purpose |
|---|---|---|
| GET | /health | Liveness response without a database call |
| GET | /customers/:code | Restricted customer lookup |
| GET | /customers/:code/warranty | Unit and warranty records |
| GET | /customers/:code/orders | Orders with nested payment records |
| GET | /customers/:code/tickets | Support tickets |

Customer lookups use bound query parameters.

The orders route batches payment retrieval and groups payments under their corresponding orders.

### Demonstration routes

| Method | Route | Purpose |
|---|---|---|
| POST | /demo/ask | Execute the tool-calling investigation |
| GET | /demo/compare/:code | Return restricted and privileged customer representations |

The server also serves the files in `web/`.

## 9. Agent Orchestration

The shared function is:

```typescript
runAgent(code, question?)
```

Both the CLI entry point and `/demo/ask` use this function.

The model receives four tool definitions:

| Tool | Operation |
|---|---|
| find_customer | Retrieve the customer representation |
| get_warranty | Retrieve units and warranty records |
| get_orders | Retrieve orders and payments |
| get_tickets | Retrieve support tickets |

Each tool accepts a required customer-code argument.

### Execution loop

1. Submit the question, preamble, and tool definitions.
2. Receive model-requested tool calls.
3. Dispatch supported requests to the corresponding API operations.
4. Return tool results in the conversation.
5. Continue until a final answer or the execution limit.

The implementation caps execution at six tool calls.

A single model response can request multiple tools. A batch of tool requests should not be confused with proof that the application executes those requests concurrently.

## 10. Model Integration and Configuration

The tested model configuration is:

| Setting | Value |
|---|---|
| Service | OCI Generative AI |
| Model | cohere.command-a-03-2025 |
| Serving mode | ON_DEMAND |
| Region | me-riyadh-1 |
| OCI profile | PERSONAL |

OCI commands explicitly select the personal configuration file and profile.

This integration does not require the separate project's custom Function or API Gateway. It still depends on valid personal OCI credentials, permissions, model availability, and compartment configuration.

Model requests incur service usage. Tool-call limits are therefore both execution and cost controls.

## 11. Credentials and Local Runtime

The reported local configuration uses:

| Service | Binding |
|---|---|
| MySQL | 127.0.0.1, port 3308 |
| HTTP API and interface | 127.0.0.1, port 4000 |

Database passwords are read from external password files at runtime and are not committed to the repository.

The restricted API pool reads the AI-agent password. The comparison capability additionally reads the Supervisor password.

A missing AI-agent password file was tested to prevent server startup rather than trigger an empty-password fallback.

Loopback binding limits direct network exposure. It does not replace application authentication, authorization, or protection against other local processes.

## 12. Trust Boundaries

### User input to application

The question and customer code are untrusted input.

The reported `/demo/ask` validation includes:

- A maximum request body of 10 KB.
- A customer-code format restriction.
- A question length of 1–500 characters.

These checks validate input shape. They do not establish whether a caller is authorized to access a particular customer's records.

### Model output to tool execution

A model-requested tool call is an execution request, not an authorization decision.

The approved tool set limits the available operations. Customer-level authorization and attempts to request a different customer's code require explicit validation and testing.

### Database content to model

Ticket text is untrusted content, even when retrieved from the database.

It may contain customer claims, sensitive information, or instructions attempting to influence the model. Prompt-injection testing remains part of the planned security work.

### Model answer to business action

The current tools retrieve information. They do not issue refunds, schedule technicians, or send customer messages.

A generated promise is not evidence that an action occurred or was approved.

## 13. Evidence and Limits

Recorded evidence includes:

- A four-persona, eight-column visibility matrix.
- Privilege denials for restricted access to internal costs.
- A masked-data diagnosis.
- Tool-calling traces and a three-run consistency comparison.
- Targeted API and static-file safety checks.

These tests support the reported configurations and inputs only.

They do not establish:

- Universal resistance to inference or disclosure.
- Correct behavior across every view-security configuration.
- Complete prompt-injection protection.
- Production-ready authentication or customer-level authorization.
- Guaranteed accuracy of generated answers.
- Performance characteristics under load.

The tool trace and final answer are returned in the HTTP response. Continuous, real-time streaming has not been established by the reported implementation.

## 14. Remaining Architecture Work

Recommended validation before deployment with real data includes:

- Removing or independently securing the comparison endpoint.
- Enforcing caller and customer-level authorization.
- Testing model-requested cross-customer access.
- Reviewing free-text and other unprotected fields.
- Running broader adversarial and prompt-injection tests.
- Evaluating audit controls.
- Testing caller-versus-definer view behavior.
- Replaying setup in a clean environment.
- Measuring latency, throughput, and model usage.

## 15. Source Layout

```text
api/
  src/
    agent.ts
    db.ts
    routes.ts
    server.ts

database/
  00_install/
  01_schema/
  02_policies/
  03_roles_accounts/

web/
  index.html
  app.js
  style.css

docs/
  decisions/
  evidence/
  learning/
```

## Summary

The architecture places database privileges and masking beneath a restricted API, then exposes a small set of read-only operations to the model.

This separates data visibility from model reasoning. It also makes the remaining boundaries explicit: privileged demonstration access, customer authorization, untrusted content, and human review of generated conclusions.