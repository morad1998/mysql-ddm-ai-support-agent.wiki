# Development Setup

## 1. Scope

This page describes the recorded Windows development environment and the sequence used to prepare and run the application.

There are two different starting points:

- An existing environment with the database and accounts already configured.
- A fresh environment requiring MySQL components, schema, accounts, and policies.

The project has been tested in its original development environment. A complete clean-environment replay remains outstanding.

Do not treat the repository as a fully automated installer.

## 2. Prerequisites

| Requirement | Purpose |
|---|---|
| MySQL Enterprise Server with the required masking components | Database and column masking |
| MySQL command-line client | Installation and database verification |
| Node.js 24 | API and agent runtime |
| npm | Install application dependencies |
| Git | Retrieve and manage the source |
| OCI CLI | Submit model requests |
| Personal OCI credentials and permissions | Access OCI Generative AI |
| Access to the configured model and compartment | Run AI investigations |

The recorded database installation reported:

```text
26.7.0-commercial
```

This identifies the tested installation. Compatibility with other releases must be verified rather than assumed.

## 3. Recorded Local Layout

The original environment uses:

```text
D:\morad\
  mysql-ddm-ai-support-agent\
    api\
    database\
    docs\
    web\

  mysql-enterprise-26.7.0\
    server\
    data\
    secrets\
    my.ini
```

The database installation and secrets directory are outside the Git repository.

These are development-machine paths, not required directory names for every installation. Review path references in the source before using a different layout.

### Local service bindings

| Service | Address | Port |
|---|---|---|
| MySQL | 127.0.0.1 | 3308 |
| API and browser interface | 127.0.0.1 | 4000 |

Port 3307 belongs to a separate project in the original environment and must not be modified.

## 4. Retrieve and Inspect the Repository

Obtain a local copy of the project repository.

Before running installation scripts, inspect:

```text
README.md

database/00_install/

database/01_schema/

database/03_roles_accounts/01_roles_and_grants.sql

database/02_policies/01_pii_masking_policies.sql

api/package.json
api/src/db.ts
api/src/agent.ts
```

Confirm that the checked-out version contains both `api/` and `web/` before following the application startup sections.

The README may describe an earlier implementation milestone. Use the source files and committed evidence to establish which features are present in your checkout.

## 5. Existing Environment: Quick Start

Use this path only when MySQL, the support schema, persona accounts, password files, and OCI configuration already exist.

### Step 1: Check runtime tools

In PowerShell:

```powershell
node --version
npm --version
git --version
oci --version
```

The reported application runtime used Node.js 24.

### Step 2: Check local listeners

```powershell
Get-NetTCPConnection -State Listen -LocalPort 3308
```

Confirm that the intended MySQL instance owns the listener.

Before starting the API, check whether port 4000 is already in use:

```powershell
Get-NetTCPConnection -State Listen -LocalPort 4000
```

If no listener exists, PowerShell may report that no matching objects were found.

Do not stop an unidentified process merely to free a port.

### Step 3: Install dependencies

From the repository's `api` directory:

```powershell
npm install
npm run typecheck
```

The reported project dependencies include:

- `mysql2` as a runtime dependency.
- TypeScript and Node.js type definitions as development dependencies.

Use the committed package files to determine the versions for your checkout.

### Step 4: Start the application

```powershell
npm start
```

Keep the terminal open while using the application.

Open the local loopback address on port 4000 in a browser.

The same server serves the interface and API.

### Step 5: Verify the API

In another PowerShell terminal:

```powershell
curl.exe -i 127.0.0.1:4000/health
```

Expected response body:

```json
{
  "status": "ok",
  "persona": "svc_ai_agent"
}
```

This is a liveness response. It does not perform a database query and does not independently prove the database connection identity.

Test a database-backed route:

```powershell
curl.exe -i 127.0.0.1:4000/customers/CUST-0001
```

The recorded result contains the partially masked name `Yousef A.` and restricted contact and identity values.

Do not publish complete privileged records or credentials when reporting a failed test.

## 6. Fresh Environment: Database Preparation

Skip this section if the database is already configured.

Do not initialize an existing data directory or rerun seed scripts without reviewing their effects.

### Step 1: Prepare the isolated MySQL instance

The original environment used a dedicated configuration file with:

