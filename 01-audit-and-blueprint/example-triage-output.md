# Example Triage Output (Fictional Stand-In Reference Key)

Running [`audit-prompt.md`](./audit-prompt.md) against [`example-inventory.csv`](./example-inventory.csv) produces this 4-bucket migration plan:

| Job | Determinism | Token Waste | Failure Risk | Bucket | Migration Action |
| :--- | :---: | :---: | :---: | :--- | :--- |
| `WatchBot` | 5 | 5 | 2 | **`TIER_0_N8N`** | **Wave 1:** Schedule (15m) → HTTP Request → JS Code parser → IF Gatekeeper → Cooldown check → Telegram / `ntfy`. Eliminates 96 LLM wakeups/day. |
| `MailClerk` | 4 | 5 | 2 | **`TIER_0_N8N`** | **Wave 1:** Schedule (15m) → JMAP/IMAP poll + watermark cursor → IF unread matches filter → Alert / escalate. Eliminates 96 LLM wakeups/day. |
| `CertGuard` | 5 | 2 | 1 | **`TIER_0_N8N`** | **Wave 1:** Daily schedule → TLS expiry math (`daysRemaining < 14`) → Silent when green, alert only on warning threshold. |
| `LogScout` | 3 | 4 | 2 | **`HYBRID_GATEKEEPER`** | **Wave 2:** Daily schedule → Server-side aggregation + deterministic ignore-list table → If 0 unknown spikes, stop at `$0`; else pass compact snippet (wrapped in `<untrusted_data>`) to local LLM for 3-bullet summary. |
| `OpsLead` | 1 | 3 | 2 | **`KEEP_AGENT_TIER_2`** | **Refactor:** Remove hourly blind cron. Keep in Hermes strictly for on-demand escalation with 24h steady-open backoff & max-turn circuit breaker. |
| `host-watchdog.sh` | 5 | 1 | 5 | **`DO_NOT_MIGRATE`** | **Protect:** Keep lightweight local script on host; monitor n8n itself via an independent external dead-man's switch. |
| `backup-verify.sh` | 5 | 1 | 5 | **`DO_NOT_MIGRATE`** | **Protect:** Keep local/independent so n8n downtime cannot blind backup integrity checks. |
