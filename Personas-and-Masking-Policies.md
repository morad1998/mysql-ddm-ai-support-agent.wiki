# Personas and Masking Policies

## 1. Purpose

The application separates table access from sensitive-value visibility.

A persona role determines which tables an account can read. A masking policy determines whether an accessible protected column returns its original value or a restricted representation.

Two additional exemption roles allow these decisions to be managed independently:

- `r_name_visible` controls full customer-name visibility.
- `r_pii_exempt` controls visibility of the other seven protected columns.

This page describes the implemented demonstration configuration and its recorded verification results.

## 2. Core Concepts

### Database account

An account is the identity used to connect to MySQL.

The demonstration uses four separate accounts:

```text
svc_ai_agent
svc_tier1
svc_supervisor
svc_auditor
```

Each account has its own password, stored outside the repository.

### Persona role

A persona role carries the account's table privileges.

For example, `r_ai_agent` grants access to the tables required for customer investigation but not to `internal_cost`.

### Exemption role

An exemption role acts as a badge checked by a masking policy.

The two exemption roles have no table privileges of their own. Holding a badge does not, by itself, grant access to a table.

### Masking policy

A masking policy contains the conditional expression attached to a protected column.

In this implementation:

- A session with the relevant active exemption role receives the original value.
- A session without that active exemption role receives the policy's restricted representation.

Granted role membership and the roles active in a session should both be verified.

## 3. Accounts and Role Membership

| Account | Persona role | Name exemption | Other PII exemption |
|---|---|---|---|
| svc_ai_agent | r_ai_agent | None | None |
| svc_tier1 | r_tier1 | r_name_visible | None |
| svc_supervisor | r_supervisor | r_name_visible | r_pii_exempt |
| svc_auditor | r_auditor | r_name_visible | r_pii_exempt |

The verified default-role configuration is:

```sql
SET DEFAULT ROLE r_ai_agent
TO 'svc_ai_agent'@'localhost';

SET DEFAULT ROLE r_tier1, r_name_visible
TO 'svc_tier1'@'localhost';

SET DEFAULT ROLE r_supervisor, r_name_visible, r_pii_exempt
TO 'svc_supervisor'@'localhost';

SET DEFAULT ROLE r_auditor, r_name_visible, r_pii_exempt
TO 'svc_auditor'@'localhost';
```

These statements describe the final configuration. They assume the accounts and role grants already exist.

The committed role script is the source of truth for provisioning.

## 4. Table-Access Matrix

| Table | AI agent | Tier-1 | Supervisor | Auditor |
|---|---|---|---|---|
| customer | SELECT | SELECT | SELECT | SELECT |
| customer_address | SELECT | SELECT | SELECT | SELECT |
| product_unit | SELECT | SELECT | SELECT | SELECT |
| warranty | SELECT | SELECT | SELECT | SELECT |
| sales_order | SELECT | SELECT | SELECT | SELECT |
| payment | SELECT | SELECT | SELECT | SELECT |
| service_ticket | SELECT | SELECT | SELECT | SELECT |
| internal_cost | Denied | Denied | SELECT | SELECT |

The persona roles contain 30 table-level SELECT grants in total:

- Seven for the AI agent.
- Seven for Tier-1.
- Eight for the Supervisor.
- Eight for the Auditor.

No masking policy is attached to `internal_cost`. The two restricted personas are denied access to the table itself.

These SELECT grants do not implement customer-level row authorization. An account's ability to read a table must not be confused with permission for an application user to access every customer's records.

## 5. Protected-Column Matrix

| Column | AI agent | Tier-1 | Supervisor | Auditor |
|---|---|---|---|---|
| customer.full_name | First name and final-word initial | Original | Original | Original |
| customer.email | Partial representation | Partial representation | Original | Original |
| customer.mobile | Mask prefix and last four digits | Same restriction | Original | Original |
| customer.national_id | Mask prefix and last four digits | Same restriction | Original | Original |
| payment.card_pan | mask_pan output | mask_pan output | Original | Original |
| payment.iban | Masked prefix and last four characters | Same restriction | Original | Original |
| customer_address.street | [hidden] | [hidden] | Original | Original |
| customer_address.postal_code | [hidden] | [hidden] | Original | Original |