- Its own data directory.
- Port 3308.
- A loopback bind address.

Database initialization is a one-time operation on a new data directory.

The original setup used insecure initialization followed immediately by setting a random root password. That historical sequence is not a recommendation to leave any account passwordless.

Use the installation procedure appropriate to your server package. This wiki does not provide a complete unattended server installer.

### Step 2: Install the masking components

The recorded installation required:

```text
component_masking
component_masking_functions
component_object_policy
```

The implementation encountered a dependency when installing `component_masking_functions` without `component_masking`.

The working installation used the shipped scripts:

```text
masking_functions_install.sql
install_component_object_policy.sql
```

Review the repository's `database/00_install/` files and locate the corresponding scripts in your installed server package.

The repository installation files include explanatory notes and verification queries. Do not assume they independently install every component without following their instructions.

Verification examples:

```sql
SELECT mask_ssn('123-45-6789');

SHOW TABLES FROM mysql
LIKE 'column_masking_policies';
```

Successful function execution and the policy backing table are preliminary checks. Verify an attached policy separately.

### Step 3: Create the schema and seed data

Review and execute the schema files in order:

```text
database/01_schema/01_customer_tables.sql
database/01_schema/02_product_warranty.sql
database/01_schema/03_orders_payments.sql
database/01_schema/04_tickets_costs.sql
database/01_schema/05_seed_synthetic_data.sql
```

Confirm the `support` database exists before executing statements that depend on it.

Expected seed counts:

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

The seed file is not established as safe for repeated execution. Do not rerun it blindly against populated tables.

### Step 4: Provision persona accounts and roles

Review:

```text
database/03_roles_accounts/01_roles_and_grants.sql
```

The repository intentionally does not contain usable account passwords.

CREATE USER statements were recorded as placeholder comments. Those comments do not create accounts.

Provision the four accounts with locally generated passwords before executing role-to-account grants:

```text
svc_ai_agent
svc_tier1
svc_supervisor
svc_auditor
```

Preserve the intended account host configuration:

```text
localhost
```

The final roles include:

```text
r_ai_agent
r_tier1
r_supervisor
r_auditor
r_name_visible
r_pii_exempt
```

Use a secure local provisioning procedure. Do not place real passwords into tracked SQL files, terminal transcripts, screenshots, or documentation.

### Step 5: Apply masking policies

After the required roles and accounts are prepared, review and execute:

```text
database/02_policies/01_pii_masking_policies.sql
```

This file defines eight policies and attaches them to the protected columns.

The intended preparation order is:

```text
Component installation
  |
  v
Schema creation
  |
  v
Synthetic seed data
  |
  v
Account and role provisioning
  |
  v
Masking policies and attachments
  |
  v
Persona verification
```

Do not use an older recovery note that places policy installation before role provisioning.

## 7. Password Files

The recorded environment stores password files outside the repository:

```text
D:\morad\mysql-enterprise-26.7.0\secrets\
  svc_ai_agent.pwd
  svc_tier1.pwd
  svc_supervisor.pwd
  svc_auditor.pwd
```

Each file must contain the password actually assigned to the corresponding database account.

The normal API path requires the AI-agent password.

The demonstration comparison additionally requires the Supervisor password.

The reported AI-agent password-file override is:

```text
DDM_AI_AGENT_PWD_FILE
```

Example PowerShell configuration:

```powershell
$env:DDM_AI_AGENT_PWD_FILE = 'D:\secure-local-path\svc_ai_agent.pwd'
```

This variable contains a file path, not the password itself.

Review `api/src/db.ts` for the exact path handling supported by your checkout. Do not assume the Supervisor path uses the same override.

Restrict password-file access to the intended local user.

The reported missing-file test caused startup to fail rather than use an empty-password fallback.

## 8. Verify Database Identity and Visibility

Log in separately as each persona using your secure local credential procedure.

Run:

```sql
SELECT CURRENT_USER(), CURRENT_ROLE();
```

Then verify the protected customer fields:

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

Verify the internal-cost boundary:

```sql
SELECT
  unit_id,
  standard_cost,
  margin_pct
FROM support.internal_cost
WHERE unit_id = 1;
```

Expected outcomes:

