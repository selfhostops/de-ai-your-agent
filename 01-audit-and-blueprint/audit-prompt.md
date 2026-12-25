# Copy-Paste AI Offload Audit Prompt

> **Privacy Reminder:** Never paste real API keys, tokens, passwords, private hostnames, or internal IPs into external AI chat windows. Sanitize your job table first.

```markdown
You are a Senior Automation & Systems Reliability Engineer. I want to eliminate recurring LLM token burn by migrating predictable scheduled AI agent jobs into deterministic n8n workflows, while keeping genuine reasoning tasks in my AI agent and keeping failure-domain scripts local.

Analyze the sanitized job inventory below and classify every job into exactly ONE of four buckets:
1. TIER_0_N8N — 100% deterministic n8n workflow ($0 LLM tokens).
2. HYBRID_GATEKEEPER — Deterministic n8n filter/dedup up front (drops 90%+ of healthy runs), calling a local/cheap LLM ONLY on confirmed anomalies or a single daily digest.
3. KEEP_AGENT_TIER_2 — True open-ended reasoning; keep in the AI agent, but switch from a blind timer to on-demand escalation with a spend-loop breaker.
4. DO_NOT_MIGRATE — Shared failure domain with the n8n host or requires local OS privileges; keep as a lightweight local script.

For every job, output:
- Determinism Score (1–5)
- Token Waste Score (1–5)
- Failure-Domain Risk (1–5)
- Assigned Bucket
- Proposed n8n Trigger & Gatekeeper Condition (if moving to Tier 0 or Hybrid)
- Alerting Target Recommendation (Telegram / self-hosted ntfy / Digest only)
- Biggest Risk or Edge Case to Guard Against (e.g., alert storms, quiet hours, missing watermarks, duplicate side effects)

End with a prioritized Wave 1 / Wave 2 migration order (highest token savings + lowest risk first).

Here is my sanitized job inventory:
[PASTE YOUR SANITIZED TABLE OR CSV HERE]
```
