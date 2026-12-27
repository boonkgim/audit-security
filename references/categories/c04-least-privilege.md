# C04 · Least privilege

Separate the rights of people, runtime identities, scheduled jobs and deployment systems. Include provider-managed access in the responsibility matrix.

**Evidence to request**

Request role definitions, effective grant summaries, workload responsibility records and dated access reviews.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C04.1 | Map permissions to required tasks and scope data access to the relevant environment. | An approved role matrix matches effective grants. Record who approved each exception and when it expires. |
| C04.2 | Separate application database rights from migration and administrative rights. | Routine read and write workflows succeed with their intended roles. Migration capabilities are independently controlled. |
| C04.3 | Limit CI and service identities to required resources and operations. | Build and release evidence separates signing, deployment and ordinary test permissions. |
| C04.4 | Review temporary and privileged access and remove stale grants. | An access review shows how elevated access ends and how emergency actions are recorded. |

## Decision criteria

- **Runtime and migrations.** A combined deployment role says little about the live process. Compare separate effective grant summaries for schema changes and routine application work.
- **Service identities.** For a reporting job, tie each granted data scope to an approved report and identify who can authorise changes.
- **Temporary access.** A time limit in a request needs a matching removal record. Keep emergency access accountable without delaying the approved recovery procedure.

Related categories include [C03](c03-access-control.md), [C07](c07-production-configuration.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
