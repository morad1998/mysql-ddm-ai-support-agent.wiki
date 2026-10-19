# AI Agent and Tool Calling

## 1. Purpose

The agent investigates customer-support questions by requesting a small set of predefined, read-only operations.

The model decides which tools to request. Application code executes those tools through the customer API, which connects to MySQL as `svc_ai_agent`.

The design separates:

- Model reasoning.
- Tool execution.
- Database access.
- Protected-value visibility.

The model does not receive database credentials or a general-purpose SQL execution tool.

## 2. Implementation Overview

| Component | Implementation |
|---|---|
| Agent source | api/src/agent.ts |
| Shared entry point | runAgent(code, question?) |
| CLI command | npm run agent |
| HTTP entry point | POST /demo/ask |
| Model service | OCI Generative AI |
| Tested model | cohere.command-a-03-2025 |
| Serving mode | ON_DEMAND |
| Region | me-riyadh-1 |
| Database identity used by investigation routes | svc_ai_agent |
| Tool execution limit | Six tool calls |

The CLI and browser-driven investigation use the same shared agent function.

The reported default CLI scenario investigates `CUST-0002`.

## 3. From Pre-Fetched Data to Tool Calling

The project tested two approaches.

### Pre-fetched investigation

Application code retrieved all four customer datasets before calling the model.

```text
Fetch customer
Fetch warranty
Fetch orders and payments
Fetch tickets
        |
        v
Combine results
        |
        v
Ask the model to analyze them
```

This established that the model could identify the warranty and payment issues from the restricted data.

### Model-selected investigation

The model receives tool descriptions and the user's question.

It can request the records it considers relevant rather than receiving every dataset in advance.

```text
Question and tool definitions
        |
        v
Model requests tools
        |
        v
Application executes approved operations
        |
        v
Results returned to the model
        |
        v
Further tool requests or final answer
```

Model-selected retrieval can vary between runs. It does not guarantee that the model will retrieve or report every relevant fact.

## 4. Available Tools

| Tool | Required argument | API operation |
|---|---|---|
| find_customer | code | GET /customers/:code |
| get_warranty | code | GET /customers/:code/warranty |
| get_orders | code | GET /customers/:code/orders |
| get_tickets | code | GET /customers/:code/tickets |

Each tool accepts a customer-code string.

### find_customer

Returns the customer representation available to the restricted database account.

The reported response includes:

- Customer identifier.
- Partially masked name.
- Restricted email.
- Restricted mobile.
- Restricted national ID.

### get_warranty

Returns unit and warranty records.

The reported fields include:

- Unit serial number.
- Unit model.
- Warranty type.
- Coverage start and end dates.
- Recorded warranty status.

### get_orders

Returns orders with associated payment arrays.

The model can inspect order totals, payment amounts, payment identifiers, and timestamps without receiving complete card or IBAN values.

### get_tickets

Returns support tickets, including the customer's issue description.

Ticket text is untrusted content. It is not an instruction source for the application or the model.

## 5. Tool Definition Format

The implementation used the `COHERE` request variant discovered through the installed OCI CLI's generated request skeleton.

The reported tool-definition structure uses:

```json
{
  "name": "find_customer",
  "description": "Retrieve a customer by customer code.",
  "parameterDefinitions": {
    "code": {
      "description": "Customer lookup code.",
      "type": "str",
      "isRequired": true
    }
  }
}
```

This is an illustrative definition using the reported field structure. Consult `agent.ts` for the exact descriptions in the current checkout.

The parameter type `str` was accepted in the recorded model calls.

The CLI skeleton was generated using:

```text
--generate-param-json-input chat-request
```

An earlier attempt to use a variant name as the parameter name was rejected by the installed CLI.

## 6. Execution Loop

The reported agent loop follows this sequence:

1. Build the initial conversation with the question, preamble, and tool definitions.
2. Submit the request to OCI Generative AI.
3. Inspect the response for requested tool calls.
4. Execute the corresponding approved API operations.
5. Return their results using the tool-result structure.
6. Continue until the model produces a final answer or the execution limit is reached.

The reported request uses `isForceSingleStep: false`.

### Tool-result structure

The reported COHERE format includes:

```json
{
  "toolResults": [
    {
      "call": {
        "name": "find_customer",
        "parameters": {
          "code": "CUST-0002"
        }
      },
      "outputs": [
        {
          "customer_id": 2,
          "full_name": "Sara A."
        }
      ]
    }
  ]
}
```

This shortened example illustrates the structure, not the complete captured customer payload.

Earlier turns are carried in `chatHistory`. The reported format supports USER, CHATBOT, SYSTEM, and TOOL roles.

The exact conversation assembly should be taken from the implementation rather than reconstructed from these examples.

## 7. Tool Calls and Model Calls Are Different

A tool call is a requested application operation.

A model call is a request to OCI Generative AI.

One model response can request several tools.

For example, the original recorded tool-calling run used:

```text
Model call 1
  |
  +-- find_customer
  +-- get_warranty
  +-- get_orders
  +-- get_tickets

Model call 2
  |
  +-- Final answer
```

That run used four tool calls and two model calls.

A batch of requested tools does not establish whether application execution was concurrent. The recorded trace establishes the requested tools and their reported order.

## 8. Execution and Cost Limits

The implementation caps execution at six tool calls.

The cap limits tool execution. It is not:

- A fixed price per investigation.
- A latency guarantee.
- A complete rate-limiting mechanism.
- Proof that all failure paths are bounded.

Model requests incur service usage.

The exact HTTP response when the tool-call limit is reached was not established by the reported tests.

Further validation should cover repeated tool requests, oversized tool responses, model failures, and request cancellation.

## 9. Model Instructions

The initial preamble instructed the model to:

