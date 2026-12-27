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

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Software_Supply_Chain_Security_Cheat_Sheet.html)
