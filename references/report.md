# Security review and implementation plan

## 1. Owner summary

Lead with the most important supported conclusion, its customer impact and the next action. State the project, revision, date, environments, scope and exclusions. Summarise coverage by control ID. No overall safety score or certification.

## 2. Evidence

Use one row per control and scope. Reference the specific source behind each conclusion.

| ID and journey | Expected control | Status | Evidence and limits | Next evidence or owner |
| --- | --- | --- | --- | --- |

- **Supported** means the evidence directly establishes the claim within the stated scope.
- **Partial** means evidence covers only some of the requirement.
- **Unverified** means evidence is absent, stale or contradictory. Specify exactly what would resolve this.
- **Confirmed gap** requires direct evidence of a mismatch with an agreed requirement. State the mismatch and its impact.
- **Not applicable** needs a scope reason. Missing files alone cannot justify this status.

Count distinct IDs once. If an ID has mixed statuses, summarise it as mixed and show the separate rows. For a full review reconcile the total to 16.

## 3. Ordered work

Separate evidence requests from implementation. Order work by impact, scope, urgency and dependencies. Explain why the first task comes first. Evidence gathering can be urgent even when the control is unverified.

For each task include a stable ID, linked controls, owner role, prerequisite, relevant project path if known, steps, expected result, regression checks and rollback where relevant. Flag decisions that affect customer experience, permissions, cost or availability. Mark tasks blocked until the decision or evidence arrives. Do not invent paths, commands or results.

## Example using fictional evidence

C10, bulk exports. A passing staging test records a completed export without personal fields. Production alert delivery remains unverified. No conclusion about production delivery follows from that test.

- C10-1. Operations should provide a dated, sanitised delivery record for the production alert and confirm the on-call owner. This comes first because it may resolve the question without a code change.
- C10-2. Only if the owner confirms a routing gap, propose the approved notification route. Acceptance requires delivery to the intended recipient without sensitive payloads. Confirm ordinary exports remain unchanged and document how to restore the previous route. Wait for approval.

## Reconcile the review

- Report mode, assigned categories, completed categories, failed or skipped work and exclusions. Reconcile four distinct check IDs per completed category. A full review has 64 checks across 16 categories. A missing reviewer output is incomplete work. A reviewed check without evidence is unverified.
- Record the requirement source, journey and environment alongside each check ID. Distinguish design, implementation, dated test results and deployment. Cite the most specific safe reference available. If two sources conflict, separate different scopes first. For the same scope, record both and request the evidence that would resolve the conflict.
- Treat the category guide as a recommended baseline. Identify local policy or an accepted baseline before calling a confirmed gap. Document equivalent controls and their limits. Never infer production coverage from a template, a test name or a provider brand.
- Join C02, C06 and C09 on credential purpose. Join C03 and C05 on caller and data. Join C10 and C15 on safe diagnostics. Join C12 and C14 on the final business effect. Where reviewers disagree, cite the evidence and record one decision or one unresolved question.
- Put the most important action first. Use **Immediate** for confirmed ongoing customer harm or an urgent protection failure, **Next release** for material gaps with a defined fix, and **Planned** for lower-impact improvements. Track evidence requests separately with their own urgency. Explain priority using affected users, data sensitivity, scope, existing protections and reversibility.
- Preserve a compact owner summary even for a large review. Put the full check register after the plan. Group identical decisions only when the evidence, status and scope apply to every listed ID.

### Example of mixed evidence

A provider attestation covers password hashing for hosted sign-in. A client integration needs a retrievable refresh token. A design note says that token is encrypted, but no production attestation is available. Record provider coverage only for the stated sign-in scope. Record token storage design separately from unverified deployment. Request a redacted deployment attestation. Replacing the refresh token with a digest would break renewal.
