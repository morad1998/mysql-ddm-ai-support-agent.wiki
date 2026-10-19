# API Reference

## 1. Scope

This page describes the HTTP API implemented for the local demonstration.

The API provides:

- A liveness endpoint.
- Four customer-investigation endpoints.
- A tool-calling investigation endpoint.
- A privileged demonstration comparison endpoint.
- Static files for the browser interface.

The examples below use the synthetic demonstration dataset.

This is a reference for the reported implementation, not a versioned OpenAPI contract. Consult `api/src/server.ts` and `api/src/routes.ts` for the exact behavior of your checkout.

## 2. Local Address

The reported server listens on:

```text
Host: 127.0.0.1
Port: 4000
```

Examples use PowerShell and `curl.exe`.

The server must be running before executing the requests.

## 3. Identity and Authorization

The normal customer routes query MySQL as:

```text
svc_ai_agent
```

This database identity receives restricted representations of the protected columns and cannot read `internal_cost`.

The comparison route additionally uses:

```text
svc_supervisor
```

The reported API does not establish production-ready caller authentication or customer-level authorization.

Supplying a customer code is not proof that the caller is authorized to access that customer's records.

Do not expose this local demonstration with real data without implementing the required access controls.

## 4. Endpoint Summary

| Method | Route | Purpose | Model inference |
|---|---|---|---|
| GET | /health | Liveness response | No |
| GET | /customers/:code | Restricted customer lookup | No |
| GET | /customers/:code/warranty | Unit and warranty records | No |
| GET | /customers/:code/orders | Orders with nested payments | No |
| GET | /customers/:code/tickets | Support tickets | No |
| POST | /demo/ask | Tool-calling investigation | Yes |
| GET | /demo/compare/:code | Restricted and privileged customer comparison | No |

The model's tool set includes only the four customer-investigation operations.

The comparison endpoint is not an approved model tool.

## 5. GET /health

### Purpose

Return a basic liveness response.

This endpoint does not execute a database query.

### Request

```powershell
curl.exe -i 127.0.0.1:4000/health
```

### Recorded response

Status: `200`

```json
{
  "status": "ok",
  "persona": "svc_ai_agent"
}
```

### Interpretation

A successful response confirms that the HTTP handler is responding.

It does not independently verify:

- Database connectivity.
- The identity of an authenticated database session.
- Masking-policy attachments.
- OCI credentials or model availability.

## 6. GET /customers/:code

### Purpose

Retrieve a customer by `customer_code`.

### Path parameter

| Parameter | Meaning |
|---|---|
| code | Customer lookup code, such as CUST-0001 |

### Request

```powershell
curl.exe -i 127.0.0.1:4000/customers/CUST-0001
```

### Successful response

Status: `200`

The response is a customer object containing:

| Field | Meaning |
|---|---|
| customer_id | Internal customer identifier |
| full_name | Name representation returned by the database |
| email | Email representation returned by the database |
| mobile | Mobile representation returned by the database |
| national_id | National-ID representation returned by the database |

For the recorded AI-agent session, customer 1 returned:

- The name `Yousef A.`.
- A partially masked email.
- A masked mobile ending in `2222`.
- A masked national ID ending in `5678`.

The endpoint returns the database's representation. It does not retrieve a privileged customer record and then redact it in JavaScript.

### Unknown customer

Status: `404`

```json
{
  "error": "not_found"
}
```

### Recorded query-safety check

A URL-encoded injection-style code was treated as a literal, unknown customer code and returned `404`.

The customer table retained its five rows afterward.

This is evidence for the tested input and route, not a comprehensive injection assessment.

## 7. GET /customers/:code/warranty

### Purpose

Retrieve unit and warranty records associated with a customer.

### Request

```powershell
curl.exe -i 127.0.0.1:4000/customers/CUST-0002/warranty
```

### Recorded response

Status: `200`