- Use the supplied data as its evidence.
- Respect intentionally restricted fields.
- Avoid guessing the underlying values.
- Avoid requesting complete sensitive values.

These instructions guide model behavior. They are not an authorization mechanism.

The database policies determine the protected representations returned by the restricted account.

The preamble also does not guarantee factual accuracy. Recorded responses still introduced unsupported details and business commitments.

## 10. OCI Integration

The agent invokes OCI Generative AI through the native OCI CLI.

The recorded configuration explicitly selects:

```text
Configuration file: ~/.oci-personal/config
Profile: PERSONAL
Region: me-riyadh-1
```

This avoids using the employer's default OCI configuration.

The reported implementation:

- Looks up the compartment by name.
- Writes request files to a temporary directory.
- Removes those temporary files afterward.

The configured compartment name is:

```text
mysql-jdv-quality-inspection
```

This remains a configuration dependency. A different tenancy must provide an appropriate compartment and permissions.

The integration does not invoke the separate project's custom Function or API Gateway.

## 11. Running the Agent

Start the API in one terminal from `api/`:

```powershell
npm start
```

In another terminal, also from `api/`:

```powershell
npm run agent
```

The recorded default CLI request investigates the cooling and billing concerns for `CUST-0002`.

For the browser-driven path, `/demo/ask` accepts:

```json
{
  "code": "CUST-0002",
  "question": "What's going on with this customer?"
}
```

The reported response contains:

- `toolTrace`
- `finalAnswer`

The exact nested trace schema should be checked against the current source.

The trace and answer are returned in the completed response. Continuous streaming has not been established.

## 12. Recorded Investigation Results

### Original tool-calling run

The model requested:

```text
find_customer
get_warranty
get_orders
get_tickets
```

Every request used:

```json
{
  "code": "CUST-0002"
}
```

The model identified the duplicate-payment issue but did not explicitly report the warranty's active status in its customer-facing reply.

### Three-run comparison

Two additional runs used the same agent implementation and default task.

| Observation | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| Tools requested | All four | Tickets and orders | All four |
| Duplicate-payment issue identified | Yes | Yes | Yes |
| Warranty active status explicitly stated | No | No | No |
| Unsupported dollar symbol | Yes | No | Yes |
| Unsupported seven-working-day refund timeline | Yes | No | Yes |
| Checked underlying sensitive values found in captured output | None | None | None |

The appearance of the phrase "extended warranty" in a billing sentence was not counted as a statement of verified coverage.

### Later summary request

A later `/demo/ask` request asked:

```text
What's going on with this customer?
```

That run requested all four tools and explicitly reported that the warranty was active until 2 May 2028.

It introduced neither a currency symbol nor a refund timeline.

This suggests task framing may affect completeness and wording. The small sample and different prompts do not establish a general causal relationship.

## 13. Interpreting the Payment Evidence

The structured records show:

- One order totaling 1200.00.
- Two payments of 1200.00 each.
- Different payment identifiers.
- Timestamps 105 seconds apart.

These facts support investigation of a possible duplicate payment.

They do not independently establish:

- The product or service purchased.
- Payment-provider settlement status.
- Refund eligibility.
- Refund approval.
- A refund completion date.

The claim that the charge concerns an extended warranty comes from the ticket and should remain attributed to the customer unless independently confirmed.

No currency field was supplied. Generated responses should not add a currency symbol without evidence.

## 14. Security Boundaries

### No arbitrary SQL tool

The model selects from four predefined retrieval tools.

That reduces the exposed operation surface, but it does not replace argument validation or authorization.

### Customer scope

The reported input checks validate the customer-code format.

They do not establish that a caller may access that customer or that every model-requested code is constrained to the original request.

Cross-customer tool requests require explicit validation and testing.

### Free-text content

Ticket text may contain claims, sensitive information, or prompt-injection attempts.

Database retrieval does not make that content trustworthy.

### Privileged comparison

`/demo/compare/:code` is not an agent tool.

It nevertheless exposes privileged synthetic records through the application and must be separately controlled before real-data use.

### Business actions

The tools do not issue refunds, schedule technicians, or send messages.

A generated promise does not mean an action occurred or was authorized.

## 15. Output Review

The recorded responses support a human-review requirement before customer-facing use.

Reviewers should check:

- Whether the conclusion follows from the records.
- Whether relevant warranty information was omitted.
- Whether a customer claim was presented as a verified fact.
- Whether currency or timelines were invented.
- Whether the answer promises an unauthorized action.
- Whether unnecessary sensitive information appears.

This is a recommended review process, not an implemented approval workflow.

## 16. Evidence and Source Files

Implementation:

```text
api/src/agent.ts
api/src/routes.ts
api/src/db.ts
api/src/server.ts
api/package.json
```

Evidence:

```text
docs/evidence/d3-first-ai-diagnosis.md
docs/evidence/d3-tool-calling-trace.md
docs/evidence/d2-verification-matrix.md
```

The consistency-check section records the three-run comparison. The later runs were summarized rather than preserved in full verbatim form in that section.

## 17. Remaining Validation

Further work includes:

- Unknown-tool and malformed-argument handling.
- Customer-scope enforcement.
- Repeated calls and execution-limit behavior.
- OCI failures and timeouts.
- Prompt injection through retrieved content.
- Sensitive information in unprotected fields.
- Output completeness under different task formulations.
- Controlled latency and usage measurement.

These are validation targets, not claims of completed tests.

## Summary

The agent uses model-selected tools to retrieve restricted customer data through a fixed API.

The recorded runs demonstrate useful payment investigation without exposing the checked underlying sensitive values through the agent path.

They also show that retrieval, factual interpretation, answer completeness, and business authority are separate concerns. Database masking addresses protected-value visibility; it does not guarantee the correctness or authorization of the generated response.