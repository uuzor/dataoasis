# Build Plan — plan.md

17 days to deadline (Aug 10). Ordered so the riskiest unknowns get resolved first, and each phase produces something demoable rather than sitting half-built until the end.

---

## Phase 0: Validate the risky assumptions (do this before anything else)

Everything downstream depends on these working. Spike them in isolation first.

- [ ] **Confirm the token router works with Claude Agent SDK.** The Agent SDK's officially documented model routes are the Anthropic API, Amazon Bedrock, and Google Vertex AI — third-party routers (your Kimi-backed one) aren't a documented path. In practice this usually works if the router exposes an Anthropic-API-compatible endpoint and you point the SDK at it via a base-URL override, but this needs a real spike, not an assumption: write one `query()` call through the router today and confirm tool-calling and streaming both work end-to-end. **If it doesn't work cleanly, have a fallback** (direct Anthropic API for the hackathon build, keep the router as a cost-optimization for later) so this doesn't block Phase 3.
- [ ] Stand up DataHub Core locally (quickstart), confirm the MCP Server connects and returns real lineage/schema for a loaded sample dataset.
- [ ] Pick your demo dataset now, not later — recommend **healthcare** (planted data quality issues, good PII-tagging story for Flow 1/2) as primary, or **nyc-taxi** (planted freshness issues, good lineage-break story for Flow 4). Whichever you pick shapes every later demo decision.
- [ ] Set up one real (or realistic mock) GitHub repo and Sentry project to develop the two custom connectors against — don't build against imagined API responses.

---

## Phase 1: Data Connectors

### 1A — Native ingestion (Postgres/MySQL)
- [ ] Recipe generator: takes customer connection info → produces DataHub YAML recipe programmatically
- [ ] Connection management: encrypted credential storage (Secrets Manager/Vault, not a plain DB column)
- [ ] Scheduler/worker: runs recipes on-demand (Flow 0 trigger) and on a refresh schedule
- [ ] Decide and document your multi-tenancy model now (shared DataHub instance with tenant tagging for the demo; note the per-instance production alternative in the README)

### 1B — GitHub (check native scope first, then extend)
- [ ] **Before building anything custom:** DataHub does list a native GitHub source — inspect exactly what it ingests (likely repo/file-based lineage or docs sync, not commit-level "this diff broke that table" causality). Don't assume it covers your use case; confirm by reading its actual capability docs or source.
- [ ] Whatever gap remains (commit → dataset causal linking, which is your real differentiator), build it using the **DataHub Skills** workflow: `/load-standards` → `/datahub-connector-planning` (generates a `_PLANNING.md` blueprint) → build → `/datahub-connector-pr-review`
- [ ] Auth: GitHub App/OAuth, read-only
- [ ] Mapping: customer manually confirms which repo paths correspond to which DataHub datasets/jobs (don't attempt auto-inference under this timeline)
- [ ] Ingestion trigger: webhook on push/PR-merge if you're deploying somewhere reachable; scheduled polling if running local-only
- [ ] Write target: link commit (SHA, author, timestamp, message, diff summary) to the affected dataset/job

### 1C — Sentry (fully custom)
- [ ] Build via the same DataHub Skills workflow as 1B
- [ ] Auth: Sentry API token, scoped to project(s)
- [ ] Ingestion trigger: Sentry's native webhook on new issue (real-time, don't poll)
- [ ] Match issues to jobs/tables by service-name + timestamp window
- [ ] Write target: issue metadata (error type, frequency, first/last seen) linked to the corresponding job/table

### 1D — Write-back plumbing (build early, everything needs it)
- [ ] Thin client wrapper around DataHub's **GraphQL API/SDK** for: `raiseIncident`, Context Document create/update, tag/policy writes where relevant
- [ ] **Confirm this goes through GraphQL/SDK, never through MCP** — the MCP Server is read-only today
- [ ] One consistent schema for all write-backs so later agent runs can query prior incidents/decisions predictably

---

## Phase 2: Permission & Scoping Engine

- [ ] Policy store: role/user → table/row scope (this is *your* engine — DataHub's own Policies are metadata-level, not row-level, so don't rely on them for this)
- [ ] Row-level SQL scoping: the WHERE clause enforcing "own rows only" is injected by your system, never left for the LLM to remember or self-police
- [ ] Design the `can_use_tool` callback (this plugs into Phase 3) — every `db_query`/`db_propose_write` call must pass through it before executing
- [ ] Test harness: deliberately try out-of-scope queries through the agent and confirm they're hard-blocked at the tool layer, not just discouraged by the prompt

---

## Phase 3: Agent Runtime (Claude Agent SDK)

