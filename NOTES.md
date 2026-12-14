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
  path needs one consent approval set to auto before it can run unattended. `cw_system_get_system_info`
  returns the version, cloud flag, region, server time zone and active license bits, which is the
  quickest way to confirm which instance a connection points at. Jeff's instance is on-premise
  (`isCloud` false), version v2025.1.10761, server time zone Eastern Standard Time, with the
  Agreement, SalesManagement and AuditTrail license bits active.
- 2026-12-07 (confirmed, live reads against `cw.entechus.com`, the ConnectWise behind the session's
  connection): the instance is Entech's own, so CWM discovery is against real data rather than a
  proxy. Agreement records carry id, name, type, company id and identifier, `agreementStatus`
  (Active, Cancelled), `cancelledFlag`, `dateCancelled`, `reasonCancelled`, start and end dates,
  `noEndingDateFlag`, `billAmount`, `billOneTimeFlag`, `billingCycle`, `invoicingCycle`,
  department, location, an optional opportunity link, and custom fields (Age, Auto Increase,
  Computer Installs, Legacy Agr?, Initial Contract Term).
- 2026-12-07 (confirmed, same reads): **`billAmount` is not MRR on its own.** One live retainer
  reports 5000 with `billOneTimeFlag` true on a contract-year cycle, a Time and Materials agreement
  reports 0 with no additions at all, and an old cancelled retainer still reports 26600. Per-customer
  MRR therefore needs a rule (Active, not one-time, monthly billing cycle) plus the agreement's
  additions for quantity times price. Still unverified: whether a managed-services agreement's
  additions actually carry recurring quantity and price.
- 2026-12-07 (confirmed, same reads): the churned-customer list for D-016 comes straight out of CWM.
  Cancelled agreements carry `dateCancelled` and `reasonCancelled`, so a full departure is
  identifiable with its date, with no list to request from Entech by hand.
- 2026-12-07 (confirmed, all three active agreements for one customer): MRR per agreement is the sum
  of its uncancelled additions on `extPrice`, excluding lines with a future effective date. The
  agreement's own `billAmount` is 0 on every active monthly agreement sampled, so it cannot be used.
  For 360 Orthopedics the three active agreements compute to 2,015.33, 3,254.75 and 16,390.50 a
  month, 21,660.58 in total. Superseded price lines stay on the record marked Cancelled (one Office
  365 agreement alone holds 28 lines, of which 25 are old prorated seat changes), so an unfiltered
  sum overstates badly.
