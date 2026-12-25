# De-AI Your AI Agent (SelfHost Ops)

Companion repository for the 4-part **SelfHost Ops** YouTube engineering series on migrating predictable, recurring AI agent crons (e.g., Hermes) into `$0`-token deterministic **n8n** workflows—using AI **once** at build time with **MCP** and strict governance rules.

- **YouTube Channel:** [@SelfHostOps](https://youtube.com/@SelfHostOps)
- **Core Philosophy:** Practical local AI & deterministic automation—real architecture, working configs, honest trade-offs, zero AI hype.

---

## Series Roadmap & Files

| Episode | Topic | Folder | Status |
| :---: | :--- | :--- | :--- |
| **Ep 1** | **The Token Audit & 3-Tier Offload Blueprint** | [`01-audit-and-blueprint/`](./01-audit-and-blueprint/) | Live |
| **Ep 2** | **The AI Build Control Plane (`n8n-mcp` + `AGENTS.md` Rules)** | `02-mcp-and-governance/` | Coming next |
| **Ep 3** | **AI Generates & Hardens the `$0` n8n Watchdog (Telegram + `ntfy`)** | `03-watchdog-workflow/` | Coming soon |
| **Ep 4** | **Testing, 72h Shadow Burn-In & Zero-Downtime Cutover** | `04-shadow-cutover/` | Coming soon |

---

## Quick Start (Episode 1: Audit Your AI Crons)

1. Open [`01-audit-and-blueprint/scoring-rubric.md`](./01-audit-and-blueprint/scoring-rubric.md) to review the 3-Axis Scoring Rubric (**Determinism**, **Token Waste**, **Failure-Domain Risk**).
2. List your scheduled AI jobs in a sanitized table (see [`example-inventory.csv`](./01-audit-and-blueprint/example-inventory.csv) — **never paste real API keys, secrets, or private hostnames**).
3. Paste [`01-audit-and-blueprint/audit-prompt.md`](./01-audit-and-blueprint/audit-prompt.md) + your sanitized table into your AI assistant to generate a Wave 1 / Wave 2 migration plan.

---

## Safety & Disclaimer

All example workflows, hostnames, agent names (`WatchBot`, `LogScout`, `CertGuard`, `MailClerk`, `OpsLead`), and configs in this repository are sanitized stand-in examples. Never commit real credentials, API tokens, or private infrastructure details to public repositories.

## License

MIT — see [`LICENSE`](./LICENSE).
