# Testing and Evidence

## 1. Purpose

This page documents what was tested, what the recorded results support, and what remains unverified.

The project evaluates three separate concerns:

1. Database access and protected-value visibility.
2. API and application behavior.
3. Model-selected retrieval and generated-answer quality.

A successful result in one area does not establish correctness in the others.

The recorded tests use synthetic demonstration data.

## 2. Evidence Status

The results below come from the reported development runs and committed evidence.

They are not a fresh execution of the tests each time this wiki page is read.

The project does not yet establish:

- A complete automated regression suite.
- A clean-environment setup replay.
- Comprehensive adversarial testing.
- Production readiness.
- Controlled performance benchmarks.

## 3. Evidence Files

| File | Recorded contents |
|---|---|
| docs/evidence/d2-verification-matrix.md | Four personas against eight protected columns, plus the internal-cost boundary |
| docs/evidence/d3-first-ai-diagnosis.md | Initial masked-data payload, model response, fact-check, and review notes |
| docs/evidence/d3-tool-calling-trace.md | Original tool-calling trace and three-run consistency comparison |
| docs/decisions/d1-findings.md | Implementation findings and design decisions |
| docs/learning/concept-guide.md | Explanations and corrected scope of selected findings |

Not every reported check has a dedicated committed raw-output artifact.

Where the available record is an implementation report rather than a preserved test transcript, that distinction should remain explicit.

## 4. Test Environment

The reported environment used:

| Component | Recorded configuration |
|---|---|
| Database | MySQL Enterprise Server, 26.7.0-commercial |
| Database schema | support |
| MySQL binding | 127.0.0.1, port 3308 |
| Application runtime | Node.js 24 |
| API binding | 127.0.0.1, port 4000 |
| Model | cohere.command-a-03-2025 |
| Model service | OCI Generative AI |
| Model region | me-riyadh-1 |
| Model serving mode | ON_DEMAND |
| OCI profile | PERSONAL |

Model access and service behavior can change. These settings describe the recorded runs rather than guaranteeing future availability.

## 5. Database Seed Verification

The reported seed counts were:

| Table | Rows |
|---|---|
| customer | 5 |
| customer_address | 5 |
| product_unit | 5 |
| warranty | 5 |
| sales_order | 5 |
| payment | 6 |
| service_ticket | 5 |
| internal_cost | 5 |

The additional payment supports the duplicate-payment scenario.

These counts are a baseline. They do not establish the current contents of an installation that has subsequently been modified.

## 6. Persona and Masking Verification

The consolidated pass logged in separately as:

```text
svc_ai_agent
svc_tier1
svc_supervisor
svc_auditor
```

It queried:

- Customer 1.
- Payment 1.
- Address 1.
- Internal costs for unit 1.

### Recorded visibility matrix

| Protected field | AI agent | Tier-1 | Supervisor | Auditor |
|---|---|---|---|---|
| full_name | Partial name | Original | Original | Original |
| email | Partial representation | Partial representation | Original | Original |
| mobile | Masked | Masked | Original | Original |
| national_id | Masked | Masked | Original | Original |
| card_pan | Masked | Masked | Original | Original |
| iban | Masked | Masked | Original | Original |
| street | [hidden] | [hidden] | Original | Original |
| postal_code | [hidden] | [hidden] | Original | Original |

District and city were identical across all four personas.

The evidence file was reported to have been compared by script with the captured query output before it was committed.

### Scope

The consolidated matrix verifies the selected records across all four personas.

It is not an exhaustive test of every row, malformed input, role combination, or possible SQL expression.

## 7. Internal-Cost Access Boundary

Each persona attempted to read `internal_cost`.

| Account | Recorded result |
|---|---|
| svc_ai_agent | ERROR 1142 |
| svc_tier1 | ERROR 1142 |
| svc_supervisor | Successful read |
| svc_auditor | Successful read |

This verifies table-level denial for the two restricted accounts in the tested configuration.

It does not establish customer-level authorization or protection against privileged configuration changes.

## 8. Policy Syntax Experiments

The implementation recorded these rejected attempts:

| Attempt | Reported error |
|---|---|
| Multiple WHEN clauses | ERROR 6566 |
| Nested CURRENT_ROLE_IN check | ERROR 6570 |
| Two separate role arguments to CURRENT_ROLE_IN | ERROR 1582 |

