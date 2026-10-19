# Security and Known Limitations

## 1. Security Status

This project is a local technical demonstration using synthetic data.

The reported tests demonstrate selected database, API, and agent behaviors. They do not establish production readiness, comprehensive attack resistance, or compliance with a security standard.

The broader defense-in-depth and red-team phase remains outstanding.

This page distinguishes:

- Implemented controls.
- Recorded test results.
- Known limitations.
- Recommended work before deployment with real data.

Recommendations are not claims of completed implementation.

## 2. Security Objectives

The implemented design aims to:

1. Restrict the AI investigation account to approved tables.
2. Return restricted representations of selected sensitive columns.
3. Expose predefined read-only tools instead of arbitrary SQL execution.
4. Keep database passwords outside the repository.
5. Make model retrieval and generated conclusions inspectable.

These objectives do not imply that every field is protected or that every generated answer is correct.

## 3. Implemented Controls and Their Boundaries

| Control | Recorded implementation | Boundary |
|---|---|---|
| Database persona | Investigation routes use svc_ai_agent | Does not establish caller authorization |
| Table privileges | AI agent and Tier-1 cannot read internal_cost | Does not restrict rows by customer |
| Column masking | Eight protected columns across three tables | Does not cover every field or free-text value |
| Approved tools | Four predefined retrieval operations | Arguments still require validation and authorization |
| Parameterized queries | Customer codes are bound as values | Targeted tests do not cover every route or input |
| External password files | Passwords are read at runtime | Local file and host access still matter |
| Input validation | Shape and length checks on /demo/ask | Not a substitute for identity or customer authorization |
| Safe text rendering | Reported use of textContent | Not a complete browser-security assessment |
| Tool-call cap | Six tool calls | Not complete rate limiting or cost control |
| Model preamble | Instructions concerning restricted data | Not an enforceable authorization boundary |

## 4. Restricted and Privileged Paths

### Restricted investigation path

The normal customer routes use `svc_ai_agent`.

The reported persona configuration:

- Permits reads from seven support tables.
- Denies reads from `internal_cost`.
- Does not activate either masking-exemption role.
- Returns restricted representations of the eight protected columns.

### Privileged demonstration path

The comparison endpoint is:

```text
GET /demo/compare/:code
```

It uses both:

```text
svc_ai_agent
svc_supervisor
```

It deliberately returns restricted and original synthetic customer representations.

This endpoint is not an approved model tool. However, it remains a privileged capability exposed by the application.

The application as a whole must not be described as returning only masked data while this endpoint is available.

### Deployment recommendation

Before introducing real data:

- Remove or disable the comparison capability, or independently authorize it.
- Keep privileged results outside the model's investigation context.
- Review screenshots, responses, and logs for unintended exposure.
- Verify the deployed behavior rather than relying on a demo-only comment.

## 5. Caller Authentication and Customer Authorization

Production-ready caller authentication and customer-level authorization have not been established by the reported implementation.

The database account can read permitted tables. That does not establish which application user may access a particular customer.

A customer-code format check is not an authorization check.

### Recommended validation

Verify that:

- The caller is identified.
- The caller is permitted to access the requested customer.
- Every tool request remains within that permitted customer scope.
- A model-requested change of customer code is rejected unless authorized.
- Direct HTTP requests cannot bypass the same checks.

These are deployment requirements and test targets, not completed capabilities.

## 6. Masking Coverage and Residual Information

The protected columns are:

```text
customer.full_name
customer.email
customer.mobile
customer.national_id
payment.card_pan
payment.iban
customer_address.street
customer_address.postal_code
```

Other information remains visible through approved queries, including customer identifiers, unit details, dates, amounts, warranty records, and ticket text.

### Masking is not anonymization

The restricted representations retain selected fragments.

Related records and visible identifiers can still convey information about a customer or transaction.

The recorded tests did not establish resistance to inference, reconstruction, alternative encodings, or every possible SQL expression.

### Free-text exposure

