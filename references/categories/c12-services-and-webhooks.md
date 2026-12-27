# C12 · Services and webhooks

Map each integration to a sender, recipient, message type and business effect. Keep transport identity and message authenticity distinct.

**Evidence to request**

Request integration contracts, provider verification requirements, event schemas and existing retry results.

| Check | Required outcome | Acceptance evidence |
| --- | --- | --- |
| C12.1 | Authenticate service identities and authorise operations for the intended recipient. | Declared identity scope matches the service contract and approved operations. |
| C12.2 | Verify webhook authenticity using the provider’s supported method before accepting effects. | Provider SDK configuration and fixture results demonstrate verification occurs before a business state change. |
| C12.3 | Validate event type, schema, freshness and relationship to the intended order or account. | Existing fixtures distinguish accepted events from stale or unrelated events without exposing real transaction data. |
| C12.4 | Handle duplicate deliveries and failed acknowledgements safely. | Repeated delivery records show one durable business effect and consistent retry behaviour. |

## Decision criteria

- **Sender identity.** A secure transport channel alone cannot confirm a business message’s source. Request the provider-specific verification contract and its test result.
- **Freshness.** Distinguish provider retry windows from the event’s allowed age. Preserve legitimate delayed deliveries under the agreed policy.
- **Duplicate processing.** A successful acknowledgement does not prove a single business effect. Link retry evidence to the reconciled transaction record.

Related categories include [C02](c02-secrets-and-tokens.md), [C14](c14-business-transactions.md).

[OWASP guidance](https://cheatsheetseries.owasp.org/cheatsheets/Web_Service_Security_Cheat_Sheet.html)