The working design uses a single top-level role check against a shared exemption role.

The two-role syntax was tested before removing the existing policies, preventing that rejected expression from becoming part of the replacement procedure.

These findings apply to the tested installation. They should not be generalized to every release without verification.

## 9. View and Hash Experiment

### Question

Would a view applying `SHA2()` to a protected email receive the original email or the masked representation?

### Recorded setup

- A test view was created by root.
- It used SQL SECURITY DEFINER.
- Root had no exemption role.
- Root queried the view.
- Python independently calculated hashes for the original and masked values.

### Result

The view's returned hash matched the masked placeholder.

### Important limitation

The AI-agent and Supervisor accounts were denied SELECT access to the test view.

Their failed requests did not establish what either account would have received if access had been granted.

The experiment therefore supports this specific conclusion:

In the tested root-owned view and root-querying context, SHA2 received the masked representation.

It does not settle caller-versus-definer behavior across different security configurations.

The test view was removed afterward.

## 10. API Verification

### Initial API checks

| Check | Recorded result |
|---|---|
| GET /health | 200 |
| Known customer lookup | 200 with restricted values |
| Unknown customer lookup | 404, not_found |
| URL-encoded injection-style customer code | 404 |
| Customer count after injection-style request | Still 5 |
| Missing AI-agent password file | Startup failed with exit code 1 |
| Type checking | Passed |

The injection-style request was treated as a literal customer code.

This is a targeted check, not proof that the entire application is immune to SQL injection.

### Additional customer routes

| Check | Recorded result |
|---|---|
| CUST-0002 warranty | 200 |
| CUST-0002 orders | 200 |
| CUST-0002 tickets | 200 |
| Unknown customer on the three sub-routes | 404 |
| Unknown customer sub-route | 404 |
| Injection-style code on orders route | 404 |

The orders response contained one order with two payments. Card and IBAN values remained restricted.

### Untested empty-data case

The implementation was reported to return an empty array for an existing customer without matching unit or warranty records.

That case was not exercised against the seeded database because every seeded customer had a unit.

## 11. Initial AI Diagnosis

The first diagnosis used a combined payload fetched through the restricted API.

The payload contained:

```text
customer
warranty
orders
tickets
```

The model was asked to identify the unit and coverage, examine payments, and draft a customer reply.

### Recorded results

| Check | Result |
|---|---|
| Unit and warranty details | Correct |
| Two equal payments against one order | Identified |
| Payment timing | Described as within two minutes |
| Checked underlying sensitive values in the response | None observed |
| Customer reply | Required editing |

### Review findings

The response:

- Introduced a dollar symbol without a supplied currency field.
- Promised repair and refund actions without authority to execute them.
- Treated the customer's purchase description as independently verified.
- Used the partial name directly in the greeting.

The full response and review notes were committed in `d3-first-ai-diagnosis.md`.

### Payload reconstruction

The original scratch files were deleted after the run.

Before creating the evidence file, the API payload was fetched again and reported to match the earlier payload.

This supports consistency of the reconstructed input. It does not prove that rerunning the model will reproduce the same answer.

## 12. Tool-Calling Consistency Check

The original tool-calling investigation was followed by two additional runs using the same agent implementation and default task.

### Recorded comparison

| Observation | Run 1 | Run 2 | Run 3 |
|---|---|---|---|
| Tools requested | All four | Tickets and orders | All four |
| Model calls | 2 | 2 | 2 |
| Tool-call cap reached | No | No | No |
| Duplicate-payment issue identified | Yes | Yes | Yes |
| Warranty active status explicitly stated | No | No | No |
| Unsupported dollar symbol | Yes | No | Yes |
| Unsupported seven-working-day refund timeline | Yes | No | Yes |
| Checked underlying sensitive values found | None | None | None |

The phrase "extended warranty" in a billing sentence was not counted as a verified statement of coverage.

### Interpretation

The duplicate-payment finding appeared in all three runs.

Warranty status was omitted from all three customer-facing replies, including runs that retrieved the warranty.

The currency symbol and refund timeline appeared in two runs each.

These are observations from three runs of one scenario. They are not statistical reliability estimates or proof of a structural model limitation.

### Evidence preservation

The original trace and answer were preserved.