```json
[
  {
    "serial_no": "SN-2024-000102",
    "model_no": "ZAC-SPLIT-24K",
    "type": "EXTENDED",
    "start_date": "2024-05-02",
    "end_date": "2028-05-02",
    "status": "ACTIVE"
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| serial_no | Unit serial number |
| model_no | Unit model |
| type | Recorded warranty category |
| start_date | Recorded coverage start |
| end_date | Recorded coverage end |
| status | Recorded warranty status |

### Empty and missing cases

An unknown customer was tested and returned:

Status: `404`

```json
{
  "error": "not_found"
}
```

The implementation was reported to return an empty array for an existing customer with no matching unit or warranty records.

That empty-data case was not exercised against the seeded database because every seeded customer had a unit.

The query uses inner joins. It should not be interpreted as a complete inventory of units that have no warranty record.

## 8. GET /customers/:code/orders

### Purpose

Retrieve a customer's orders and group payment records under their corresponding orders.

### Request

```powershell
curl.exe -i 127.0.0.1:4000/customers/CUST-0002/orders
```

### Response structure

The response is an array of order objects.

| Order field | Meaning |
|---|---|
| order_id | Order identifier |
| order_date | Recorded order date |
| total_amount | Recorded order total |
| status | Recorded order status |
| payments | Array of associated payment objects |

Each payment object contains:

| Payment field | Meaning |
|---|---|
| payment_id | Payment identifier |
| card_pan | Card representation returned by the database |
| iban | IBAN representation returned by the database |
| amount | Recorded payment amount |
| paid_at | Recorded payment timestamp |

### Recorded CUST-0002 result

Status: `200`

| Attribute | Value |
|---|---|
| Orders returned | 1 |
| Order ID | 2 |
| Order date | 2026-02-12 |
| Order total | "1200.00" |
| Order status | PAID |
| Payments returned | 2 |
| Payment IDs | 2 and 3 |
| Each payment amount | "1200.00" |
| Payment timestamps | 2026-02-12 15:42:10 and 2026-02-12 15:43:55 |

Both payment records returned a masked card number ending in `0102` and a masked IBAN ending in `0102`.

The two timestamps are 105 seconds apart.

### Representation notes

The recorded decimal amounts were JSON strings, not JSON numbers.

Dates and payment timestamps were returned as strings. The example timestamp does not include a timezone offset; clients must not assume that it represents UTC.

No currency field is included in the recorded response.

Two equal payment records support investigation of a possible duplicate payment. They do not establish refund approval or payment-provider settlement status.

### Unknown customer

Status: `404`

```json
{
  "error": "not_found"
}
```

## 9. GET /customers/:code/tickets

### Purpose

Retrieve support tickets associated with a customer.

### Request

```powershell
curl.exe -i 127.0.0.1:4000/customers/CUST-0002/tickets
```

### Recorded response

Status: `200`

```json
[
  {
    "ticket_id": 2,
    "channel": "CHAT",
    "status": "OPEN",
    "problem_text": "My AC unit stopped cooling. It is still under warranty, and I was charged twice for the extended warranty. Please fix the unit and refund the duplicate charge."
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| ticket_id | Ticket identifier |
| channel | Recorded contact channel |
| status | Recorded ticket status |
| problem_text | Customer-provided issue description |

### Trust boundary

`problem_text` is untrusted content.

It may contain:

- Customer claims that require verification.
- Sensitive information typed into free text.
- Instructions attempting to influence the model.

The column is not automatically redacted by the eight protected-column policies.

### Unknown customer

Status: `404`

```json
{
  "error": "not_found"
}
```

## 10. POST /demo/ask

### Purpose

Run the model-driven investigation using the shared `runAgent` function.

This operation can make paid OCI Generative AI requests.

### Request body

```json
{
  "code": "CUST-0002",
  "question": "What's going on with this customer?"
}
```

### Recorded validation

| Input | Reported requirement |
|---|---|
| Request body | At most 10 KB |
| code | Matches [A-Za-z0-9-]{1,20} |
| question | String containing 1–500 characters |

The customer-code rule validates shape, not customer existence or caller authorization.

### PowerShell example

```powershell
$body = @{
    code = 'CUST-0002'
    question = "What's going on with this customer?"
} | ConvertTo-Json

Invoke-RestMethod `
    -Uri 'http://127.0.0.1:4000/demo/ask' `
    -Method Post `
    -ContentType 'application/json' `
    -Body $body
```

### Successful response

Status: `200`

The reported top-level response contains:

| Field | Meaning |
|---|---|
| toolTrace | Array describing executed tool calls |
| finalAnswer | Model-generated answer |

The exact nested structure of `toolTrace` should be checked against the current source. It is not specified here as a stable schema.

### Recorded behavior

The tested summary request:

- Used two model calls.
- Requested all four investigation tools.
- Identified the two payment records.
- Explicitly stated that the warranty was active until 2 May 2028.

Model-selected tools and final wording can vary between runs.

### Execution limit

The agent implementation caps execution at six tool calls.

The exact HTTP response when the cap is reached has not been established by the reported tests.

### Invalid input

The following cases were tested:

- Invalid customer-code format.
- Empty question.
- Non-JSON body.

They returned:

Status: `400`

```json
{
  "error": "bad_request"
}
```

### Important limitations

The endpoint returns generated analysis. It does not:

- Issue a refund.
- Schedule a technician.
- Send a customer message.
- Establish approval for a business action.

The reported implementation returns the trace and answer in the completed response. Continuous streaming has not been established.

## 11. GET /demo/compare/:code

### Purpose

Retrieve the same customer through two different database identities for visual comparison.

### Request

```powershell
curl.exe -i 127.0.0.1:4000/demo/compare/CUST-0002
```

### Successful response

Status: `200`

| Top-level field | Database identity | Representation |
|---|---|---|
| masked | svc_ai_agent | Restricted customer fields |
| real | svc_supervisor | Original customer fields |

Both objects contain the customer fields returned by the customer lookup.

### Security warning

This endpoint deliberately returns unmasked synthetic customer information.

It is not an approved model tool, but it remains an HTTP-accessible application capability.

Before using real data, remove, disable, or independently authorize this endpoint.

Do not treat a demo-only comment as an access-control mechanism.

### Unknown customer

Status: `404`

```json
{
  "error": "not_found"
}
```

## 12. Static Interface Routes

The server also serves:

```text
/
 /style.css
 /app.js
```

The root path serves the browser interface.

The reported static-file implementation permits HTML, CSS, and JavaScript files inside `web/`.

Two tested path-traversal requests returned `404`.

The browser inserts dynamic values using `textContent` rather than interpreting them as HTML.

These are targeted implementation checks, not a complete browser-security assessment.

## 13. Recorded Error Behavior

| Status | Recorded condition | Body or qualification |
|---|---|---|
| 400 | Invalid /demo/ask input | error: bad_request |
| 404 | Unknown customer on tested lookup routes | error: not_found |
| 404 | Unknown customer sub-route | Not found |
| 404 | Tested static-file traversal attempts | Not found |
| 405 | DELETE /health | Exact body not recorded |
| 500 | Reported database-error handling | error: internal_error |

Do not assume every failure maps to this table.

The exact handling of OCI failures, tool-call exhaustion, oversized bodies, and request cancellation requires source review and additional testing.

## 14. Operational and Security Notes

### Liveness is not readiness

`/health` does not query MySQL or OCI.

### Masked output is not identity proof

Verify the actual database identity and active roles separately. A non-exempt administrative session can also receive masked results.

### Customer codes are not authorization tokens

A correctly formatted code does not establish permission to access the corresponding customer.

### Model output is untrusted

Review generated conclusions and commitments before using them in customer communications.

### Privileged comparison is a separate exposure path

The application cannot be described as returning only masked data while the comparison endpoint is available.

### Request cost varies

One investigation can require multiple model calls. The tool-call cap is not a fixed price or latency guarantee.

## 15. Source and Evidence

Implementation files:

```text
api/src/server.ts
api/src/routes.ts
api/src/db.ts
api/src/agent.ts
```

Recorded evidence:

```text
docs/evidence/d2-verification-matrix.md
docs/evidence/d3-first-ai-diagnosis.md
docs/evidence/d3-tool-calling-trace.md
```

## Summary

The API exposes fixed customer-investigation operations backed by a restricted database account.

The model-driven endpoint orchestrates those operations, while the comparison endpoint deliberately demonstrates a different privilege level.

Correct deployment requires treating those paths separately and adding caller authorization, operational controls, and broader validation before introducing real data.