- [ ] Confirm Phase 0's router spike passed — this phase is blocked until it does
- [ ] Build custom in-process tools: `db_query`, `db_propose_write`, `raise_incident`, `write_context_doc`, `github_read`, `sentry_read` — each wraps Phase 1/2 logic, never raw access
- [ ] Wire DataHub MCP Server in as the read-tool source
- [ ] Write one task-specific system prompt (or SDK subagent) per flow: access-request, documentation, incident-diagnosis, chat-and-edit
- [ ] Wire the `can_use_tool` callback from Phase 2 into every tool call
- [ ] Set run bounds on every job: `--max-turns`, `--max-budget-usd` (or cost-tracking equivalent through your router) so a confused run can't loop indefinitely
- [ ] Isolation: one ephemeral working directory/container per job — never a shared long-running session across tenants

---

## Phase 4: API & Job Layer

- [ ] POST endpoint(s), one per task type (or one generic endpoint with a `task` field) — enqueues a job, returns `{job_id}` immediately (this has to be async; a real agent run takes real time)
- [ ] Job queue/worker to pick up and run Phase 3 sessions
- [ ] Result store + `GET /jobs/{id}` for polling, plus optional webhook callback for completion
- [ ] Tenant/auth identification on every request — this is what Phase 2's policy store keys off of

---

## Phase 5: Flow-specific wiring

- [ ] **Flow 1 (Access-Request):** read ownership/tags/precedent from DataHub → decision branch → write decision as a Context Document → optionally mirror as a DataHub Policy for internal/table-level grants
- [ ] **Flow 2 (Chat-and-Edit):** read path scoped by Phase 2; write path proposes in plain language, validates against any documented business rules, requires confirmation, then executes and logs
- [ ] **Flow 3 (Documentation):** schema + lineage + (once built) GitHub/Sentry context → draft description/Context Document → auto-publish or route for approval. Remember the differentiation note: plain schema-to-docs isn't enough on its own, DataHub Cloud already does that — the GitHub/Sentry context is what makes this yours.
- [ ] **Flow 4 (Incident/Root-Cause) — build the full loop described below, this is your centerpiece:**
  - Walk lineage upstream from the affected node
  - Check each upstream node: schema changes, run status, freshness, prior Incidents, linked GitHub commits, linked Sentry issues in the same window
  - Correlate into an evidence-cited hypothesis (never a bare conclusion)
  - If it's a data-level fix, propose through Flow 2, scoped by permission
  - Write outcome as a native Incident + linked Context Document regardless of whether it auto-fixed or just diagnosed

---

## Phase 6: Frontend / Demo UI

Keep this lean — it exists to make Phase 5's loop visible and explainable, not to be a full product UI.

- [ ] Chat interface — front door for Access-Request and Chat-and-Edit flows
- [ ] **Incident view** (this is your strongest visual asset for judges):
  - Timeline: code change → deployment → logs/Sentry issue → affected dataset/dashboard
  - "Most likely cause" panel showing the evidence chain, not just a conclusion
  - Blast-radius view: downstream lineage of what else is affected
  - Fix workflow actions: assign owner, open PR, create ticket, or (for data-level issues) apply the proposed fix directly
- [ ] Simple tenant/demo-customer switcher if you want to show multi-tenancy working live

---

## Phase 7: Demo & Submission Prep

- [ ] Lock 1-2 concrete demo scenarios against your chosen sample dataset (a planted incident + a companion commit/Sentry issue you've set up to "cause" it)
- [ ] Record the <3-minute video: show read → diagnose (with cited evidence) → act/propose → write-back, end on the DataHub UI actually showing the new Incident/Context Document
- [ ] Public repo with Apache 2.0 license file visible in the About section
- [ ] README: clear setup instructions, architecture summary, what's built vs. roadmap (BullMQ/Redis ingestion, auto-inferred code-to-table mapping, per-tenant instance isolation)
- [ ] If pursuing the open-source bonus: open the actual PR(s) for your GitHub-extension and Sentry connectors to `datahub-project/datahub` before submission, so it's verifiable
- [ ] Decide on the Most Valuable Feedback survey opt-in

---

## Order-of-operations summary

Phase 0 (validate) → Phase 1D (write-back plumbing, since everything reads/writes through it) → Phase 1A (native connectors, fast win) → Phase 2 (permission engine) → Phase 3 (agent runtime) → Phase 1B/1C (custom connectors, can run in parallel with Phase 3 once Phase 0's GitHub/Sentry setup is ready) → Phase 4 (API/jobs) → Phase 5 (flows) → Phase 6 (UI) → Phase 7 (submission).