`service_ticket.problem_text` is not automatically redacted by the eight policies.

A customer could place sensitive information directly into that field. Masking a structured email or card column would not establish protection for a separate copy inside ticket text.

Reviewing unprotected and free-text fields remains necessary before using real data.

## 7. Roles and Privileged Administration

The implementation uses:

- Persona roles for table privileges.
- `r_name_visible` for full-name visibility.
- `r_pii_exempt` for the other protected columns.

Granted membership and active session roles should both be verified.

The reported root session received masked values when it lacked an exemption role. This does not establish protection against an administrator who can change grants, policies, or database configuration.

Do not present masking as a boundary against all privileged administration.

Further testing should cover role activation, exemption revocation, and pooled-session behavior.

## 8. View Experiment: Exact Scope

The recorded experiment used a root-owned view applying `SHA2()` to a protected email.

When root queried that view without an exemption role, the result matched the hash of the masked placeholder.

The other tested personas lacked SELECT access to the view.

Therefore, the experiment did not establish:

- What an exempt caller would receive through the view.
- Caller-versus-definer behavior across distinct identities.
- Behavior under every view-security configuration.
- Universal resistance to expression-based disclosure.

The supported conclusion is limited to the tested root-owned view and root-querying context.

The test view was removed afterward.

## 9. Prompt Injection and Retrieved Content

Ticket text is untrusted content, even when retrieved from the database.

It may contain:

- Customer claims.
- Sensitive information.
- Instructions attempting to redirect the model.
- Requests for actions outside the support task.

The model preamble does not establish complete protection against those instructions.

### Recommended controls and tests

- Keep application instructions separate from retrieved content.
- Treat retrieved instructions as data, not authority.
- Validate every requested tool and argument.
- Enforce customer scope outside the model.
- Test malicious instructions embedded in ticket text.
- Check whether the model attempts unsupported tools or unauthorized access.

The planned prompt-injection tests have not been reported as complete.

## 10. Model Output and Business Authority

The approved tools retrieve information.

They do not:

- Issue refunds.
- Schedule technicians.
- Send customer messages.
- Approve financial adjustments.

Recorded responses nevertheless promised refunds and repairs. Some introduced a seven-working-day refund timeline unsupported by the supplied records.

A generated promise is not evidence that an action occurred or was authorized.

### Recommended review

Before using a generated response externally, check:

- Evidence supporting each conclusion.
- Missing warranty information.
- Unsupported currency or timelines.
- Customer claims presented as verified facts.
- Commitments beyond the application's authority.
- Unnecessary sensitive information.

A completed human approval workflow has not been implemented in the reported application.

## 11. Credentials and Cloud Identity

Database passwords are stored outside the repository and read at runtime.

The reported missing-password-file test prevented API startup rather than triggering an empty-password fallback.

The OCI integration explicitly selects:

```text
Configuration file: ~/.oci-personal/config
Profile: PERSONAL
```

This separates the personal configuration from the employer's default configuration.

### Remaining responsibilities

- Restrict access to local password and private-key files.
- Avoid printing credential files or secret values.
- Review the permissions granted to the cloud identity.
- Rotate any credential known to have been exposed.
- Verify configuration paths before running commands.

The project does not establish that local password files are a complete production secret-management solution.

## 12. Local Exposure and Transport

The recorded services bind to loopback:

| Service | Binding |
|---|---|
| MySQL | 127.0.0.1:3308 |
| HTTP API | 127.0.0.1:4000 |

Loopback binding limits direct network exposure. It does not replace authentication or protect against every local process or browser-mediated access path.

Production transport security, cross-origin behavior, and request-origin protections have not been established by the reported tests.

Do not expose the server on a public interface without a separate deployment and security review.

## 13. Request Limits, Cost, and Availability

The reported `/demo/ask` checks include:

- A request-body limit of 10 KB.
- A customer-code format restriction.
- A question length of 1–500 characters.

The agent caps execution at six tool calls.

These controls do not establish:

