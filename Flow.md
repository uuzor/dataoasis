# Product Flows — DataHub-Native Data Agent Platform

One platform, one shared loop (**read DataHub → reason → act → write back**), exposed through four flows. Each flow below is written so it can be lifted straight into technical implementation docs — trigger, actors, steps, what it reads/writes in DataHub, and the demo moment.

---

## Shared components (built once, used by every flow)

| Component | Purpose |
|---|---|
| **DataHub MCP client** | Single connection layer — pulls lineage, schema, tags, ownership, assertions, run status; pushes annotations/incidents/docs back |
| **Permission engine** | Row-level + role-level scoping. Every flow checks this before read *and* before write. Shared by Access-Request and Chat-and-Edit flows |
| **Chat interface** | Front door for all human-triggered flows (Access-Request, Chat-and-Edit) |
| **Evidence/confidence layer** | Forces every agent conclusion (root cause, doc draft, access decision) to cite the specific DataHub node/field it's based on — no ungrounded answers |
| **Write-back logger** | Standard format for annotations pushed to DataHub, so incidents, docs, and access decisions all show up consistently on a node's history |

---

## Flow 0: Connect & Initial Scan
*(Runs once per customer — everything else depends on this)*

**Trigger:** Customer connects their DataHub instance (or you provision one) and points it at their Postgres/MySQL.

**Steps:**
1. Agent authenticates to DataHub via MCP Server.
2. Pulls full inventory: tables, columns, existing tags, owners, lineage edges, any existing assertions.
3. Flags gaps: tables with no owner, columns that look like PII but aren't tagged, tables with no description.
4. Surfaces a "setup report" to the customer: "You have 40 tables, 12 undocumented, 3 likely-PII columns untagged."

**DataHub reads:** full catalog, tags, lineage, ownership
**DataHub writes:** none yet (this flow *finds* gaps — Documentation and Access flows *fill* them)
**Why it matters:** this is what makes every later flow fast instead of cold-starting each time — and it's your onboarding demo moment ("connect once, see problems immediately").

---

## Flow 1: Chat-to-Access (B2B2C — Access-Request Agent)

**Trigger:** A user (customer's employee, or the enterprise's own end customer) asks for data access, either explicitly ("can I see the refunds table") or implicitly by asking a question chat can't answer without wider scope.

**Actors:** requesting user, permission engine, (sometimes) a human approver

**Steps:**
1. User asks in chat.
2. Agent checks DataHub for: does this table have an existing access policy? Is it tagged sensitive/PII? Who's the owner?
3. Decision branch:
   - **Auto-approve** — table is untagged/low-sensitivity, user's role already covers similar tables (precedent-based).
   - **Route to owner** — table is sensitive or has no policy; agent drafts the request with context ("user X, role Y, asking for Z, similar to prior approved request on table W") and pings the owner.
   - **Auto-deny with reason** — policy explicitly excludes this role.
