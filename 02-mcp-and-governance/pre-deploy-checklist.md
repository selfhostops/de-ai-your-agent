# Human-in-the-Loop Pre-Deploy & Cutover Checklist

Use this quick 2-minute gate before activating any AI-drafted n8n workflow in **shadow mode**, and again before flipping `shadowMode` to `false`.

---

## Gate A: Before Activating in Shadow Mode (`shadowMode = true`)

- [ ] **Workflow Created Inactive:** Confirmed `active: false` while drafting over `n8n-mcp`.
- [ ] **Blind Review Passed:** Fresh-context review (`blind-review-prompt.md`) returned **0 Critical** and **0 High** findings; all Medium findings resolved or explicitly accepted.
- [ ] **Zero Secrets in JSON:** Exported workflow JSON scanned for plaintext tokens, keys, passwords, and private IPs — **0 matches**.
- [ ] **Credentials Bound by ID:** Every authenticated node uses a scoped n8n Credential ID (tested individually).
- [ ] **Timeouts & Retries Audited:** Every `HTTP Request` node has an explicit `timeout`; zero side-effect POST nodes have `retryOnFail: true`.
- [ ] **Poller Hygiene Set:** High-frequency schedules have `saveDataSuccessExecution: "none"`, `saveDataErrorExecution: "all"`, and an `executionTimeout`.
- [ ] **Shadow Mode Verified:** Confirmed `ops_config.shadowMode = true` for this `workflowKey`, and ran 1 manual test confirming `"SHADOW_WOULD_ALERT"` logs to `ops_incidents` with **zero** live Telegram/`ntfy` sends.
- [ ] **Human Sign-Off:** Flip `active: true` in n8n UI (while `shadowMode` remains `true`) to begin 48–72h parallel burn-in.

---

## Gate B: Before Production Cutover (`shadowMode = false`)

- [ ] **48–72h Burn-In Parity:** Shadow logs in `ops_incidents` matched (or improved on) the legacy AI agent cron with zero false-positive alert storms and zero unhandled execution errors.
- [ ] **Synthetic Failure Test Passed:** Triggered one simulated failure to verify Telegram HTML/`ntfy` formatting, cooldown suppression, and quiet-hours routing.
- [ ] **Backup Export Committed:** Exported sanitized workflow JSON committed to private Git repo (secrets redacted).
- [ ] **1:1 Cutover Window:** Flipped `ops_config.shadowMode = false` AND paused the exact legacy Hermes/agent cron inside the same 5-minute window so nothing double-pages.
- [ ] **Instant Rollback Ready:** Confirmed reverting takes <30 seconds (set `shadowMode = true` + re-enable legacy cron).
