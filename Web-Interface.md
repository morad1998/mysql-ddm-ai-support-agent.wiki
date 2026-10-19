# Web Interface

## 1. Purpose

The browser interface makes two aspects of the application visible:

- How the AI agent investigates a customer question using approved tools.
- How the same customer record differs between restricted and privileged database sessions.

The interface is a local demonstration using synthetic data.

It is not a production customer portal or an implemented approval workflow.

## 2. Technology and Files

The interface uses plain HTML, CSS, and JavaScript.

There is no front-end compilation or bundling step.

```text
web/
  index.html
  app.js
  style.css
```

| File | Responsibility |
|---|---|
| index.html | Page structure and form elements |
| app.js | Browser requests and result rendering |
| style.css | Layout, typography, and visual presentation |

The Node.js API server also serves these static files.

The application still requires its backend dependencies, database configuration, and credentials. No front-end build step does not mean no setup is required.

## 3. Page Layout

The reported interface has two main panels.

```text
+---------------------------+---------------------------+
| Agent chat                | Masked vs. real           |
|                           |                           |
| Customer code             | Restricted customer view  |
| Question                  |                           |
| Ask action                | Privileged customer view  |
|                           |                           |
| Tool trace                |                           |
| Final answer              |                           |
+---------------------------+---------------------------+
```

### Agent chat panel

This panel provides:

- A customer-code input.
- A question input.
- An action to submit the investigation.
- A display of the returned tool trace.
- A display of the model's final answer.

### Comparison panel

This panel displays:

- A red-tinted restricted representation.
- A green-tinted privileged representation.
- Monospace formatting for the returned values.

The colors distinguish the two representations. They do not indicate a security certification or approval state.

The reported page automatically loads the comparison for `CUST-0002` when opened.

## 4. Starting the Interface

From the repository's `api` directory:

```powershell
npm start
```

Open the local server in a browser using:

```text
Host: 127.0.0.1
Port: 4000
Path: /
```

The API process must remain running while the interface is used.

The reported static routes are:

```text
/
 /style.css
 /app.js
```

If the server has been stopped, the browser tab will not be able to load the page or complete API requests.

## 5. Investigation Request Flow

The browser submits the customer code and question to:

```text
POST /demo/ask
```

Example request body:

```json
{
  "code": "CUST-0002",
  "question": "What's going on with this customer?"
}
```

The request follows this path:

```text
Browser form
  |
  v
POST /demo/ask
  |
  v
runAgent(code, question)
  |
  v
Model requests approved tools
  |
  v
Customer API routes
  |
  v
MySQL queries as svc_ai_agent
  |
  v
Tool results returned to the model
  |
  v
Completed response returned to the browser
```

The reported response contains:

- `toolTrace`
- `finalAnswer`

The browser displays those returned results.

## 6. Tool Trace

The trace identifies the tools used during the investigation.

The available tools are:

```text
find_customer
get_warranty
get_orders
get_tickets
```

The trace helps a reader distinguish a model-driven investigation from a static answer.

However, a trace showing that a tool was called does not prove that the model used every returned fact correctly.

For example, earlier customer-reply tests fetched warranty information without explicitly reporting the active coverage status in the final reply.

### Trace timing

The reported implementation returns the trace and final answer in the completed HTTP response.

Continuous streaming of tool events has not been established.

Do not describe the interface as displaying each tool call live while it executes unless that behavior is separately implemented and tested.

## 7. Comparison Request Flow

The comparison panel uses:

```text
GET /demo/compare/:code
```

The server runs the same customer query using two separate database identities.

```text
Comparison request
  |
  +-- svc_ai_agent
  |      |
  |      +-- Restricted representation
  |
  +-- svc_supervisor
         |
         +-- Original representation
```

The response contains:

```text
masked
real
```

The reported customer fields are:

| Field | Restricted view | Privileged view |
|---|---|---|
| customer_id | Visible | Visible |
| full_name | First name and final-word initial | Original name |
| email | Partial representation | Original email |
| mobile | Masked representation | Original mobile |
| national_id | Masked representation | Original national ID |

The comparison endpoint returns customer fields. It does not demonstrate every protected payment or address column on this panel.

The broader eight-column verification is documented separately in the evidence matrix.

## 8. Critical Security Boundary

The comparison endpoint deliberately exposes unmasked synthetic records.

It is not one of the model's four tools.

Nevertheless, it is an HTTP-accessible capability of the same application. Its presence means the application as a whole must not be described as exposing only masked data.

Before introducing real data:

- Remove the comparison capability, or disable it.
- Alternatively, implement and verify independent authorization.
- Keep privileged comparison results outside the model's investigation context.
- Review browser responses, screenshots, and logs for unintended exposure.

A demo-only comment in the source is documentation, not an access control.

## 9. Input Validation

The reported `/demo/ask` handler checks:

| Input | Reported restriction |
|---|---|
| Request body | At most 10 KB |
| Customer code | Matches [A-Za-z0-9-]{1,20} |
| Question | Between 1 and 500 characters |

Tested invalid inputs included:

- An invalid customer-code format.
- An empty question.
- A non-JSON body.

Those cases returned `400` with:

```json
{
  "error": "bad_request"
}
```

These checks validate input shape.

They do not establish:

- Caller identity.
- Permission to access a customer.
- Enforcement of customer scope on model-requested tool arguments.
- Resistance to prompt injection.

## 10. Rendering and Static-File Checks

### Dynamic values

The reported browser implementation inserts dynamic values using `textContent`, not raw HTML.

This avoids interpreting returned strings as HTML in those rendering locations.

It is a specific rendering control, not a complete browser-security assessment.

### Static files

The reported server permits HTML, CSS, and JavaScript files inside `web/`.

Tested traversal attempts included:

```text
/../api/src/db.ts
/%2e%2e/%2e%2e/api/src/db.ts
```

Both returned `404`.

These results apply to the tested requests. Broader static-file and URL-normalization testing remains separate work.

## 11. Recorded UI Verification

The implementation report recorded the following checks:

| Check | Reported result |
|---|---|
| Root page | HTTP 200 with HTML content |
| Stylesheet | HTTP 200 with the expected content type |
| Browser script | HTTP 200 with the expected content type |
| Comparison for CUST-0002 | HTTP 200 with restricted and privileged objects |
| Comparison for unknown customer | HTTP 404 |
| Investigation request | HTTP 200 with trace and final answer |
| Invalid investigation inputs | HTTP 400 |
| Tested traversal requests | HTTP 404 |
| Type checking | Passed |

A browser inspection confirmed the two-panel layout and comparison colors.

A small display issue was corrected: the initial "No run yet." placeholder had incorrectly displayed a list number.

The paid investigation was tested through the HTTP endpoint. The browser inspection did not submit another investigation, avoiding an additional model call.

Therefore, the reported evidence combines endpoint testing with visual inspection; it does not establish a complete automated browser interaction test.

## 12. Recorded Investigation Example

The tested question was:

```text
What's going on with this customer?
```

For `CUST-0002`, the model requested all four tools.

The returned summary identified:

- An open cooling-related support ticket.
- An extended warranty active until 2 May 2028.
- One order totaling 1200.00.
- Two payment records of 1200.00 each.

The summary did not introduce a currency symbol or refund timeline in that run.

It still described the charge as being for the extended warranty. That purchase description came from the customer's ticket rather than an independent order description.

The interface should present generated output as analysis requiring review, not as an authoritative business decision.

## 13. Cost and Operational Behavior

Submitting an investigation can make paid OCI Generative AI requests.

Loading the customer comparison does not itself invoke the model in the reported implementation.

The agent caps execution at six tool calls. That cap is not a fixed cost or response-time guarantee.

The interface is served locally on loopback in the recorded environment. Loopback binding does not replace authentication or protect against every local access path.

## 14. Human Review

The current application retrieves records and generates text.

It does not implement:

- Refund execution.
- Technician scheduling.
- Customer-message delivery.
- A completed human approval workflow.

A recommended review process should check:

- Evidence supporting the diagnosis.
- Omitted warranty details.
- Unsupported currency or timelines.
- Customer claims presented as verified facts.
- Promises beyond the application's authority.
- Unnecessary sensitive information.

This review process is a recommendation, not a claim of an implemented feature.

## 15. Troubleshooting

| Symptom | Check |
|---|---|
| Page does not load | API process and port 4000 |
| Page loads without styling | Static asset requests and server responses |
| Comparison fails | Customer code, database access, and Supervisor credential configuration |
| Investigation fails | API response, OCI configuration, model access, and compartment selection |
| Question rejected | Input length and customer-code format |
| Trace appears only after completion | This matches the reported non-streaming response flow |
| Model promises a refund | Review the generated text; no refund tool is implemented |

Inspect errors without publishing passwords, private keys, or privileged customer responses.

## 16. Remaining Validation

Further work includes:

- Automated browser interaction tests.
- Loading, failure, and retry-state testing.
- Keyboard and screen-reader accessibility testing.
- Small-screen layout testing.
- Duplicate-submission and concurrent-request behavior.
- Request cancellation and timeout behavior.
- Caller and customer-level authorization.
- Independent protection or removal of privileged comparison access.
- Broader browser and static-file security testing.

These are validation targets, not completed capabilities.

## 17. Source Files

```text
web/index.html
web/app.js
web/style.css

api/src/server.ts
api/src/routes.ts
api/src/db.ts
api/src/agent.ts
```

## Summary

The interface makes the restricted investigation path and the privileged demonstration path visible in one local application.

The tool trace supports inspection of the model's retrieval choices. The comparison panel illustrates persona-dependent visibility.

Neither presentation replaces access control, output review, or broader security validation. The privileged comparison must remain a clearly separated demonstration capability.