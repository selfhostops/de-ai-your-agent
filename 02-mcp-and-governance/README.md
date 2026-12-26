# Episode 2: The AI Build Control Plane (`n8n-mcp` + `AGENTS.md` Governance Rules)

Everything featured in Episode 2 of **De-AI Your AI Agent** on [SelfHost Ops](https://youtube.com/@SelfHostOps).

> **Core Principle:** Keep AI strictly in the **Build Control Plane** (drafting, validating, and reviewing workflows over `n8n-mcp`) so your **Runtime Execution Plane** runs 24/7 as `$0`-token deterministic n8n workflows with zero LLM dependency on healthy checks.

---

## Included Files

- [`AGENTS.md`](./AGENTS.md) — Drop-in repository governance contract enforcing the **5 Non-Negotiable n8n Safety Rules** before any AI coding agent touches your n8n instance.
- [`mcp-config-example.json`](./mcp-config-example.json) — Sanitized `n8n-mcp` client configuration using strict environment-variable injection (`${N8N_API_URL}`, `${N8N_API_KEY}`)—never hardcoded tokens.
- [`ops-config-schema.json`](./ops-config-schema.json) — Portable schema and fictional stand-in seed rows (`WatchBot`, `CertGuard`, `MailClerk`, `LogScout`) for `ops_config` and `ops_incidents` Data Tables (`shadowMode`, cooldowns, quiet hours, dedup watermarks).
- [`blind-review-prompt.md`](./blind-review-prompt.md) — Copy-paste adversarial audit prompt for running a **fresh, unprimed AI session** against exported workflow JSON before shadow deployment.
- [`pre-deploy-checklist.md`](./pre-deploy-checklist.md) — Human-in-the-loop sign-off checklist covering secret redaction, timeout/retry hygiene, shadow burn-in verification, and 1:1 cutover rules.

---

## Quick Start (5-Step Safe Build Loop)

1. **Copy [`AGENTS.md`](./AGENTS.md)** to the root of your private automation repository and customize the credential ID mapping table (keep real tokens out of Git!).
2. **Wire up `n8n-mcp`** on your development workstation using environment variables (see [`mcp-config-example.json`](./mcp-config-example.json)) pointed at a scoped API key.
3. **Create your `ops_config` and `ops_incidents` tables** (see [`ops-config-schema.json`](./ops-config-schema.json)) with `shadowMode: true` for every new workflow.
4. **Draft via AI + `n8n-mcp`**, then export the raw workflow JSON and run [`blind-review-prompt.md`](./blind-review-prompt.md) in a **completely fresh AI context** (or different model) to catch edge cases the builder missed.
5. **Complete [`pre-deploy-checklist.md`](./pre-deploy-checklist.md)** before activating in shadow mode—and keep `shadowMode: true` for 48–72 hours of parallel burn-in before cutting over.
