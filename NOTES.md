# NOTES: learnings

What agents have learned while working on this project: how things work, pitfalls, environment
facts, and useful references. Decisions go in `DECISIONS.md`, not here.

Add an entry whenever you discover something a future session would otherwise have to rediscover.
Date each entry. Mark each one confirmed (with evidence) or inferred.

## Environment

- 2026-11-02 (confirmed): Project folder is `/Users/jyhirth/Documents/GitHub/entech-churnrisk`
  on macOS. It was empty before the spine was created, and it is not a git repository.
- 2026-12-07 (confirmed, `get_session_identity`): This session acts in tenant (customerId) 73 as
  user 4091, directly and not as a delegated session. It may build company automations, and its
  default ownership scope is company. This replaces the 2026-11-02 entry, which said customerId 1
  as Jeff (user 301); that no longer describes the environment. Unverified: whether tenant 73 is
  Entech's own Pylon tenant, which D-007 depends on. The person in the session states they are Zach
  Johonnett (2026-12-07), so the kickoff's steps 1 and 2 are in their own hands.

## Operator preferences

- 2026-11-02 (confirmed): The operator wants US English spelling and no em-dashes or en-dashes
  in any output, including these files and anything drafted on their behalf.

## Domain

- 2026-11-02 (confirmed, operator): Entech is a Synthreo partner and an MSP. Its account
  managers (AMs) own customer relationships. See D-004 for the signal list and the CEO's quote.
- 2026-11-23 (confirmed, operator): Customer email is auto-logged into HubSpot from connected
  inboxes, so the logged email history is there to read. This is the source for communication
  signals now that mailbox scanning is dropped (D-012).
- 2026-11-23 (confirmed, operator): "Attachment rate" means upsell and cross-sell compared with
  the customer's monthly recurring revenue (D-014), not a count of services against the catalog
  as inferred on 2026-11-02. Needs two numbers per customer: upsell and cross-sell revenue, and
  MRR. Likely source: CWM agreements and agreement additions, plus invoice history.
- 2026-11-02 (inferred): "Predictive" requires labeled history. The best available labels are
  Entech customers who actually churned in the last 12 to 24 months (in CWM, likely companies
  set inactive or agreements canceled). A backtest against them is how to prove the score
  predicts anything. Needs a churned-customer list from Entech.
- 2026-11-23 (confirmed, operator): A list of customers who churned in the last 12 to 24 months
  is available at Entech, so the backtest is feasible.

## Pylon platform facts (read-only exploration, 2026-11-02)

All confirmed by reading the Pylon MCP build guide and connector listings unless marked inferred.

### Choosing the automation type
- Pylon has two families. **Workflows (DAGs)**: fixed order, per-step retries, auditable trace,
  scheduled or webhook triggered. **Agentic automations**: "reach this system and act on what
  comes back" with tool choice at run time. The guide says a judge model "cannot generate text,
  do arithmetic, compare dates or count", so numbers must be computed before asking it.
- Code steps (`a.code`) stop at 330 seconds by default; `longRunning` allows up to 6 hours.
  Matters for a 12-month backfill.
- Publishing requires a green end-to-end test run of the exact revision. Publishing also enables
  the workflow.
- Connector writes default to consent `ask`, which unattended runs refuse. Every write needs
  explicit consent set to `auto` for the automation's run-as user, with the user's approval.

### Relevant templates (no existing churn automations in the Synthreo tenant)
- Workflow `client-health-churn-risk-score` (v1, dag_package): monthly, one row per client
  (tickets, reopened tickets, surveys, overdue invoices, end-of-life devices, security incidents,
  days to renewal, notes), arithmetic for shares, judge rates health healthy / watch / at risk,
  churn risk and main reason, unsure goes to review, short narrative, list to the vCIO.
  Read-only. Its full content is about 70,000 characters, too large for one MCP response.
- Workflow `unhappy-customer-detection-escalation` (v1): on a CWM ticket update, reads latest
  notes at most once per ticket per day, judges frustration and escalation or leave risk, raises
  ticket priority and creates a HubSpot task for the account owner, unsure calls held for
  review, HTML summary.
- Workflow `ar-collections-assistant` (v1): overdue invoices with tone matched to history.
- Agentic `psa-reporting-assistant` (v1): read-only CWM Q&A with computed numbers.

### Persistence
- **Datastore** (`a.data_store`): tenant tables with SQL. `op='upsert'` by business key writes
  idempotently; `op='lookup'` with `on_match='drop'` passes only rows not yet recorded (alert
  deduplication); `op='claim'` for work queues.
- **Resource state** gives webhook-triggered automations per-record claims, checkpoints and run
  caps automatically for CWM, Linear and GitHub webhooks. Scheduled runs get none.
- **Living Library page**: an artifact step writes a dashboard page in the Wingtip Library that
  each run refreshes. A test run writes only to a private test page.

### Connectors (what each can and cannot reach)
- **ConnectWise Manage** (`connectwise`, Synthreo-hosted): reads tickets, ticket notes, ticket tasks,
  invoices, agreements, agreement additions, opportunities (with notes and forecast), sales orders,
  sales activities, projects and their tickets, notes, phases and team members, schedule entries,
  time entries, expense entries, products and catalog products, purchase orders, companies, company
  notes and sites, contacts, configurations with their types, questions and values, members, system
  info, audit trail, documents; can register callbacks (webhooks). **No customer-survey operation is
  listed.**
- 2026-12-02 (confirmed, connector operation list and `cw_system_get_system_info` on Jeff's own
  connection, installId 2895, connectionId 4053): every read operation is `consentMode` auto and
  every create or update is `ask`, `cw_system_create_callback` included, so the real-time webhook
  path needs one consent approval set to auto before it can run unattended. Only the system info
  call was made; the rest is the declared operation list. Read operations cover tickets and their
  notes and tasks, invoices with their line items, agreements and additions, opportunities with
  notes and forecast, sales activities, projects, schedule entries, time and expense entries,
  products and catalog products, purchase orders, companies with notes and sites, contacts,
  configurations, members, audit trail and documents. Three useful extras were found that the
  plan did not call out: `cw_service_list_ticket_notes` (read every note on a ticket in one call,
  rather than only the latest), `cw_finance_list_invoices` (invoice headers per company, the\n  source of AR aging) and `cw_company_list_company_notes` (company notes, the QBR evidence).\n- 2026-12-02 (confirmed, `cw_system_get_system_info`): the connection points at an on-premise CWM\n  (`isCloud` false), version v2025.1.10761, server time zone Eastern Standard Time, with the\n  Agreement, SalesManagement and AuditTrail license bits active. That is the quickest way to\n  confirm which instance a connection points at before trusting its data.\n- 2026-12-02 (confirmed, one cancelled agreement read on Jeff's connection): agreements carry\n  `dateCancelled` and `reasonCancelled`, so a full departure can be dated from CWM directly. That\n  is what makes the D-016 backtest set collectable without asking Entech for a list.\n\n## Gotchas\n\n- 2026-11-02: `workflow_list_templates` with a `slug` can exceed the MCP response ceiling\n  (32,000 characters). The churn score template is about 70,000.\n\n## References\n\n- Pylon build guide: call `get_build_guide` on the Pylon MCP (sections: runbook, workflow,\n  agentic, persistence, connectors, libraryPages, and others).\n