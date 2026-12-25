# Episode 1: The Token Audit & 3-Tier Offload Blueprint

Everything featured in Episode 1 of **De-AI Your AI Agent** on [SelfHost Ops](https://youtube.com/@SelfHostOps).

## Included Files
- [`scoring-rubric.md`](./scoring-rubric.md) — The 3-Axis Candidate Scoring Rubric (**Determinism**, **Token Waste**, **Failure-Domain Risk**) and routing rules.
- [`audit-prompt.md`](./audit-prompt.md) — Copy-paste AI Offload Audit Prompt to triage your scheduled agent jobs into 4 buckets.
- [`example-inventory.csv`](./example-inventory.csv) — Fictional stand-in cron inventory (*Self-Hosted API & Server Health Watchdog*) used across the series.
- [`example-triage-output.md`](./example-triage-output.md) — Reference output showing Wave 1/2 n8n offloads, hybrid gatekeeper, Tier 2 retention, and failure-domain exclusions.

## The 3-Tier Deterministic Offload Model
1. **Tier 0 — Deterministic n8n (`$0` tokens):** Polling, parsing, threshold checks, dedup, cooldowns, quiet hours, Telegram & self-hosted `ntfy` alerts. Stops 95% of healthy runs at zero token cost.
2. **Tier 1 — Local LLM (`$0` cloud cost):** Optional plain-English summary or daily digest *only* on confirmed anomalies after Tier 0 strips the noise.
3. **Tier 2 — Reasoning AI Agent (e.g., Hermes):** On-demand investigation and human-in-the-loop judgment only—protected by max-turn and 24h backoff circuit breakers.
4. **Protected Local Host Scripts (DO NOT migrate to n8n):** Watchdogs and local backups that share a failure domain with the n8n host.