The additional runs were summarized in a comparison section rather than stored there as complete verbatim transcripts.

## 13. Later Summary-Oriented Request

The UI integration test submitted:

```text
What's going on with this customer?
```

The reported response:

- Requested all four tools.
- Used two model calls.
- Identified the payment issue.
- Explicitly stated that the warranty was active until 2 May 2028.
- Added no currency symbol.
- Promised no refund timeline.

The response still attributed the payments to an extended warranty without an independent order description confirming that purchase.

The different result suggests task framing may influence the answer. The prompt changed, and only one such follow-up was reported, so causation is not established.

## 14. Sensitive-Value Checks

The reported checks compared captured agent arguments, results, and answers against known underlying values for the test customer.

The checked fields included:

- Complete card number.
- Complete IBAN.
- Email.
- Mobile.
- National ID.
- Surname.
- Street.
- Postal code.

No matches were reported in the tested agent traces and answers.

### Scope of the claim

This does not mean that every value supplied to the model was masked.

The model still received operational information such as identifiers, unit details, amounts, dates, and ticket text.

The checks also do not establish resistance to inference, partial disclosure, alternative encodings, or sensitive content in unprotected fields.

The privileged comparison endpoint intentionally returns original synthetic customer values and is outside this agent-path result.

## 15. Web Interface Verification

The reported checks included:

| Check | Result |
|---|---|
| Root HTML page | 200 |
| Stylesheet and browser script | 200 with expected content types |
| Comparison for known customer | 200 |
| Comparison for unknown customer | 404 |
| POST /demo/ask | 200 with trace and answer |
| Invalid code | 400 |
| Empty question | 400 |
| Non-JSON body | 400 |
| DELETE /health | 405 |
| Two tested path-traversal requests | 404 |

A browser inspection confirmed the layout and comparison colors.

The paid investigation was tested through the HTTP endpoint. The browser inspection did not submit another investigation.

This is not equivalent to a complete automated browser interaction test.

The implementation returns the trace and answer after completion. Continuous streaming was not established.

## 16. Secret and Publication Checks

Reported publication checks included:

- Pattern scans of staged or committed files.
- Scans before and after the initial public push.
- Checks against actual password values in selected later changes.
- Checks for known underlying customer values in agent evidence.

Some password-assignment pattern matches were reviewed as code references to a password variable rather than embedded secret values.

A zero-hit scan is evidence about the selected patterns and files. It is not proof that every possible secret or sensitive value is absent.

Do not publish scan matches containing actual credentials.

## 17. Outstanding Validation

The following remain separate work items:

| Area | Outstanding validation |
|---|---|
| Authorization | Caller identity and customer-level access |
| Tool execution | Unknown tools, malformed arguments, and cross-customer requests |
| Execution limits | Cap exhaustion, repeated calls, cancellation, and timeouts |
| Model integration | OCI failure handling and response validation |
| Retrieved content | Prompt injection and sensitive free-text content |
| Database behavior | Additional role and view-security configurations |
| UI | Automated interaction, accessibility, and concurrent submissions |
| Deployment | Removal or authorization of privileged comparison |
| Reproducibility | Complete clean-environment replay |
| Performance | Controlled latency, throughput, and usage measurements |
| Defense in depth | Audit and other planned controls |

These items must not be presented as completed tests.

## 18. Recommended Format for Future Evidence

For future test records, capture:

1. Test identifier and objective.
2. Source revision.
3. Environment and relevant configuration.
4. Exact input or a safely retained input artifact.
5. Expected behavior.
6. Actual output and status.
7. Pass, fail, or inconclusive result.
8. Scope and limitations.
9. Cleanup and data-state verification.
10. Evidence-file location.

For model tests, additionally record:

- Model identifier.
- Generation settings.
- Prompt version.
- Tool definitions.
- Tool arguments and results.
- Model-call and tool-call counts.
- Final answer.
- Factual and sensitive-value review.

This is a recommended evidence format, not a claim that every existing record contains every field.

## Summary

The recorded tests demonstrate the intended persona visibility, restricted API behavior, and useful AI-assisted investigation for the seeded scenario.

They also document incomplete answers and unsupported model-generated details.

The evidence supports bounded conclusions about the tested environment. It does not establish universal data protection, production readiness, or guaranteed model correctness.