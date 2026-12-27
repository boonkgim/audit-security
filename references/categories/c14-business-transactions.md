# C14 · Business transactions

Use business invariants from approved workflows. Include high-impact changes such as refunds, changes of payee, permission grants and bulk exports.

**Evidence to request**

Request workflow diagrams, approval limits, separation-of-duties policy and existing transaction test summaries.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C14.1 | Enforce permitted transitions and business limits on the server. | State tests show each approved transition and that rejected operations leave balances and status unchanged. |
| C14.2 | Bind approval to the precise transaction details and required approver role. | Approval records cover amount, recipient and scope. A material change requires renewed approval where policy requires it. |
| C14.3 | Make retries and concurrent processing consistent with business invariants. | Existing retry and concurrency test results show one intended effect and an accurate final balance. |
| C14.4 | Reconcile partial outcomes with external providers. | A documented reconciliation case records responsibility, final state and customer notification without duplicate fulfilment. |

## Decision criteria

- **Approvals.** Match approval to the precise amount, payee and currency. Confirm which changes require a fresh decision under the transaction policy.
- **Retries.** Compare order history with the final ledger or provider outcome. Count completed effects separately from attempts.
- **Partial completion.** For a payment accepted before fulfilment fails, identify who reconciles the payment and request a completed recovery example.

Related categories include [C03](c03-access-control.md), [C12](c12-services-and-webhooks.md), [C15](c15-failure-handling.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Transaction_Authorization_Cheat_Sheet.html)
