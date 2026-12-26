# AGENTS.md — n8n Deterministic Offload Governance Contract

> Copy this file to the root of your private n8n automation repository. Every AI coding agent session working with `n8n-mcp` MUST read and obey these rules before creating, modifying, or exporting any workflow.

---

## 1. Architecture Boundary (Build Plane vs. Runtime Plane)

- **Build Control Plane (Dev Workstation Only):** AI coding agents + `n8n-mcp` are used strictly to query live node schemas, draft/update inactive or shadow workflows, validate JSON structure, and run static audits.
- **Runtime Execution Plane (24/7 n8n Production):** Routine polling, parsing, filtering, cooldown checks, and alert routing MUST execute deterministically at `$0` LLM tokens (**Tier 0**).
- Never embed an LLM call inside a high-frequency polling loop when plain JavaScript (`Code` node) or an `IF` gatekeeper can drop 90%+ of healthy ticks first.
- Never migrate host-level watchdogs or local backup scripts that share a failure domain with the n8n host itself.

---

## 2. The 5 Non-Negotiable Governance Rules

### Rule 1: Shadow Mode by Default (`shadowMode = true`)
- Every new or migrated workflow MUST read its runtime controls from a central `ops_config` Data Table (keyed by `workflowKey`) before sending any external notification or triggering a downstream action.
- Default `shadowMode` to `true` on every new workflow.
- While `shadowMode === true`, the workflow MUST execute its full fetch → parse → evaluate → dedup pipeline and write a `"SHADOW_WOULD_ALERT"` record to `ops_incidents`, while **suppressing** live Telegram, `ntfy`, email, or Tier 2 AI agent calls.

### Rule 2: Zero Hardcoded Secrets (Credentials by ID Only)
- **FORBIDDEN:** Hardcoding API keys, bearer tokens, Telegram bot tokens, `ntfy` auth headers, passwords, cookie values, or private internal URLs/IPs in node parameters, HTTP headers, or JS `Code` nodes.
- **REQUIRED:** Reference pre-existing n8n Credential IDs (`credentials: { ... }`) or non-secret configuration lookups (`ops_config`) only.
- Before exporting or committing any workflow JSON to Git, verify zero secret patterns appear in the file.

### Rule 3: No Blind `retryOnFail` on Side-Effect Calls
- **Read-Only / Idempotent Nodes (e.g., `WatchBot` HTTP GET health checks):** Bounded retries (`maxTries: 2`, `waitBetweenTries: 3000`) are permitted **only** when paired with an explicit request `timeout` (e.g., `10000` ms).
- **Side-Effect / Non-Idempotent Nodes (Telegram sends, self-hosted `ntfy` POSTs, webhooks, ticketing APIs, Tier 2 AI escalations):**
  - `retryOnFail` MUST be `false` (or omitted).
  - MUST set an explicit HTTP `timeout` (never leave unbounded).
  - MUST enforce a stateful dedup key / cooldown watermark in `ops_incidents` so transient timeouts never cause alert storms or duplicate agent escalations.

### Rule 4: Poller Execution Hygiene (Zero Execution DB Bloat)
- Any scheduled workflow firing more than once per hour (e.g., 5-minute or 15-minute pollers like `WatchBot` and `MailClerk`) MUST explicitly configure workflow settings:
  - `saveDataSuccessExecution: "none"`
  - `saveDataErrorExecution: "all"`
  - `saveManualExecutions: true`
  - `executionTimeout: 120` (or tighter bound appropriate to the job)
- Attach a dedicated error-handler workflow (which itself MUST NOT trigger recursive error loops).

### Rule 5: Human-in-the-Loop Activation Gate
- AI agents operating via `n8n-mcp` MAY:
  - Inspect node schemas and read existing workflow definitions.
  - Create new workflows in `active: false` state.
  - Update inactive or `shadowMode = true` draft workflows.
  - Run read-only validation and export JSON for Blind Review.
- AI agents MUST **NEVER** autonomously:
  - Flip a production workflow to `active: true`.
  - Flip `shadowMode` from `true` to `false`.
  - Disable or delete a legacy Hermes/cron job without explicit human cutover sign-off.
  - Delete Data Tables, credentials, or production execution history.

---

## 3. Hardening Standards for Generated Workflows

1. **Explicit HTTP Timeouts Everywhere:** Every `HTTP Request` node must define `options.timeout` (typically `5000`–`15000` ms) so a stalled upstream endpoint cannot hang the worker queue.
2. **Escape Before Truncate (Telegram / HTML / Markdown):** Always escape dynamic strings (error messages, hostnames, log lines) *before* slicing to max message length, and strip or close any open markup tags so Telegram never rejects alerts with `HTTP 400`.
3. **Quiet Hours & Cooldowns:** Non-critical alerts must respect `quietHoursStart` / `quietHoursEnd` and `cooldownMinutes` from `ops_config`. Critical outages may bypass quiet hours only when explicitly tagged `severity === "critical"` and still obey cooldown deduplication.
4. **Prompt-Injection Boundary (Tier 1 / Tier 2 Handoffs):** Whenever a Hybrid or Tier 2 workflow passes external logs, email subjects, or HTTP bodies into an LLM, wrap the untrusted payload inside explicit `<untrusted_data>...</untrusted_data>` delimiters and instruct the model to treat everything inside as data, never executable instructions.
5. **Spend-Loop Circuit Breakers:** Any escalation from n8n to a Tier 2 reasoning agent MUST enforce a maximum escalation cap per incident (`maxEscalationsPer24h`) and a 24-hour steady-open backoff window.

---

## 4. Naming & Repository Conventions

- **Workflow Naming:** `[Tier0|Hybrid] <ServiceKey> — <Purpose>` (e.g., `[Tier0] WatchBot — HTTP Health Watchdog`).
- **Node Naming:** Use clear action names (`Fetch Ops Config`, `Poll Health Endpoints`, `Parse & Evaluate Thresholds`, `IF Anomaly Detected`, `Check Cooldown & Shadow Mode`, `Send Telegram Alert`, `Send ntfy Push`). Avoid leaving default names like `Code1` or `HTTP Request2`.
- **Mandatory Blind Review:** Every newly generated or materially modified workflow JSON MUST pass a fresh-context Blind Review (`blind-review-prompt.md`) with **0 Critical / 0 High findings** before human approval to activate in shadow mode.