- 2026-12-07 (confirmed, unresolved): a customer total taken from the agreement list, 24,260.02 across
  three agreements (Zach's own calculation), is 2,599.44 higher than the same three computed from
  their additions, 21,660.58. Two of the three reconcile to the cent (2,015.33 and 3,254.75). The
  whole gap sits on the managed services agreement, where the screen implies 18,989.94 against
  16,390.50 from its fifteen addition lines. Sixteen filter and valuation combinations were tested
  against those lines, including gross seats, included seats and every status, and none reproduces
  the screen figure, so its source is still unexplained. Candidate causes: three lines carry a
  quantity but a zero extended price (21 server seats, 223 Huntress endpoints, 135 EBPP units), or
  the agreement has a products section the connector exposes no operation for.
- 2026-12-07 (confirmed, the three December invoices for one customer): billing for 360 Orthopedics
  is 19,088.94 (managed services), 3,254.75 (Office 365) and 2,015.33 (cloud server), 24,359.02 in
  total. All three are closed, dated 2026-12-03, reference Monthly Billing for December. That is
  99.00 more than the same three agreements show on the agreement list, the difference being one
  workstation true-up. The managed services invoice carries 14 product lines, two of which (data
  protection at 2,453.06 and workstation backup at 158.00) are not in the agreement's additions at
  all. The invoice is therefore the only source that reproduces what the customer is actually billed.
- **HubSpot** (`hubspot`, Synthreo-hosted): CRM objects (companies, contacts, deals, tickets,
  owners, pipelines, properties) and engagements: calls, meetings, notes, tasks, with search.
  **Gap:** no operation for email engagements, marketing email events, link clicks or website
  page views. The ToS-view signal cannot be read directly. Workaround, now confirmed
  (2026-11-23, operator): Entech stamps a property on the record when the ToS page is viewed, so
  `hs_contacts_search` / `hs_companies_search` can filter on it. Still to find: the property's
  name and its values.
- 2026-12-07 (confirmed, operation list on a live HubSpot connection, installId 2890, connectionId
  4048): searching the connector's operation names and descriptions for `email` returns no matches
  at all, so logged email cannot be read through this connector. D-012's fallback therefore holds:
  communication signals come from the notes, calls, meetings and tasks AMs record, not from email
  threads. The answer transfers to Entech because it is a property of the connector, not a tenant.
- 2026-12-07 (confirmed, property definitions read on the live HubSpot connection): there is no ToS
  or terms property on either object. Companies carry 436 properties and contacts 651, and a search
  of names and labels for tos, terms, terms of service and t&c returns nothing on either. The
  ToS-view signal the plan assumed does not exist in Entech's HubSpot today, so it has to be dropped
  from the MVP or captured by a new form or page-view property before it can be used.
- 2026-12-07 (confirmed, same read): HubSpot already holds a health score of its own. Companies carry
  `new_health_score_may_18_2026_10_04_am` with a companion status property whose values are Healthy,
  Neutral and At-Risk, alongside `actual_mrr`, `agreement_expiration`, `renewal_date` and the
  contract rollups `hs_active_contracts_mrr`, `hs_active_contracts_arr` and `hs_active_contracts_tcv`.
  Any detector built here must either reconcile with that score or explain why it differs.
- **ScalePad** (`scalepad`): in the catalog (Lifecycle Manager hardware age and warranty,
  ControlMap, Backup Radar; API key). It has no Synthreo-hosted door, so its operation names are
  only visible after someone connects it.
- **SmileBack**: NOT in the Pylon connector catalog (checked 2026-11-02 against the full
  `available` list). Jeff says Pylon has an API key credential type for it. Options: a custom
  REST API connector (`create_rest_api_connector`) or a code step using a stored credential.
  The guide prefers a connector; a hand-rolled call needs a stated reason.
- **Microsoft 365** (`ms365`): `m365_mail_read_email` reads one mailbox per call. By default
  the connection's own mailbox; other mailboxes only if configured as shared mailboxes with
  Full Access granted by the account owner. Alternative: a company-shared workflow each AM
  enrolls in with their own M365 connection, so each run reads that AM's own mailbox.
  Inferred, to verify: whether an enrolled AM's run can write to the shared datastore.
- **Teams**: `m365_teams_send_teams_message` can deliver alerts.

### Tenant and delegation
- 2026-12-02 (confirmed, `list_connectors`): Jeff's ConnectWise connection in this environment is
  his own, personal scope, per-user API key, and usable. It does not satisfy Phase 2 step 2 for the
  build, which belongs to Zach in Entech's tenant (D-011). It is good for confirming what the
  connector exposes and for checking the shape of a record before Entech is touched.
- 2026-12-07 (confirmed, `list_connectors`): HubSpot (installId 2890, connectionId 4048) and
  Microsoft 365 (installId 401, connectionId 1400) are connected in this environment on Jeff's own
  personal scope, both usable, alongside ConnectWise. ScalePad (installId 2891, connectionId 4049)
  is connected too, so the only one of the five still missing is SmileBack, which is not in the
  catalog at all. GitHub is listed as available and not connected, which D-017 needs.
- Entech's solution must run in Entech's tenant on Entech's credentials (inferred: their CWM,
  HubSpot, ScalePad, SmileBack and mailboxes are Entech's). If Synthreo builds it through a
  delegated session, the guide says: only company-owned automations, an Entech user must be the
  execution owner, agentic create and workflow create refuse connector bindings, connectors are
  bound only via `workflow_plan_import` + `workflow_apply_import` creating a new company
  workflow, and the execution owner must connect every connector themselves.

## Gotchas

- 2026-11-02: `workflow_list_templates` with a `slug` can exceed the MCP response ceiling
  (32,000 characters). The churn score template is about 70,000.

## References

- Pylon build guide: call `get_build_guide` on the Pylon MCP (sections: runbook, workflow,
  agentic, persistence, connectors, libraryPages, and others).

## ScalePad

- 2026-12-07 (confirmed, the ScalePad API reference in this session's ScalePad connector; reference
  only, no tenant data read): ScalePad exposes exactly what Phase 2 asked for, and from one endpoint.
  `GET /app/v1/assets/hardware/dashboard` returns, for the whole account or for one client via
  `filter[client_id]`: `total_assets.age_bands` (asset counts per age bucket in completed years since
  purchase, plus `unknown_count` for assets whose purchase date is missing or in the future),
  `replacement_due` (count and due-soon count, with its window in days) and `warranty_expired` (count
  and due-soon count, with its window in days), each stamped with an `as_of` timestamp.
- 2026-12-07 (same read): the rest of the hardware surface is `GET /app/v1/assets/hardware/lifecycles`
  (active lifecycle records), `POST /app/v1/assets/hardware/overview`, `GET /app/v1/assets/hardware`,
  and in the CS API `GET /cs/v1/warranty/summary`, `GET /cs/v1/warranty/pricing`, `GET /cs/v1/insights`
  and `GET /cs/v1/insights/{insight_id}/assets`. Authentication is an `x-api-key` header.
- 2026-12-07 (same read, two gates): the hardware endpoints return 402 `PRODUCT_SUBSCRIPTION_REQUIRED`
  without a paid Lifecycle Manager subscription, so Entech's licence has to be confirmed before this
  signal is counted; and Lifecycle Manager is US-only, which is fine for Entech but rules out any
  Canadian or UK customer later. `age_bands` is also omitted when unavailable, so an age share is
  only as good as the purchase dates behind it.

## SmileBack

- 2026-12-07 (confirmed, ScalePad's own API documentation read through this session's ScalePad
  connector): ScalePad cannot stand in for SmileBack. ScalePad publishes seven public product APIs,
  Core, Quoter, Control Map, ScalePad CS, Platform, SaaS Manager and BackupRadar, and none covers
  survey, CSAT or satisfaction responses. A documentation search for SmileBack returns only the
  product-APIs page, which does not list it. SmileBack therefore keeps its own route, a custom REST
  connector or a code step with a stored credential, exactly as `PHASE2-KICKOFF.md` step 6 says.
- 2026-12-07 (from search results, not from a page I could read): SmileBack now sits under ConnectWise,
  and its API authenticates with a Client ID and Client Secret rather than a single API key. The
  authorization step posts to `https://<app_url>/api/token`, and SmileBack's own Swagger page at
  `app.smileback.io/api/docs` is where the endpoints can be explored. The API is described as built
  for customers and BI tools to replicate SmileBack data.
- 2026-12-07 (unverified, two pages could not be read): `docs.connectwise.com/SmileBack/040/010/010`
  was refused by the URL safety policy and `help.smileback.com` did not answer its robots.txt, so the
  exact base URL, the endpoint list and any history retention limit are still unconfirmed. The
  12-month question has to be answered by running one dated call, not by reading about it.
- 2026-12-10 (confirmed, CWM through the session's read-only connection, `cw.entechus.com`): the
  churned-customer list for D-016 comes straight out of agreements, with no request to Entech. A first
  query for cancelled agreements ending on or after 2024-12-10 returned the 100-row page cap: all 100
  end in 2026, between 2026-02-28 and 2026-12-08, across 56 companies. Because the query was ordered
  newest first, the cap means 2025 and 2024 are still unread, so the list is partial and needs paging.
- 2026-12-10 (confirmed, same pull): a cancelled agreement is not the same as a lost customer. Fifty-six
  companies had at least one cancellation in the newest 100 rows, and several are cleanups rather than
  departures: Metro Ice cancelled five agreements on 2026-11-30, FSS Company five, Babe's Plumbing
  four. The D-016 full-departure test therefore needs each company's remaining active agreements
  checked before anything is counted as a churn.
- 2026-12-10 (confirmed, full pull plus a per-company second pass over the 78 companies involved):
  the churn list is settled enough to classify. Since 2024-12-10 there are 150 cancelled agreements
  across 78 companies. Sorting each one against its company's live agreements gives three buckets:
  106 agreements at 46 companies with nothing live left (the churn set); 8 agreements at 5 companies
  where a replacement agreement started within 120 days of the cancellation (Canterbury School, Royal
  Auction Group, Azorra Aviation, Caymas Terrace, Goldstein Environmental Law), which is a migration
  and not a churn; and 36 agreements at 27 companies where the company is still live but nothing new
  started, which D-016 calls a partial downgrade and does not count.
- 2026-12-10 (method, and why it matters): without the split, all 78 companies would be labelled
  churned, nearly two thirds of them wrongly, which would make the D-015 backtest measure nonsense.
  Exclude Entech's own company record (id 2) from the customer set; it appears in the partial bucket.
  The 46 are candidates until each is eyeballed: CWM holds legacy records where an agreement was
  cancelled years ago and the endDate still sits in the future.
- 2026-12-11 (operator confirmation, Jeff Hirth): Canterbury School, Royal Auction Group and Caymas
  Terrace are still clients who signed a renewal, which matches the pull, where each had a replacement
  agreement start within days of its cancellation. Jeff also confirmed the general case: a single
  agreement cancelled while the customer stays is often a business-need change, not a departure, so the
  27 companies in that bucket stay out of the churn set. Recorded as D-022.
- 2026-12-14 (operator confirmation, Jeff Hirth): every company on `entech_departed_customers.xlsx` is
  a churned client. The list is 48 companies and 117 cancelled agreements, exits from 2025-05-08 to
  2026-12-08, and is now final as the backtest set (D-023). The count moved from 46 on 2026-12-10 to 48
  because the second pull filtered on `dateCancelled` rather than `endDate`, which is the honest field.
- 2026-12-14 (operator approval, Jeff Hirth): Phase 3 approved as D-024, scoped to ConnectWise only and
  shadow mode. The Phase 3 build guide is section 8 of `PHASE2-KICKOFF.md`. Zach builds it in Entech's
  tenant; no agent here can.

## Crosswalk (step 8)

- 2026-12-14 (confirmed, live reads against Entech's CWM and HubSpot): the crosswalk needs no fuzzy
  matching. HubSpot's company object carries a custom property `cwm_id` (label `cwm_id`, number,
  property group `connectwise`), so a CWM company joins to its HubSpot record on that number. Of 2,000
  HubSpot companies read, 1,954 carry a `cwm_id`.
- 2026-12-14 (confirmed, search by cwm_id across the backtest set): 33 of the 48 departed customers have
  a HubSpot company record carrying their CWM id, so the detector can evaluate HubSpot signals on those
  33. The other 15 have no HubSpot company at all, which caps HubSpot-based coverage on the backtest at
  69% before any signal is computed.
- 2026-12-14 (data quality, same search): CWM id 38279 is carried by two different HubSpot records,
  `Silver Rock Enterprises, Inc.` and `MedConnectUSA`. The rule for a duplicate is settled by D-025 and
  section 8.9 of `PHASE2-KICKOFF.md`. The newest-record shortcut first suggested in this line is
  superseded: the records behind a shared id are usually different companies, so newest wins would
  attach the wrong one's activity to the customer.
- 2026-12-14 (method): the active CWM book is 1,541 companies (1,475 `2. Active`, 66 `3. Active
  (Note)`), read in two pages of the CWM company list. HubSpot's company list is larger than 2,000 and
  was only partly read, so the active-book side of the crosswalk needs either the remaining pages or the
  same cwm_id search run in batches of about 48 ids.
- 2026-12-14 (confirmed, completed for the whole active book): 542 of the 1,541 active CWM companies
  (35.2%) have a HubSpot company carrying their `cwm_id`; 999 have none. The HubSpot IN filter on a
  search accepts at most 100 values, so the active book was covered in 13 batched searches of 100 ids
  each, after 8,000 HubSpot companies had been read in pages of 1,000. A customer with no HubSpot
  record cannot carry HubSpot signals at all, so those 999 score on CWM alone until a record exists.
  The crosswalk is `entech_hubspot_crosswalk.xlsx`.
- 2026-12-14 (data quality, full active book): 153 `cwm_id` values are carried by more than one
  HubSpot company record, so a join on that number needs a duplicate rule before it is trusted.
- 2026-12-14 (rule drafted, D-025, section 8.9 of `PHASE2-KICKOFF.md`): a customer joins to HubSpot on
  its CWM id alone. Where several HubSpot companies carry one id, a single record that proves identity
  (domain equal to the CWM website host, or a name equal after normalizing) is taken; several that
  prove it mean the customer exists twice and all are read as one; none that prove it means no join and
  the client is marked ambiguous. Newest-modified wins is ruled out: for CWM id 36034 (Avast Business
  (V)) the three records are Alzheimer's Germ Quest, Paper Airplanes and The CREST Network, so it would
  attach a different organization's activity to the customer.
- 2026-12-14 (confirmed, applied to the 12 active duplicates): nine resolve on a tie-breaker,
  Depend-O-Drain and Silver Rock Enterprises are one customer twice, and Avast Business (V) stays
  ambiguous. HubSpot signals therefore reach 541 of 1,541 active customers.
- 2026-12-14 (confirmed, Pylon build guide persistence section and the datastore tools' schemas): a
  datastore table is created with `datastore_create_table`, taking a `databaseId`, a table name and
  `columns` as a list of `{name, type}`. The datalake type enum is `binary, blob, bool, datetime, file,
  integer, json, list, number, picture, reference, text`, and a column with no type given is text.
  Reads and writes outside a workflow go through `datastore_query_sql` and `datastore_execute_sql`,
  which is DuckDB SQL. Inside a workflow it is the datastore node, with `op='upsert'` by business key,
  `op='lookup'` with `on_match='drop'` and `op='claim'`. Consequence for this project: MRR is a
  `number` and never an `integer`, because cents matter, and every id is `text`.
- 2026-12-14 (written, section 8.10): the five tables are specified column by column with their Pylon
  types and each table's business key, so section 8.7 step 1 is now a create-as-written job.
- 2026-12-14 (confirmed, the ConnectWise connector's own operation schemas): `cw_finance_list_invoices`
  carries id, invoiceNumber, type, status, company, billToCompany, date, dueDate, total, subtotal,
  salesTax, balance, payments and the agreement, project and ticket links, but **no product lines**. The
  product lines D-020 reads therefore have to come from `cw_finance_get_invoice` on the invoices that
  feed MRR, one call each. Confirm on the first customer that the lines come back on that call.
- 2026-12-14 (confirmed, same read, and it changes the spec): the company record's fields are id,
  identifier, name, status, the address block, phoneNumber, website, territory, market, accountNumber,
  defaultContact, site, deletedFlag, lastUpdated, updatedBy, dateEntered, enteredBy. **There is no
  account manager field.** So the AM is either a custom field reached with `customFieldConditions` or
  the ticket owner, and which one has to be recorded on the first customer before
  `days_since_am_activity` can be computed at all.
- 2026-12-14 (written, section 8.11): the collector's seven bulk reads and the eight signal keys are
  specified, each with its formula, the read it comes from, and the exact condition under which it
  writes null instead of zero. A customer with fewer than six of the eight signals is written with band
  `unrated` rather than scored, so a thin read cannot pass as a confident green.
- 2026-12-14 (written, section 8.12): the score is a points index, not a fitted model, because 48
  churners cannot train anything without overfitting. Seven signals carry one to three points each,
  21 in all, and MRR is the qualifier and the size yardstick rather than a scored signal: no MRR means
  already gone or unratable, and MRR is what turns an aged balance into a share of a month. The
  denominator is fixed at 21 so missing evidence cannot produce a confident red, and a customer needs a
  non-null MRR plus five of the seven scored signals or it is written unrated.
- 2026-12-14 (design note, worth keeping): v0 bands of green under 25, amber 25 to 44 and red from 45
  are provisional and exist only so the first backtest has something to measure. The tuned numbers and
  the recall and lead time they produced go into DECISIONS.md together, and the version string rides on
  every scores row so an old score can still be reproduced.
- 2026-12-14 (confirmed, the tenant's own workflow list and one run trace): **SmileBack is reachable in
  this tenant, but through a Pylon workflow rather than a connector.** The workflow is "Smileback
  reviews - token and list", workflowId 01a25241-f3a5-7b16-b1ac-788444b8acc6, published v12,
  company-owned, execution owner Stephen Tracy (stephen@entechus.com), enabled. Its last run,
  2026-12-14 18:36 UTC, was started from a session and succeeded in 9.5 seconds across ten steps:
  input, a token call, a reviews call, a count call, two code steps, an artifact step and an output.
- 2026-12-14 (confirmed, same trace): the run returned exactly **100 review rows**, each with id, agent,
  rating, status, ticket, comment, company, contact, rated_on and permalink. All 100 carried rating 1
  and 24 carried a comment. There is one reviews step and no paging loop, so 100 is a single page and
  not the history: **the 12-month question is still open**, and this run does not settle it. The
  artifact step also writes a CSAT page into the Library under its execution owner, which is why the
  linked item 199627 is unreadable from this session.
- 2026-12-14 (design consequence, needs a decision): a SmileBack review carries the customer as a
  **name**, never as a CWM id. D-025 refuses name-only matching, so SmileBack rows cannot be attached
  to a customer until Zach records an identifier on the review or Jeff agrees a mapping rule. Do not
  fudge this one: attaching reviews by name is how the wrong customer's CSAT lands in a score.
- 2026-12-14 (method): execution output is redacted in the trace (field values show as redacted with a
  character count). Reading it un-redacted needs `workflow_reveal_execution`, a tenant-administrator
  role, and it writes an audit record. Not used here, and not needed to answer the shape question.
