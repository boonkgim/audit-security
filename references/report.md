# Security review and implementation plan

Use the five numbered headings below in order. Address the reader directly. Include a responsible person or team only when the evidence names one and the handoff matters. A solo developer should be able to use the plan without assigning roles.

## 1. Executive summary

Lead with the most important supported conclusion, its customer impact and the next action. State the project, revision, date, environments, scope and exclusions. Summarise completed and outstanding work. Avoid overall safety scores and certification claims.

## 2. Security findings

For each confirmed gap, give the check ID, what is wrong, why it matters and the evidence. Link to the corrective task in section 3 and its acceptance test in section 4. Separate missing evidence from confirmed gaps.

Include a compact evidence table. Use separate rows when environments or journeys differ. Group checks only if the evidence, scope and conclusion match.

| Check and scope | Requirement | Status | Evidence and limits | Evidence still needed |
| --- | --- | --- | --- | --- |

- **Supported** means the evidence directly establishes the claim within the stated scope.
- **Partial** means evidence covers only some of the requirement.
- **Unverified** means evidence is absent, stale or contradictory. Specify exactly what would resolve this.
- **Confirmed gap** requires direct evidence of a mismatch with an agreed requirement. State the mismatch and its impact.
- **Not applicable** needs a scope reason. Missing files alone cannot justify this status.

## 3. Prioritised implementation plan

Explain what comes first and why. Give each task a stable ID, priority, related checks, prerequisites, relevant paths when known, ordered steps, expected outcome and rollback where relevant. Preserve existing behaviour. Identify any dependency on a decision in section 5.

List evidence requests separately. Specify what would resolve each uncertainty before recommending a change. Do not invent people, paths, commands or results.

## 4. Verification and regression tests

For each change, reference the task ID. Specify the environment, test conditions, expected result and evidence required to close the task. Include a regression check for existing behaviour. Distinguish proposed tests from recorded results. State what still needs production confirmation.

## 5. Decisions requiring your approval

For each material choice, identify the blocked task, options, recommendation and trade-offs for users, permissions, cost or availability. Ask the user to decide before implementation. If there are no such choices, say so. Approval to review does not authorise changes.

---

### Reconcile the review

- Report mode, assigned categories, completed categories, failed or skipped work and exclusions. Count each ID once even across environments. Reconcile four distinct check IDs per completed category. A full review has 64 checks across 16 categories. A missing reviewer output is incomplete work. A reviewed check without evidence is unverified.
- Record the requirement source, journey and environment alongside each check ID. Distinguish design, implementation, dated test results and deployment. Cite the most specific safe reference available. If two sources conflict, separate different scopes first. For the same scope, record both and request the evidence that would resolve the conflict.
- Treat the category guide as a recommended baseline. Identify local policy or an accepted baseline before calling a confirmed gap. Document equivalent controls and their limits. Never infer production coverage from a template, a test name or a provider brand.
- Join C02, C06 and C09 on credential purpose. Join C03 and C05 on caller and data. Join C10 and C15 on safe diagnostics. Join C12 and C14 on the final business effect. Where reviewers disagree, cite the evidence and record one decision or one unresolved question.
- Put the most important action first. Use **Immediate** for confirmed ongoing customer harm or an urgent protection failure, **Next release** for material gaps with a defined fix, and **Planned** for lower-impact improvements. Track evidence requests separately with their own urgency. Explain priority using affected users, data sensitivity, scope, existing protections and reversibility.

### Example using fictional evidence

1. **Executive summary.** A staging test confirms export logging. Production alert delivery is unverified. Check delivery before changing the application.
2. **Security findings.** C10.1 is supported for the staging export event by the recorded test. C10.3 remains unverified in production because the evidence ends at event creation.
3. **Prioritised implementation plan.** C10-1 requests a dated, sanitised delivery record. Only if a routing gap is confirmed, plan C10-2 to update the approved destination and retain the prior configuration for rollback.
4. **Verification and regression tests.** For C10-2, require a dated delivery acknowledgement within the agreed window, no personal fields in the alert and unchanged export results.
5. **Decisions requiring your approval.** If the destination must change, confirm who should receive export alerts before applying C10-2.

### Example of mixed evidence

A provider attestation covers password hashing for hosted sign-in. A client integration needs a retrievable refresh token. A design note says that token is encrypted, but no production attestation is available. Record provider coverage only for the stated sign-in scope. Record token storage design separately from unverified deployment. Request a redacted deployment attestation. Replacing the refresh token with a digest would break renewal.
