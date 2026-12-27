# C16 · Recovery and retention

Identify systems of record, data copies and provider responsibilities. Distinguish backup completion from successful restoration.

**Evidence to request**

Request retention schedules, recovery objectives, backup access policy, dated restoration summaries and incident exercise records.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C16.1 | Protect backup confidentiality, restrict deletion and separate operational responsibilities. | Effective policy and dated records cover backup readers, writers, retention and authorised recovery personnel. |
| C16.2 | Demonstrate restoration within agreed recovery time and data loss limits. | A dated exercise compares measured recovery duration and restored data age with both objectives and verifies application usability. |
| C16.3 | Apply retention and deletion policy to active data, exports, replicas and restored copies. | Lifecycle records show how deletions survive restoration while respecting documented holds. |
| C16.4 | Document who coordinates incidents, who approves communications and how to escalate. | A dated exercise shows who assessed impact, made escalation decisions and followed up on outstanding actions. |

## Decision criteria

- **Recovery time.** Compare measured service restoration time with the target. A successful backup job is insufficient evidence of a usable restore.
- **Data loss.** Compare the last recovered business record with the exercise cut-off and agreed recovery point objective. Assess this separately from elapsed restore time.
- **Retention.** Document how a restore reapplies deletions and legal holds. Record who reviews each exception and when.

Related categories include [C09](c09-data-protection.md), [C10](c10-detection-and-privacy.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/User_Privacy_Protection_Cheat_Sheet.html)