The name column has a different exemption group from the other seven columns.

This distinction is why the implementation uses two badges rather than one combined exemption role.

## 6. Policy Inventory

| Policy | Attached column | Exemption role |
|---|---|---|
| mp_full_name | customer.full_name | r_name_visible |
| mp_email | customer.email | r_pii_exempt |
| mp_mobile | customer.mobile | r_pii_exempt |
| mp_national_id | customer.national_id | r_pii_exempt |
| mp_pan | payment.card_pan | r_pii_exempt |
| mp_iban | payment.iban | r_pii_exempt |
| mp_street | customer_address.street | r_pii_exempt |
| mp_postal | customer_address.postal_code | r_pii_exempt |

There are eight support policies.

The separate experimental policy `mp_ssn_spike` brings the recorded server-wide total to nine. That experimental policy is not part of the support application's eight-column policy set.

## 7. Policy Expressions

The following expressions document the implemented transformations.

Where a masking character is required, these examples use `CHAR(42)` instead of a literal asterisk. They express the same intended transformation without reproducing the formatting issue encountered while copying the wiki text.

These are reference definitions, not a migration script. Do not run them over existing policies without reviewing the current database state.

### 7.1 Customer name

```sql
CREATE MASKING POLICY mp_full_name(c) CASE
  WHEN CURRENT_ROLE_IN('r_name_visible') THEN c
  ELSE CONCAT(
    SUBSTRING_INDEX(c, ' ', 1),
    ' ',
    LEFT(SUBSTRING_INDEX(c, ' ', -1), 1),
    '.'
  )
END;
```

Observed example:

```text
Yousef Al-Harbi becomes Yousef A.
```

This expression uses the first and final space-separated words. It is a demonstration rule, not a comprehensive parser for personal names.

All five seeded surnames begin with the same initial. The surname initial therefore adds little distinguishing information in this dataset.

Use stable identifiers such as `customer_id` or `customer_code` rather than a masked name to identify records.

### 7.2 Email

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

The restricted representation preserves the first character and the domain.

It does not validate email syntax.

### 7.3 Mobile number

```sql
CREATE MASKING POLICY mp_mobile(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE CONCAT(
    REPEAT(CHAR(42), 6),
    RIGHT(c, 4)
  )
END;
```

The expression uses a fixed six-character prefix. It does not preserve the original length for every possible input.

### 7.4 National ID

```sql
CREATE MASKING POLICY mp_national_id(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE CONCAT(
    REPEAT(CHAR(42), 6),
    RIGHT(c, 4)
  )
END;
```

The demonstration retains the final four characters and replaces the preceding portion with a fixed prefix.

### 7.5 Card number

```sql
CREATE MASKING POLICY mp_pan(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE mask_pan(c)
END;
```

For the seeded 16-digit card values, the observed output used X characters followed by the final four digits.

That observation should not be generalized to every possible card format without testing.

### 7.6 IBAN

```sql
CREATE MASKING POLICY mp_iban(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE CONCAT(
    REPEAT(CHAR(42), CHAR_LENGTH(c) - 4),
    RIGHT(c, 4)
  )
END;
```

This expression derives the mask length from the input length.

The seeded IBANs were tested. Short, malformed, or differently formatted inputs require separate validation.

### 7.7 Street

```sql
CREATE MASKING POLICY mp_street(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE '[hidden]'
END;
```

### 7.8 Postal code

```sql
CREATE MASKING POLICY mp_postal(c) CASE
  WHEN CURRENT_ROLE_IN('r_pii_exempt') THEN c
  ELSE '[hidden]'
END;
```

District and city remain visible in the current demonstration.

## 8. Attaching a Policy

Creating a policy and attaching it to a column are separate operations.

For example:

```sql
ALTER TABLE customer
  MODIFY COLUMN email VARCHAR(254)
  NOT NULL MASKING POLICY mp_email;
```

The attachment can be inspected using:

```sql
SHOW CREATE TABLE support.customer;
```

The policy definition can be inspected using:

```sql
SHOW CREATE MASKING POLICY mp_email;
```

