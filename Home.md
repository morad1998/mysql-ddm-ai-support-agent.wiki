# MySQL DDM AI Support Agent

## Database-enforced data masking for AI-assisted support

This project demonstrates an AI support assistant that investigates customer, warranty, and payment records through a restricted MySQL account.

The architecture combines database privileges, column-level masking policies, parameterized API queries, and predefined read-only AI tools.

The central design principle is simple:

> Give the assistant enough information to investigate a problem without unnecessarily exposing complete sensitive values.

## What the application does

The assistant supports an air-conditioning after-sales scenario. It can:

- Retrieve a customer record.
- Check the customer's units and warranty records.
- Inspect orders and associated payments.
- Read support tickets.
- Produce an investigation summary or a draft customer response.

The demonstration includes a customer with an active extended warranty and two equal payments against one order, recorded 105 seconds apart.

All demonstration data is synthetic.

## Architecture

    Browser interface or CLI
              |
              v
       Agent orchestration
              |
              v
    OCI Generative AI / Cohere Command A
              |
       Model requests tools
              |
              v
      Approved read-only API
              |
              v
    MySQL connection: svc_ai_agent
              |
              v
    Privilege checks and masking policies
              |
              v
       Restricted query results

The model selects from approved tools. It does not receive database credentials or an arbitrary SQL execution tool.

### Technology stack

| Layer | Implementation |
|---|---|
| Database | MySQL Enterprise Server |
| API | Node.js 24 and TypeScript |
| Database driver | mysql2 |
| HTTP server | Node.js built-in http module |
| Model | Cohere Command A |
| Model access | OCI Generative AI through the native OCI CLI |
| Interface | HTML, CSS, and JavaScript |

## Access-control model

Four database personas provide different visibility.

| Persona | Customer name | Other protected fields | Internal costs |
|---|---|---|---|
| AI agent | Partially masked | Masked | Denied |
| Tier-1 support | Full name | Masked | Denied |
| Supervisor | Full name | Unmasked | Allowed |
| Auditor | Full name | Unmasked | Allowed |

Two independent exemption roles support these distinctions:

- `r_name_visible`: permits full customer names.
- `r_pii_exempt`: permits unmasked values for the other protected columns.

The Auditor currently has the same protected-field visibility as the Supervisor. A separate hashed reporting design remains an open item.

### Protected columns

| Table | Columns with masking policies |
|---|---|
| customer | full_name, email, mobile, national_id |
| payment | card_pan, iban |
| customer_address | street, postal_code |

The `internal_cost` table uses privilege-based denial rather than masking for the AI-agent and Tier-1 personas.

## Agent tools

| Tool | Purpose |
|---|---|
| find_customer | Retrieve the restricted customer representation |
| get_warranty | Retrieve unit and warranty records |
| get_orders | Retrieve orders with associated payments |
| get_tickets | Retrieve support tickets |

The tool-calling loop is capped at six tool calls.

## Demonstration interface

The browser interface provides:

- A customer-code and question form.
- A display of the tool trace and final answer.
- A side-by-side comparison of masked and unmasked customer records.

**Security boundary:** the comparison endpoint deliberately uses both AI-agent and Supervisor connections. It exists for a controlled demonstration using synthetic data.

It is not part of the agent's tool set. Before deployment with real data, this capability must be removed, disabled, or independently authorized. A demo-only code comment is not an access control.

## Observed results

The recorded tests demonstrated:

- Expected visibility across four personas and eight protected columns.
- Denied access to internal costs for the two restricted personas.
- Identification of the duplicate-payment issue in three of three customer-reply runs.
- No occurrences of the checked underlying sensitive values in the captured agent traces and answers.

The model also introduced unsupported details in some responses, including a currency symbol and a refund timeline.

Warranty-status reporting varied with the task: it was omitted from three customer-reply runs but included in a later summary-oriented test.

These are bounded observations, not a guarantee of behavior across every prompt or configuration.

## Documentation map

The following wiki sections form the recommended reading order:

1. **Architecture Overview**
   - Components, request flow, and trust boundaries.

2. **Database Schema**
   - Tables, relationships, and synthetic test data.

3. **Personas and Masking Policies**
   - Privileges, exemption roles, and column visibility.

4. **Development Setup**
   - Prerequisites, configuration, and startup sequence.

5. **API Reference**
   - Routes, request validation, and response behavior.

6. **AI Agent and Tool Calling**
   - Tool definitions, execution loop, and limits.

7. **Web Interface**
   - Investigation panel and demonstration comparison.

8. **Testing and Evidence**
   - Persona matrix, model traces, and consistency checks.

9. **Security and Known Limitations**
   - Demonstration boundaries and unfinished validation.

10. **Lessons Learned**
    - Implementation findings and model-behavior observations.

These are planned wiki sections. Until those pages are created, use the repository documentation listed below.

## Repository documentation

| Location | Contents |
|---|---|
| database/00_install/ | Component installation notes and verification queries |
| database/01_schema/ | Table definitions and synthetic seed data |
| database/02_policies/ | Masking policies and column attachments |
| database/03_roles_accounts/ | Persona roles and grants |
| api/ | API and tool-calling agent source |
| web/ | Browser interface |
| docs/decisions/d1-findings.md | Recorded implementation findings |
| docs/evidence/d2-verification-matrix.md | Persona-by-column verification |
| docs/evidence/d3-first-ai-diagnosis.md | Initial masked-data diagnosis |
| docs/evidence/d3-tool-calling-trace.md | Tool-calling evidence and consistency checks |
| docs/learning/concept-guide.md | Beginner-friendly concept guide |

## Current status and limitations

The database, API, tool-calling agent, and demonstration interface have been implemented and tested in the reported development environment.

Further work includes:

- Broader red-team and prompt-injection testing.
- Additional caller-versus-definer view experiments.
- Audit and defense-in-depth evaluation.
- Review of sensitive information in unprotected and free-text fields.
- Clean-environment setup replay.
- Controlled performance benchmarking.

No controlled performance benchmark has been completed.

This is an educational implementation and technical demonstration, not a production security certification.

## License

The repository is distributed under the MIT License. See the repository's LICENSE file for the applicable terms.
