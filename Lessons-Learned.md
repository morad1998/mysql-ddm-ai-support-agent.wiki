# Lessons Learned

## 1. Overview

This project combined database masking, role-based access, a restricted API, model-selected tools, and a browser demonstration.

The most useful lessons came from differences between:

- Intended behavior and actual server behavior.
- Retrieved information and reported conclusions.
- A working demonstration and a deployable application.
- A successful test and the scope of the claim it supports.

This page records those lessons and their implications for future work.

## 2. Separate Access from Visibility

### Observation

The AI-agent and Tier-1 accounts could read operational support tables but could not read `internal_cost`.

Within accessible tables, masking policies returned restricted representations of selected columns.

### Lesson

Table privileges and masking address different requirements.

```text
Privilege:
May this account read the table?

Masking:
Which representation of this column should it receive?
```

Deny access when the account has no legitimate reason to read a table.

Use masking when the account needs the record but not every complete value.

Neither control establishes which customer an application caller is authorized to investigate.

## 3. Independent Exemption Roles Simplified the Design

### Observation

The tested installation rejected the original attempts to express multiple persona-specific outcomes inside one policy.

The working design introduced:

```text
r_name_visible
r_pii_exempt
```

These roles carry no table privileges. Policies check them as exemption badges.

### Lesson

Separate permissions that have different business meanings.

Tier-1 support needed full names but not complete contact, identity, or payment details. A single combined exemption role could not express that requirement without granting too much or too little visibility.

Two independent badges preserved the intended distinction.

### Boundary

The syntax restrictions were observed in the tested installation. They should not be described as universal behavior across every release without verification.

## 4. Test Uncertain Syntax Before Replacing Working Policies

### Observation

A disposable pre-check rejected the two-role `CURRENT_ROLE_IN()` expression before the existing email and mobile policies were removed.

### Lesson

Separate syntax validation from changes to working controls.

A rejected replacement expression is easier to handle before an existing policy has been detached.

### Recommended practice

For future policy changes:

- Inspect the current definition and attachment.
- Validate unfamiliar expressions in an isolated test.
- Define a recovery procedure.
- Verify the resulting attachment and persona behavior.

These are recommended change-management practices, not a claim that every failure scenario has been tested.

## 5. Component Dependencies Must Be Verified

### Observation

Installing `component_masking_functions` alone failed because the tested installation also required `component_masking`.

The working installation used the shipped installation scripts. Policy enforcement additionally required `component_object_policy` and its backing table.

### Lesson

A feature name does not describe every installation dependency.

Record the actual failure, required components, and working installation sequence.

Do not replace a specific dependency finding with a vague statement that installation was difficult or that documentation was incomplete.

## 6. Verify Identity Separately from Returned Values

### Observation

The API returned restricted customer values.

A root session without an exemption role also received masked values in the reported experiments.

### Lesson

Masked output alone does not prove which database account executed a query.

Verify both:

```sql
SELECT CURRENT_USER(), CURRENT_ROLE();
```

Then verify the returned column representations.

Connection configuration, active roles, and output behavior are related checks, not interchangeable evidence.

## 7. Keep Experimental Conclusions Narrow

### Observation

A root-owned view applied `SHA2()` to a protected email.

When root queried the view without an exemption role, the result matched the hash of the masked placeholder.

The other tested personas lacked SELECT access to the view.

### Lesson

The result supports the tested root-owned view and root-querying context.

It does not establish caller-versus-definer behavior across different identities or every view configuration.

Earlier documentation overstated that conclusion and was corrected.

### Practical implication

State:

```text
The hash matched the masked representation in the tested context.
```

Do not state:

```text
Every view and expression is proven unable to expose protected values.
```

## 8. Useful Investigation Did Not Require Complete Payment Identifiers

### Observation

The restricted API returned order identifiers, amounts, payment identifiers, timestamps, and masked payment details.

The model identified the two equal payments against one order in all three recorded customer-reply runs.

### Lesson

For this scenario, the operational relationships and transaction fields were sufficient to identify a payment anomaly.

The complete card number and IBAN were not required for that investigation.

### Boundary

This is a result for one seeded scenario. It does not establish that every support workflow can operate with the same masking rules.

## 9. A Tool Call Does Not Prove Complete Use of Its Result

