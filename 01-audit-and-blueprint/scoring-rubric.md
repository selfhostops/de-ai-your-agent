# 3-Axis Candidate Scoring Rubric

Score every recurring AI agent job or scheduled LLM workflow from **1 to 5** on each axis before building anything in n8n:

| Axis | Score 1 (Low) | Score 3 (Medium) | Score 5 (High) |
| :--- | :--- | :--- | :--- |
| **1. Determinism** | Requires open-ended reasoning, judgment, or multi-step investigation | Mostly structured checks, with occasional messy text needing a short summary | Pure math, status codes, regex, dates, or JSON field thresholds |
| **2. Token Waste** | Runs weekly or on-demand with tiny context | Runs daily with moderate payload | Runs every 5–15 min, loads large context/schemas, and is "healthy" 90%+ of the time |
| **3. Failure-Domain Risk** | Independent external API or non-critical reporting | Operational telemetry; degraded visibility if n8n goes down | Monitors the n8n host itself, performs local backups, or requires local OS privileges |

## Routing Rules

- **High Determinism (4–5) + Low/Med Failure Risk (1–3)** → **`TIER_0_N8N`** (`$0` deterministic n8n workflow)
- **Medium Determinism (3) + High Token Waste (4–5) + Low/Med Failure Risk (1–3)** → **`HYBRID_GATEKEEPER`** (Tier 0 deterministic n8n filter + Tier 1 Local LLM on anomalies only)
- **Low Determinism (1–2)** → **`KEEP_AGENT_TIER_2`** (Keep in AI agent; remove blind timer, trigger on-demand with spend-loop breakers)
- **High Failure-Domain Risk (4–5)** → **`DO_NOT_MIGRATE`** (Keep lightweight local host script + separate external dead-man's switch)