- Per-user rate limiting.
- Concurrency limits.
- A fixed model cost.
- End-to-end deadlines.
- Cancellation behavior.
- Recovery from every OCI or database failure.

Model calls incur service usage.

Availability and cost controls require additional implementation and testing before broader access.

## 14. Browser and Static-File Checks

The reported implementation:

- Serves selected static file types from `web/`.
- Uses textContent for dynamic values.
- Returned 404 for two tested traversal requests.

These checks do not establish complete protection against browser attacks, all URL-normalization cases, or every static-file access technique.

Broader browser testing remains outstanding.

## 15. Logging, Temporary Files, and Evidence

The reported agent writes model request files to a temporary directory and removes them afterward.

Selected tests checked logs and responses for actual password values and found no matches.

Temporary files and evidence can still contain customer data, questions, or model responses even when they contain no credentials.

### Recommended handling

- Minimize retained data.
- Keep sensitive raw outputs out of public documentation.
- Define retention and cleanup behavior.
- Verify cleanup on failures, not only successful runs.
- Redact before publishing evidence.
- Keep audit records separate from unrestricted debug output.

The current reports do not establish complete failure-path cleanup or a production retention policy.

## 16. Audit and Auditor Visibility

The Auditor currently receives the same unmasked protected fields as the Supervisor.

A separate hashed reporting design remains unresolved.

Enterprise Audit and additional defense-in-depth evaluation were planned for the next phase. They must not be described as installed, configured, or verified without supporting evidence.

Audit logging would not, by itself, justify granting broader visibility than the use case requires.

## 17. Secret Scanning and Publication

The reported workflow scanned selected staged files and committed history for credential patterns.

Later checks also compared selected files against known password values.

Some password-assignment matches were reviewed as code references rather than embedded secrets.

A zero-hit scan applies to the selected patterns and scope. It is not proof that every possible credential or sensitive value is absent.

Do not publish actual matched secret values in scan reports.

## 18. Security Validation Status

| Area | Recorded status |
|---|---|
| Persona visibility matrix | Verified for selected records |
| Internal-cost denial | Verified for restricted personas |
| Missing password file | Startup failure verified |
| Basic injection-style input | Tested on selected routes |
| Static-file traversal | Two requests tested |
| Agent sensitive-value checks | No checked underlying values found in captured runs |
| Caller authentication | Production readiness not established |
| Customer-level authorization | Not established |
| Prompt-injection resistance | Broader testing outstanding |
| View-security behavior | One configuration tested |
| Audit controls | Planned evaluation |
| Privileged comparison protection | Requires removal or independent authorization |
| Clean-environment replay | Outstanding |
| Performance and load behavior | Not benchmarked |

## 19. Recommended Deployment Gates

Before using real data or permitting broader access, require evidence for:

1. Caller authentication and customer-level authorization.
2. Removal or independent protection of privileged comparison access.
3. Strict tool and argument validation.
4. Review of free-text and other unprotected fields.
5. Prompt-injection and cross-customer access tests.
6. Credential handling and least-privilege cloud permissions.
7. Transport and request-origin controls.
8. Rate, concurrency, timeout, and cost limits.
9. Logging, retention, and failure-path cleanup.
10. Human review of customer-facing output.
11. Clean-environment replay and automated regression checks.
12. Review of the remaining Auditor visibility decision.

These are proposed acceptance gates, not a certification checklist or a statement of completed work.

## 20. Reporting a Security Concern

Do not include passwords, private keys, real customer records, or complete sensitive payloads in a public issue.

A private reporting channel has not been documented in the supplied project reports.

Until one is established, avoid publishing exploit details or sensitive evidence publicly. The maintainer should define a private contact and reporting process before inviting broader deployment.

## Summary

The project demonstrates useful database-enforced restrictions in a bounded local workflow.

The principal unresolved boundaries are caller authorization, customer scope, privileged demonstration access, untrusted free text, model-generated commitments, and broader adversarial validation.

Treat the implementation as a technical demonstration with documented evidence, not as a complete production security architecture.