4. Once resolved, our own permission engine grants scoped access (row-level if it's a B2B2C end-user; table/role-level if internal) — **note:** DataHub's own Policies are metadata-level (who can edit/view things in DataHub's catalog), not row-level access to the underlying database, so the actual grant is enforced by our engine; DataHub is where we read precedent/ownership from and log the decision, not where the row-level rule itself lives.
4b. Table/role-level internal grants can additionally use a DataHub Policy (via GraphQL/SDK) so DataHub's own catalog access reflects the decision too, not just our engine.

**DataHub reads:** ownership, existing tags/policies, prior access-decision write-backs (precedent)
**DataHub writes:** the decision as a linked **Context Document** or Incident-style record (who requested, what was granted/denied, why, citing precedent) via GraphQL/SDK — not via MCP, which is read-only. This is what makes the *next* similar request faster.
**Demo moment:** show a second, similar request auto-resolving in seconds because the first one left a decision trail.

---

## Flow 2: Chat-and-Edit (Read + Write to actual data)

**Trigger:** User asks a question or requests a change in chat ("what were my last 5 orders" / "cancel my last order" / "update my shipping address").

**Actors:** requesting user, permission engine

**Steps — Read path:**
1. Agent checks permission engine — is this user scoped to this data (their own rows only? their role's tables)?
2. Generates SQL scoped to that boundary (the WHERE clause enforcing "own rows only" is added by the system, never left to the LLM to remember).
3. Returns answer.

**Steps — Write path (stricter):**
1. Same scope check.
2. Agent proposes the exact change in plain language ("this will cancel order #4471 and refund $32.00") — never silently executes.
3. Validates against business rules pulled from DataHub context if available (e.g., a glossary term or documented constraint like "orders can't be cancelled after shipped").
4. User confirms.
5. Executes; logs what changed.

**DataHub reads:** schema, glossary terms/business rules if documented, PII tags (to mask in responses)
**DataHub writes:** a log entry noting the table was written to by an agent, timestamp, what changed — feeds the incident flow later if something goes wrong downstream
**Demo moment:** the masking — show a PII-tagged column automatically redacted in a chat answer with no manual config, because DataHub already had it tagged.

---

## Flow 3: New Table/API Documentation Flow

**Trigger:** Flow 0 (or a scheduled re-scan) finds a table/column with no description, or a new table appears.

**Steps:**
1. Agent inspects the table: column names/types, sample values (respecting permission scope), inbound/outbound lineage (what feeds it, what reads it), naming patterns.
2. Cross-references similar, already-documented tables for consistent terminology (uses existing glossary terms where they fit rather than inventing new ones).
3. Drafts a description + column-level docs + suggested owner (inferred from who created/most-queries it, if that data's available) + suggested tags (PII, sensitivity).
4. Either auto-publishes (low-stakes) or routes to a human for approval (if it's guessing at something sensitive).

**DataHub reads:** schema, lineage, existing glossary/tags across the catalog for consistency
**DataHub writes:** description/column docs onto the table entry (via GraphQL/SDK, not MCP — MCP is read-only); longer-form context (e.g. "here's what this table is for and why it's structured this way") as a linked **Context Document** rather than a plain description field
**Differentiation note:** DataHub Cloud already ships a GA "AI Documentation" feature that auto-generates table/column docs from lineage and sample values alone — plain schema-to-docs isn't a real differentiator. Ours needs to pull in **GitHub code context and Sentry error history** (once those connectors exist) so the doc says what code produces the table and what's historically broken, not just what the columns are.
**Demo moment:** point at an undocumented table live, run the flow, show the doc appear in DataHub's UI in real time — and if GitHub connector is live, show it citing the actual commit that created the table.

---

## Flow 4: Incident Detection & Documentation Flow (Tier 1 — DataHub-only)

**Trigger:** either (a) user reports something looks wrong in chat, or (b) an assertion/freshness check fails and DataHub reflects that status.

**Steps:**
1. Agent identifies the affected node (table/dashboard/column).
2. Walks lineage upstream via DataHub.
3. For each upstream node, checks: recent schema changes, run status (failed/late), freshness timestamp, any prior **Incidents** raised on that node (has this happened before?), and — once built — linked GitHub commits or Sentry issues around the same time window.
4. Correlates: finds the most likely upstream cause (e.g., "table X stale since [timestamp]; its parent job Y last succeeded 3 days ago" or, with the GitHub connector live, "table X broke 6h after commit `a3f21` changed the currency function").
5. States the hypothesis **with the specific evidence cited** — never a bare conclusion.
6. If confident and the fix is a data-level fix (not a code fix), proposes it through the Chat-and-Edit flow, scoped by the user's permission level.
7. Writes the outcome to DataHub via GraphQL/SDK (not MCP — read-only) regardless of whether it auto-fixed or just diagnosed.

**DataHub reads:** lineage graph, run status, freshness metadata, schema history, existing assertions, prior **Incidents** on the node, linked GitHub/Sentry annotations (once built)
**DataHub writes:** a native **Incident** via `raiseIncident` (type, title, evidence-backed description, resourceUrn) on every affected node; for longer diagnoses worth preserving as reusable knowledge, also a linked **Context Document** (e.g. a Decision Log entry) — this is also what "Ask DataHub" will surface to future queries on that table
**Demo moment:** the "second incident on the same table resolves faster" moment — same as Flow 1's precedent trick, but for root cause instead of access. Bonus: DataHub's Incident entity already tracks timestamps for MTTD/MTTR, so this can be a literal on-screen metric in the demo.

---

## How the flows share weight (for the pitch)

- Flow 1 and Flow 2 share the **permission engine** — one decides who can see/edit, the other enforces it live.
- Flow 3 and Flow 4 share the **write-back format** — one documents what a table *is*, the other documents what *went wrong* with it.
- Flow 4, when it can't fully resolve (code-level bug, not data-level), still writes back a scoped, evidence-backed pointer to where a human should look next — it doesn't need to solve everything to be useful.
- Every flow gets faster over time on the same customer because they all write to and read from the same growing DataHub context — this compounding effect is your strongest "why now, why us" argument for judges.

---

## Who we're targeting

Not "enterprises" broadly — teams with enough infrastructure maturity that they're drowning in the *coordination cost* of it, not teams who need convincing that governance matters.

**Company profile (ICP):**
- Already running a data catalog or actively evaluating one (DataHub, or migrating off something legacy) — signals they've accepted the problem is real and budgeted for it.
- Stack includes a warehouse/DB + orchestrator (Airflow/dbt) + GitHub + some error tracking (Sentry or similar) — the code-level + runtime-level root cause differentiator only pays off if these pieces exist to correlate against.
- Team size where the pain is acute: too big for one person to hold the whole data map in their head (50+ engineers, or a dedicated data/platform team of 5+); too small to have a fully-staffed governance function that's already solved this manually.
- Visible trigger signals: incident post-mortems citing long root-cause times, a compliance push (SOC 2, GDPR) forcing access cleanup, or headcount growth outpacing documentation.

**Who feels the pain, by flow:**

| Flow | Who feels the pain | What we save them |
|---|---|---|
| Access-Request | Data platform lead / security-compliance owner | Manually approving access requests, chasing "who owns this table," audit trail headaches |
| Documentation | Data/analytics engineers | The always-deprioritized work of writing table docs nobody keeps updated |
| Incident/Root-Cause | On-call data or backend engineer, paged at 2am | Hours spent manually walking lineage + logs + git blame to find what broke and why |
| Chat-and-Edit (general) | Non-technical stakeholders (finance, ops, support) | Dependency on data engineers just to answer a question |

**Buyer vs. champion:**
- **Economic buyer:** Head of Data Platform / VP Engineering — feels the cost in engineer-hours lost to toil and incident MTTR.
- **Champion / technical buyer:** the data or platform engineer who's currently the unofficial "human DataHub" everyone pings — drowning in the problem, so advocates hardest.
- **Secondary buyer (access-request specifically):** security/compliance, especially in regulated industries where audit trails matter more than convenience.

**Positioning takeaway:** not "a DataHub chatbot" — **reducing MTTR and onboarding/access toil for teams that already invested in a context platform but still do the actual diagnosis and documentation by hand.** Sharper and more fundable than "AI for enterprise data," and it maps directly onto the three flows above.

---

## Open questions for technical scoping
- Which flows are must-demo in the 3-minute video vs. described in the README as "also built"?
- For Flow 4, do you build the log-following extension (pulling Airflow/dbt run logs via the link DataHub stores) or keep it strictly to DataHub-explainable incidents for the hackathon?
- Sample dataset choice: nyc-taxi (planted freshness issues → good for Flow 4) vs. healthcare (planted data quality issues → good for Flow 4 + Flow 1's PII sensitivity) vs. fiction-retail (clean schema → good for Flow 2/3 baseline demo, less good for incident flow since nothing's broken).