### Observation

Two customer-reply runs retrieved warranty data but did not explicitly report the active coverage status.

Another run did not retrieve the warranty at all.

### Lesson

Retrieval coverage and answer completeness must be evaluated separately.

A trace showing `get_warranty` establishes that the operation was requested and executed. It does not establish that the final answer used every relevant field correctly.

### Recommended evaluation

Check:

- Which tools were requested.
- What each tool returned.
- Which conclusions appeared in the final answer.
- Which relevant facts were omitted.

## 10. Repeated Runs Reveal Variation, Not Universal Reliability

### Observation

The same customer-reply task was run three times.

| Observation | Recorded frequency |
|---|---|
| Duplicate-payment issue identified | 3 of 3 |
| Warranty active status explicitly stated | 0 of 3 |
| Unsupported dollar symbol | 2 of 3 |
| Unsupported seven-working-day refund timeline | 2 of 3 |

### Lesson

Repeated runs exposed differences that a single successful answer would have hidden.

However, three runs of one scenario are not a statistical reliability estimate.

The appropriate conclusion is that these behaviors occurred in the recorded sample.

## 11. Task Framing May Affect Completeness

### Observation

A later summary-oriented request explicitly reported the active warranty and its end date.

The three earlier customer-facing replies did not.

### Lesson

The requested output format may influence which facts the model includes.

An internal investigation summary and a customer reply serve different purposes and should not automatically share the same evaluation criteria.

### Boundary

The prompt changed and only one later summary test was reported.

That suggests a direction for further testing. It does not prove that output framing caused the difference.

## 12. Structured Evidence and Customer Claims Must Remain Distinct

### Observation

The ticket stated that the customer had been charged twice for an extended warranty.

The structured records showed two equal payments against one order, but the order response did not independently identify the purchased item.

The model sometimes presented the ticket's purchase description as verified fact.

### Lesson

Preserve the source of a statement.

Distinguish:

```text
The payment records show two equal payments against one order.
```

from:

```text
The customer reports that the payments concern an extended warranty.
```

This distinction improves factual precision without requiring additional sensitive information.

## 13. Masking Does Not Prevent Unsupported Business Promises

### Observation

Generated replies promised refunds and technician visits.

Some introduced a seven-working-day refund timeline that was absent from the supplied records.

The tools could not execute those actions.

### Lesson

Data visibility and business authority are separate controls.

A model can respect the tested sensitive-value boundary while still making an unsupported commitment.

### Recommended response

Require review of customer-facing drafts for:

- Unsupported actions.
- Invented timelines.
- Missing approval.
- Unsupported currency.
- Conclusions stronger than the evidence.

A completed approval workflow has not been implemented in the reported application.

## 14. Partial Names Are Not Stable Identifiers

### Observation

All five seeded surnames began with the same initial.

The name policy therefore returned a final initial of `A.` for every seeded customer.

### Lesson

Do not use masked names as record identifiers.

Use stable fields such as:

```text
customer_id
customer_code
```

The first names happened to differ in the seed data. That does not make the masked-name format a uniqueness guarantee.

## 15. Preserve Date Representations Deliberately

### Observation

The implementation added `dateStrings: true` to avoid converting database date values through JavaScript Date objects and shifting their displayed calendar date.

### Lesson

Date-only values and timestamps require explicit representation decisions.

Preserving a date string avoids the reported calendar-date conversion issue. It does not establish timezone semantics for every timestamp.

The payment examples contain no timezone offset. Clients should not assume UTC without supporting configuration.

## 16. A Demonstration Endpoint Can Cross the Main Security Boundary

### Observation

The side-by-side comparison deliberately queries through both AI-agent and Supervisor connections.

It returns original synthetic customer values alongside restricted ones.

### Lesson

A useful demonstration capability can introduce a separate privileged exposure path.

Keeping the endpoint outside the model's tool list does not, by itself, secure its HTTP access.

Before real-data use, remove, disable, or independently authorize it.

A source comment is not an access control.

## 17. Visual Inspection and End-to-End Browser Testing Are Different

### Observation

The page was inspected in a browser.

The paid investigation was tested through the HTTP endpoint rather than submitted again through the browser.

### Lesson

The evidence establishes endpoint behavior and visual layout separately.

