# C03 · Access control

Use the documented role × action × resource × tenant matrix. Distinguish sign-in from authorisation. Include background processing on behalf of users.

**Evidence to request**

Request the policy matrix, named policy implementations, role fixtures and authorisation test summaries.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C03.1 | Require server-side authorisation for protected actions and deny unassigned permissions. | Permission tests pair each approved action with an explicit denial case. Hiding a button supplies no server evidence. |
| C03.2 | Bind access to the correct resource owner or tenant using trusted identity context. | Two synthetic tenants have independent records. Existing tests establish isolation and preserve authorised sharing. |
| C03.3 | Apply equivalent policy to reads, updates, lists, exports and queued actions. | Coverage maps each relevant journey to a policy decision. A detail-page test alone cannot support an export claim. |
| C03.4 | Apply account suspension and role changes within the agreed period. | Revocation results include cached decisions and existing sessions. Unaffected users retain normal access. |

## Decision criteria

- **Personal and shared records.** Record ownership alone cannot explain delegated access. Match the role matrix to the documented sharing scope and expiry.
- **Tenant membership.** A successful sign-in establishes identity only. Request a result for each permitted tenant role and the corresponding isolation decision.
- **Exports and queues.** An export can outlive the original request. Record which identity the worker uses and when the policy requires a fresh permission decision.

Related categories include [C04](c04-least-privilege.md), [C05](c05-api-data-minimisation.md), [C14](c14-business-transactions.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