| Persona | Name visibility | Other protected fields | Internal costs |
|---|---|---|---|
| AI agent | Partial | Masked | Denied |
| Tier-1 | Full | Masked | Denied |
| Supervisor | Full | Original | Allowed |
| Auditor | Full | Original | Allowed |

Compare the results with:

```text
docs/evidence/d2-verification-matrix.md
```

## 9. Configure OCI Generative AI Access

The tested integration uses:

| Setting | Value |
|---|---|
| Region | me-riyadh-1 |
| Model | cohere.command-a-03-2025 |
| Serving mode | ON_DEMAND |
| Profile | PERSONAL |
| Configuration file | ~/.oci-personal/config |

Every OCI command must explicitly select the intended configuration file and profile.

For example:

```powershell
oci generative-ai-inference chat-result chat `
  --config-file "$HOME/.oci-personal/config" `
  --profile PERSONAL `
  --region me-riyadh-1 `
  --help
```

This checks command availability. It does not prove model access.

The agent also depends on compartment selection. The reported implementation looks up the compartment named:

```text
mysql-jdv-quality-inspection
```

Review `api/src/agent.ts` before running the agent in another tenancy. Do not assume that compartment exists or that a configuration override has been implemented.

Successful inference requires valid credentials, appropriate permissions, model availability, and a valid compartment.

The native CLI path does not require the separate project's custom Function or API Gateway.

Do not modify an employer's OCI configuration to run this demonstration.

## 10. Run the Tool-Calling Agent

Keep the API running in one terminal.

In another terminal, from `api/`, run:

```powershell
npm run agent
```

The recorded default scenario investigates `CUST-0002`.

The agent can request:

```text
find_customer
get_warranty
get_orders
get_tickets
```

The execution limit is six tool calls.

Running the agent or submitting a browser question can make paid model requests.

Do not assume that every run will use the same tools or produce identical wording.

## 11. Browser Demonstration

The interface provides:

- A customer-code and question form.
- The completed tool trace.
- The model's final answer.
- A masked-versus-unmasked customer comparison.

The reported implementation returns the trace and answer in the completed HTTP response. Continuous streaming has not been established.

The comparison endpoint intentionally retrieves privileged synthetic records through a Supervisor connection.

Do not expose this demonstration publicly with real data. Remove, disable, or independently authorize privileged comparison access before any such deployment.

## 12. Troubleshooting

| Symptom | Check |
|---|---|
| API cannot start | Password-file path, file access, and port 4000 |
| Database-backed route fails | MySQL listener, account password, database name, and grants |
| Unexpected unmasked result | Actual connection identity, active roles, and column policy attachment |
| Unexpected masked result | Required exemption-role membership and activation |
| Agent cannot invoke OCI | CLI availability, explicit config/profile, permissions, model, and compartment |
| Browser page is unavailable | API process and local port |
| Comparison fails while lookup works | Supervisor credential path and account access |
| Model promises a refund | Treat the response as a draft; no refund tool is implemented |

Inspect configuration and logs without printing passwords, private keys, or full credential files.

## 13. Setup Completion Checklist

- MySQL is running on the intended isolated port.
- Required masking components are installed.
- Eight support tables exist.
- Seed counts match the recorded dataset.
- Four persona accounts exist.
- Role membership and active defaults match the intended matrix.
- Eight support policies are attached.
- Password files are outside Git and access-restricted.
- Application dependencies are installed.
- Type checking passes.
- Health and customer lookup routes work.
- Restricted persona visibility is verified.
- OCI configuration is explicitly selected.
- Compartment and model access are confirmed before inference.
- Demonstration comparison access is understood and controlled.

## 14. Remaining Reproducibility Work

The reported development checks do not replace a clean-machine replay.

Outstanding work includes:

- Validating every setup step from a fresh checkout.
- Improving account-provisioning automation without committing secrets.
- Documenting portable configuration for paths and compartment selection.
- Testing alternative supported environments.
- Recording setup failures and recovery procedures.

## Summary

Start with an isolated database, provision accounts and roles, attach the policies, and verify visibility before connecting the AI model.

The application can run locally without a front-end build step, but it still requires database preparation, external password files, and valid OCI access.

A successful startup is not sufficient proof of correct access control. Verify the actual database identity, active roles, and returned values.