It does not establish a complete automated browser interaction test.

Likewise, returning a completed tool trace is not the same as streaming tool events while they execute.

Describe the implemented behavior precisely.

## 18. Identical Input Does Not Guarantee Identical Model Output

### Observation

The initial diagnosis payload was re-fetched and reported to match the earlier payload before the evidence file was written.

### Lesson

That comparison supports consistency of the reconstructed input.

It does not prove that another model invocation will reproduce the same answer.

For model evidence, retain the distinction between:

- Reconstructable input.
- Captured output.
- Repeatable execution.
- Deterministic output.

## 19. Secret Scans Need Scope and Review

### Observation

Publication checks used credential patterns and, in selected later checks, comparisons against actual password values.

Some password-assignment matches were references to variables rather than embedded credentials.

### Lesson

Review matches rather than blindly suppressing them.

Also record what was scanned:

- Staged changes.
- Current files.
- Selected commits.
- Full history.
- Captured logs or responses.

A zero-hit result applies to that scope and those checks. It does not prove the absence of every possible secret.

## 20. Documentation Requires Its Own Verification

### Observation

The learner guide was converted from Word to Markdown and checked for matching word sequence.

A later review still found factual overclaims and stale roadmap content.

### Lesson

A lossless conversion preserves wording, including inaccuracies.

Documentation quality requires two different checks:

1. Conversion fidelity.
2. Technical accuracy and current status.

The corrected guide narrowed the view claim, clarified the component dependency, qualified an unverified release explanation, and updated completed work.

## 21. Version Labels and Commit Counts Are Not Evidence by Themselves

### Observation

Earlier summaries contained inconsistent policy and commit counts.

The final policy inventory established eight support policies, plus one separate experimental policy.

The history cleanup preserved nine existing commits before later documentation commits were added.

### Lesson

Derive counts from explicit inventories or repository output rather than repeating earlier prose.

After a history rewrite, old commit identifiers must not be presented as current references.

File-tree equality can establish that a message-only rewrite preserved content. It does not establish that every external reference or cached display has updated.

## 22. Dependency Independence Has Limits

### Observation

The agent uses the native OCI CLI rather than the separate project's unfinished custom Function and API Gateway.

It still depends on personal OCI credentials, model access, and a configured compartment name.

### Lesson

Removing one infrastructure dependency does not make the application configuration-independent.

Document the remaining assumptions explicitly, especially paths, identities, compartment selection, and model availability.

## 23. Feature Completion Is Not Deployment Readiness

### Observation

The database, API, tool-calling agent, and browser demonstration were implemented.

Broader authorization, red-team, audit, portability, and performance work remained outstanding.

### Lesson

Track these milestones separately:

```text
Feature implemented
Feature tested in the development environment
Feature reproduced in a clean environment
Security boundaries validated
Deployment accepted
```

Completing the first two does not establish the remaining milestones.

## 24. Recommended Next Improvements

The following are proposed priorities, not completed work:

1. Remove or independently protect privileged comparison access.
2. Enforce caller identity and customer-level authorization.
3. Validate tool names, arguments, and customer scope.
4. Review sensitive content in free-text and unprotected fields.
5. Run prompt-injection and broader adversarial tests.
6. Test execution limits, timeouts, cancellation, and failures.
7. Expand role and view-security experiments.
8. Resolve the Auditor visibility design.
9. Replay setup in a clean environment.
10. Add automated regression and browser tests.
11. Measure latency, concurrency, and model usage.
12. Keep documentation aligned with verified behavior.

## 25. Supporting Records

```text
docs/decisions/d1-findings.md

docs/evidence/d2-verification-matrix.md
docs/evidence/d3-first-ai-diagnosis.md
docs/evidence/d3-tool-calling-trace.md

docs/learning/concept-guide.md
```

Use the recorded evidence to understand the tested conditions and limitations. Do not treat a summary page as a substitute for the underlying artifacts.

## Conclusion

The project demonstrated useful AI-assisted investigation through a restricted database account.

Its broader lesson is that data access, value visibility, retrieval choices, factual interpretation, and business authority require separate controls and separate evidence.

The most credible technical result is not the strongest-sounding claim. It is the conclusion that remains accurate when the test conditions and limitations are stated alongside it.