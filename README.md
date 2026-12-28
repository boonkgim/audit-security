# audit-security

An MIT-licensed agent skill for reviewing websites, web apps and APIs. Turn security controls, implementation evidence and test results into an ordered plan for your developer or AI agent.

A passing test shows your app logs a customer data export. Does the right person receive the alert in production? The report separates those two claims.

## Install

Ask your agent to install the skill from [boonkgim/audit-security](https://github.com/boonkgim/audit-security). Review the files before enabling it. Alternatively, clone into the skills folder your agent reads.

**Codex**

```sh
git clone https://github.com/boonkgim/audit-security.git "${CODEX_HOME:-$HOME/.codex}/skills/audit-security"
```

**Claude Code**

```sh
git clone https://github.com/boonkgim/audit-security.git "$HOME/.claude/skills/audit-security"
```

Start a new session in the project. The skill has no runtime dependencies or executable scripts. You can also load [SKILL.md](SKILL.md) directly with its references.

## Run

> Use audit-security to review this web app. Include an executive summary, security findings, a prioritised implementation plan, verification and regression tests, and decisions requiring my approval. Preserve existing behaviour and wait for approval.

For a focused review, try this prompt.

> Use audit-security to review how we protect credentials such as passwords, access tokens, refresh tokens and API keys. Distinguish credentials we only verify from those we must retrieve. Tell me what is confirmed in code, what tests demonstrate and what we still need from our providers.

A full review assigns one read-only subagent to each of 16 categories when your agent supports and permits delegation. Reviewers work in batches when slots are limited. Without delegation, the same checks run sequentially. The lead reviewer reconciles conflicting evidence and combines duplicate tasks.

For a narrower review, name a journey or control. To check progress, include an earlier report and request a comparison.

## What you get

- 64 checks in [16 control areas](references/controls.md) covering application logic, access, data protection, infrastructure, monitoring and recovery.
- One reference per category, with scope, evidence requests, decision criteria and acceptance examples.
- A [report with an example](references/report.md) separating confirmed gaps from missing evidence.
- Prioritised tasks with prerequisites, acceptance criteria, regression checks and decisions requiring your approval.

## Scope and privacy

Use an authorised project and an agent approved for your code. Check the host agent’s permissions and data handling. The skill instructs it to work read-only. It cannot enforce a sandbox. Keep credentials and personal data out of the context.

This control review does not perform penetration testing, scan live services, certify compliance or guarantee a secure deployment.

[MIT licence](LICENSE)