The complete application definitions and attachments are maintained in:

```text
database/02_policies/01_pii_masking_policies.sql
```

## 9. Verification Approach

The project tested the configuration by logging in separately as each persona.

### Session identity and active roles

Run in the persona's own session:

```sql
SELECT CURRENT_USER(), CURRENT_ROLE();
```

This checks the session context rather than inferring identity from the appearance of returned values.

Masked output alone does not prove the connection uses `svc_ai_agent`: the reported root session also received masked values when it lacked an exemption role.

### Protected-column queries

```sql
SELECT
  customer_id,
  full_name,
  email,
  mobile,
  national_id
FROM support.customer
WHERE customer_id = 1;
```

```sql
SELECT
  payment_id,
  card_pan,
  iban
FROM support.payment
WHERE payment_id = 1;
```

```sql
SELECT
  address_id,
  street,
  district,
  city,
  postal_code
FROM support.customer_address
WHERE address_id = 1;
```

### Privilege boundary

```sql
SELECT
  unit_id,
  standard_cost,
  margin_pct
FROM support.internal_cost
WHERE unit_id = 1;
```

Recorded outcomes:

| Persona | internal_cost result |
|---|---|
| svc_ai_agent | ERROR 1142 |
| svc_tier1 | ERROR 1142 |
| svc_supervisor | Successful read |
| svc_auditor | Successful read |

The consolidated results are recorded in:

```text
docs/evidence/d2-verification-matrix.md
```

## 10. Build-Specific Findings

The tested installation reported `26.7.0-commercial`.

During implementation:

| Attempt | Reported result |
|---|---|
| Multiple WHEN clauses | ERROR 6566 |
| Nested CURRENT_ROLE_IN check | ERROR 6570 |
| Two separate role arguments to CURRENT_ROLE_IN | ERROR 1582 |

The adopted policies use one top-level role check against one shared badge.

These are observations from the tested installation, not a claim that every MySQL release has identical restrictions.

## 11. Scope of the View Experiment

A root-owned test view applied `SHA2()` to the protected email column.

When root queried the view without an exemption role, the returned hash matched the masked placeholder rather than the original email.

Independent Python calculations confirmed that comparison.

The other personas lacked SELECT access to the test view. Their denied queries did not establish what they would have received if access had been granted.

The experiment therefore does not settle caller-versus-definer behavior across all view configurations.

The test view was removed afterward.

## 12. Security Limitations

### Masking is not anonymization

Visible fragments, customer identifiers, relationships, and other accessible fields can still reveal information.

### Free text is a separate exposure path

The policies do not automatically redact sensitive information typed into `service_ticket.problem_text` or other unprotected fields.

### Privileged accounts remain privileged

A masked result in one root session does not establish protection against an administrator who can change roles, policies, or database configuration.

### Application authorization remains necessary

Table-level SELECT access does not enforce which customer an application caller may investigate.

### The comparison endpoint exposes privileged results

The demo comparison route deliberately uses a Supervisor connection. It must be removed, disabled, or independently authorized before using real data.

### Model correctness is a separate concern

The recorded model responses included unsupported details and commitments. Masking does not validate those statements or authorize business actions.

## 13. Open Items

Further work includes:

- Testing additional role-activation and exemption-revocation scenarios.
- Testing view behavior with distinct caller and definer contexts.
- Reviewing malformed and edge-case values for each expression.
- Reviewing sensitive content outside the protected columns.
- Resolving the Auditor hashed-reporting design.
- Evaluating audit controls and broader adversarial tests.

## 14. Source Files

```text
database/
  02_policies/
    01_pii_masking_policies.sql

  03_roles_accounts/
    01_roles_and_grants.sql

docs/
  decisions/
    d1-findings.md

  evidence/
    d2-verification-matrix.md

  learning/
    concept-guide.md
```

## Summary

Persona roles control table access. Independent exemption roles control protected-value visibility.

The verified configuration allows Tier-1 support to see full names without exposing the other protected fields, while the AI agent receives restricted representations and cannot read internal costs.

The policy matrix is one layer of the design. Customer authorization, privileged demonstration access, free-text exposure, and model-output review remain separate responsibilities.
