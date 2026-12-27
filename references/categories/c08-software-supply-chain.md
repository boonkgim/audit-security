# C08 · Software supply chain

Cover runtime libraries, build dependencies, base images and release artefacts. Work from existing inventories and advisory decisions. Do not initiate scans.

**Evidence to request**

Request versioned inventories, lockfiles, build records, approved advisory summaries and patch ownership.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C08.1 | Record exact deployed components including transitive dependencies and image identities. | An inventory is tied to a release identifier. A manifest range alone does not establish the deployed version. |
| C08.2 | Control dependency sources and review changes to build inputs. | Release evidence shows origin, update approval and reproducible resolution of the reviewed inputs. |
| C08.3 | Assign remediation dates and owners to applicable advisory records. | An existing ticket links the affected release to a tested update or an approved, expiring exception. |
| C08.4 | Verify release provenance and preserve rollback capability. | The release record ties the deployed artefact to reviewed source and successful tests. Rollback targets an approved version. |

## Decision criteria

- **Release identity.** A lockfile describes resolved inputs. Require an artefact or inventory record tied to the release before describing the deployed version.
- **Advisory decisions.** Separate a recorded advisory from an owner-confirmed applicable issue. Capture the decision, affected release, owner and review date.
- **Patch completion.** A merged update proves source progress. Look for passing compatibility results and release evidence before closing the deployment task.

Related categories include [C04](c04-least-privilege.md), [C07](c07-production-configuration.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
