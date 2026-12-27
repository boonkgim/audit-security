# C10 · Detection and privacy

Assess event creation, collection, alert delivery and operator response separately. A recorded event alone cannot prove anyone received an alert.

**Evidence to request**

Request the event catalogue, redaction policy, alert recipients and sanitised evidence from an approved exercise. Exclude raw logs.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C10.1 | Record security-relevant events with time, action, outcome and a safe correlation reference. | A synthetic event summary covers account changes, privilege changes and sensitive exports where applicable. |
| C10.2 | Exclude credentials, raw session identifiers and unnecessary personal data from telemetry. | Redaction tests cover application logs, tracing, analytics and exception reporting, including error paths. |
| C10.3 | Route actionable alerts to an accountable recipient within the agreed response window. | Dated delivery and acknowledgement evidence links a representative event to the correct environment and recipient role. |
| C10.4 | Protect telemetry access and integrity. Define retention and collector outage handling. | Policy records cover authorised readers, expiration and notification if collection stops. |

## Decision criteria

- **Event creation.** A test that records a bulk export supports instrumentation only. Keep collection, delivery and acknowledgement separate.
- **Privacy.** A redacted application event may be copied to traces or analytics. Request synthetic output summaries for each destination.
- **Responsiveness.** Compare event, delivery and acknowledgement times against the agreed window. If the exercise covers staging only, request production evidence separately.

Related categories include [C15](c15-failure-handling.md), [C16](c16-recovery-and-retention.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
