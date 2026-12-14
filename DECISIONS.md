# DECISIONS

A log of every decision on this project. Newest at the bottom. Never delete an entry; if a
decision is reversed, add a new entry that supersedes it and mark the old one `Superseded by D-NNN`.

Decisions are sticky. Only new evidence (a failing test, a document, an explicit operator ruling)
reopens one.

## Format

```
### D-NNN: <short title>
- Date: YYYY-MM-DD
- Type: Operator ruling | Assumption (agent call, reversible) | Proposal (awaiting operator approval)
- Status: Active | Proposed | Superseded by D-NNN | Rejected
- Decision: <what was chosen>
- Over: <the alternative(s) not chosen>
- Why: <reason>
- Cost: <what is lost or risked>
```

Assumptions are calls an agent made to resolve ambiguity without blocking. The operator may
reverse any of them. Proposals are designs an agent put forward that are NOT approved; nothing
may be built from a Proposed entry until the operator approves it and its status becomes Active.

---

### D-001: Maintain a context spine of Markdown files
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: The project keeps four tracking files: `DECISIONS.md` (operator decisions),
  `NOTES.md` (agent learnings), `ROADMAP.md` (accomplished and remaining work), and `STATE.md`
  (current position). The folder must contain enough context that any AI agent from any vendor
  can resume work with no session history.
- Over: Relying on chat history or vendor-specific memory.
- Why: Work must survive across sessions, tools, and vendors.
- Cost: Small overhead at the end of each session.

### D-002: Update the spine at the end of every session
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Every session ends by updating the spine files. The checklist lives in `AGENTS.md`.
- Over: Updating only when something major changes.
- Why: Stale state is worse than no state; a new agent cannot tell the difference.
- Cost: None significant.

### D-003: Spine lives at the repo root, with `AGENTS.md` as the entry point
- Date: 2026-11-02
- Type: Assumption (agent call, reversible)
- Status: Active
- Decision: Put the files at the folder root. `AGENTS.md` is the entry point and holds the
  session protocol. `CLAUDE.md` contains only an import of `AGENTS.md` so Claude Code loads it
  automatically.
- Over: A `docs/` or `spine/` subfolder; a vendor-specific entry file.
- Why: `AGENTS.md` is the cross-vendor convention most coding agents look for first, and root
  placement makes the files impossible to miss.
- Cost: Four extra files at the root once code arrives. Easy to move later.

### D-004: Project goal: autonomous customer churn risk detector for Entech on Pylon
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Build a customer churn risk detector for Entech (a Synthreo partner, an MSP),
  deployed on Synthreo Pylon, that runs autonomously and alerts on potential churn as it finds it.
  Data sources and the signals Jeff named:
  - **ConnectWise Manage (CWM)**, last 12 months: discontent or frustration, requests for admin
    passwords, unpaid or very late bills, failure to approve needed sales opportunities, whether
    QBRs are being delivered, poor customer sentiment.
  - **HubSpot**: account manager (AM) relationship activity: are AMs meeting the customer, is
    contact frequent enough, what is its quality and tone, is the customer blowing us off or
    engaged. A customer viewing the Terms of Service (ToS) link, as tracked by HubSpot, is a
    signal they may be looking to exit their agreement.
  - **ScalePad** (asset lifecycle): report on tech debt.
  - **Each AM's mailbox**: signs of churn in email.
  - **SmileBack** (CSAT): negative feedback.
  - What exactly counts as churn risk is left to AI judgment; the list above is examples.
- Vision (Entech CEO, quoted by Jeff): "Do we have a customer sentiment tool in production yet?
  Thinking through some of the churn this quarter. It's just so much more complicated than
  'service issues.' We need insights to things like AR, email wording, CSAT, attachment rates,
  etc. we have so much data at our fingertips. How do we get more predictive?"
- Over: N/A (this is the charter).
- Why: Entech's CEO wants predictive insight into churn beyond service issues.
- Cost: N/A.

### D-005: Plan only; nothing is coded or deployed without Jeff's explicit approval
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Do not write code, create Pylon workflows, agents, datastores, connectors or
  connections, or deploy anything, until Jeff gives explicit approval. Planning sessions produce
  only updates to the spine Markdown files. Read-only exploration of Pylon (build guide,
  templates, connector operation lists) is allowed.
- Over: Prototyping while planning.
- Why: Operator instruction.
- Cost: None; the design can be validated by reading before anything is built.

### D-006: Solution architecture (hybrid: collector workflows, shared datastore, scoring, alerts)
- Date: 2026-11-02
- Type: Proposal, approved by operator ruling (Jeff Hirth, 2026-11-02)
- Status: Active (approved as proposed, no amendments). Approval covers the design only; D-005
  still applies, so nothing is built or deployed until Jeff separately approves building.
- Decision: Build the solution from these Pylon components (details and rationale in
  `NOTES.md` under "Pylon platform facts"):
  1. **Pylon datastore** as the system of record, with tables:
     - `clients`: one row per Entech customer, the crosswalk of IDs across systems (CWM company
       id, HubSpot company id, ScalePad client id, SmileBack company, AM name and email, agreement
       renewal date, MRR if available).
     - `signals`: one row per piece of evidence (client, source, signal type, date, severity,
       short excerpt or metric, link back to the source record). Written with upsert by source
       record key so reruns never duplicate.
     - `scores`: one row per client per scoring run (score, tier, top drivers, model version).
     - `alerts`: one row per alert raised (client, tier, reason, date, status), used to avoid
       re-alerting the same client for the same reason.
     - `outcomes`: AM feedback on alerts (real or false alarm) and actual churn events, used to
       calibrate the model over time.
  2. **One collector workflow (DAG) per source**, on a nightly schedule, each doing a one-time
     12-month backfill and then incremental pulls. Each reads through the Pylon connector node,
     computes hard numbers with deterministic steps (days late, counts, ages), uses an LLM or
     judge step only for text (ticket notes, meeting notes, email wording), and upserts rows into
     `signals`:
     - CWM collector: tickets and ticket notes, invoices (AR aging), opportunities, agreements
       and agreement additions (attachment rate), sales activities and schedule entries (QBR
       evidence), company notes.
     - HubSpot collector: meetings, calls, notes, tasks, deals, owners; contact frequency and
       tone per client.
     - ScalePad collector: Lifecycle Manager hardware age, warranty, end-of-life share.
     - SmileBack collector: CSAT and NPS responses, negative comments.
     - AM mailbox collector: customer-domain email threads, scored for tone and churn language.
  3. **Scoring workflow**, run after the collectors (daily or weekly): aggregates each client's
     12-month signals with recency weighting, computes deterministic features, then a judge step
     rates health (healthy, watch, at risk) and churn risk with its main drivers. Unsure calls go
     to a "review" tier instead of an alert. Starts from the Pylon template
     `client-health-churn-risk-score`.
  4. **Alerting**, inside the scoring workflow: when a client newly crosses into at risk, or its
     risk rises sharply, send a Teams message (or email) to the client's AM and an escalation
     list, with the drivers and evidence links. Deduplicated against `alerts`. Weekly digest to
     the CEO and leadership, highest risk first.
  5. **Real-time path**: a webhook-triggered workflow on CWM ticket updates, based on the Pylon
     template `unhappy-customer-detection-escalation`, so a furious ticket note alerts the same
     day instead of waiting for the nightly run.
  6. **Living Library dashboard page** (Pylon artifact step): portfolio view of every client's
     score, tier, trend and drivers, refreshed each scoring run.
  7. **Later phase: an agentic "churn analyst"** that leadership can ask questions in chat
     ("why is Acme at risk?"), with the datastore exposed to it through small read-only DAG
     tools, and a calibration loop that grades past predictions against real churn outcomes.
  - Launch in **shadow mode**: alerts go only to Jeff (or a named pilot group) and no writes are
    made to CWM or HubSpot, until the scores have been reviewed against known recent churners.
- Over:
  - (a) One large agentic automation holding every connector and investigating each client
    every run: simplest to stand up, but nondeterministic, hard to audit, expensive across
    12 months of data times every client, and weak at arithmetic such as AR aging.
  - (b) A single monolithic workflow pulling every source in one run: one failing source breaks
    the whole run, and it would hit the per-step time limits on a 12-month backfill.
- Why: Pylon's own guide routes fixed pipelines to workflows and states that the judge model
  cannot do arithmetic, compare dates or count, so numbers must be computed first. Separate
  collectors fail independently and can be added one source at a time. A shared `signals`
  table makes every score explainable, which the CEO needs to trust it, and gives the history
  needed to become predictive. Two strong Pylon templates already cover the scoring and the
  real-time sentiment shapes.
- Cost: More components to build and maintain than option (a) (about 7 workflows plus the
  datastore). Nightly cadence means non-ticket signals surface up to a day late.

### D-007: The solution runs in Entech's own Pylon tenant
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Every D-006 component (datastore, workflows, connections, alerts, Library page) lives
  in Entech's own Pylon tenant and runs on Entech's credentials.
- Over: Hosting it in Synthreo's tenant (customerId 1).
- Why: Operator ruling. Consistent with the data and credentials being Entech's.
- Cost: The Pylon MCP available to agents here is Synthreo's tenant, so nothing in Entech's tenant
  can be inspected or built from it directly. Building from Synthreo requires a delegated session
  with its constraints (see `NOTES.md`, "Tenant and delegation"). Still open: who at Entech is the
  execution owner, and whether Synthreo builds through a delegated session or an Entech user does
  (answered by D-008).

### D-008: An Entech user builds the solution in Entech's tenant
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: A named Entech user builds the D-006 components directly in Entech's Pylon tenant and
  connects Entech's systems there.
- Over: Synthreo building it through a delegated session.
- Why: Operator ruling.
- Cost: Agents working from this folder cannot create or test anything in Entech's tenant, so
  this project's output is the plan and build guidance that the Entech builder follows.
  Inferred: the Entech builder is also the natural execution owner, since they connect the
  systems. Not yet confirmed; the person is not yet named.

### D-009: Each AM connects their own Microsoft 365 mailbox
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Superseded by D-012
- Decision: The AM mailbox collector (D-006, item 2) is a company-shared workflow that each AM
  enrolls in with their own M365 connection, so each run reads only that AM's own mailbox.
- Over: One account granted Full Access to every AM mailbox as shared mailboxes.
- Why: Operator ruling. Narrower access: no single connection can read every AM's email.
- Cost: Every AM must connect and keep the connection healthy; coverage has gaps for AMs who do
  not enroll or whose connection expires. Unverified: whether an enrolled AM's run can write to
  the shared datastore (see `NOTES.md`, Microsoft 365). Entech's privacy sign-off on scanning AM
  email is still required before this collector is built.

### D-010: Live alert recipients: the client's AM, plus a weekly CEO digest
- Date: 2026-11-02
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Once live (after shadow mode), each churn alert goes to the client's AM only. The CEO
  and leadership get the weekly digest, highest risk first. No per-alert copy to the AM's manager.
- Over: Also copying the AM's manager on each alert.
- Why: Operator ruling. Matches the alerting design in D-006, item 4.
- Cost: An alert an AM ignores is only seen by leadership in the next weekly digest, up to a week
  later. Channel: email (D-013).

### D-011: Zach Johonnett builds the solution and is also the execution owner
- Date: 2026-11-23
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Zach Johonnett, Director of Partner Success at Entech, is the Entech user who builds
  the D-006 components in Entech's Pylon tenant, and he is also the execution owner: every
  connector the workflows run on is his own, and his consent covers those runs.
- Over: A separate builder and execution owner, or Synthreo building it through a delegated
  session (rejected in D-008).
- Why: Operator ruling. Closes the open half of D-008 and confirms its inference that the builder
  is the natural execution owner.
- Cost: Build and run rest on one person. If he leaves Entech or a connection of his expires,
  collectors stop and coverage has a gap until someone else reconnects. Entech's systems (CWM,
  HubSpot, ScalePad, SmileBack, M365, Teams) still have to be connected one by one under his
  account.

### D-012: No AM mailbox scanning; customer communication comes from HubSpot
- Date: 2026-11-23
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Drop the AM mailbox collector (D-006, item 2). Signals from customer communication are
  read from what is recorded in HubSpot, not by scanning account managers' email. Supersedes D-009.
  M365 stays only as a sending channel (Teams alerts), not as a source of email content.
- Over: Each AM enrolling their own M365 connection so a run could read that AM's mailbox (D-009).
- Why: Operator ruling: scanning every account manager's mailbox is an invasion of privacy and not
  proportionate to the signal it would add.
- Cost: Coverage now depends on what reaches HubSpot. Email an AM never logs, and sentiment that
  lives only in a mail thread, is invisible to the score. Two things are unverified: whether the
  Pylon HubSpot connector can read logged email at all (see `NOTES.md`, HubSpot gap: calls,
  meetings, notes and tasks are listed, email is not), and whether Entech's AMs log customer email
  in HubSpot today. If they do not, a capture step comes first.

### D-013: Alerts and the weekly digest go by email
- Date: 2026-11-23
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Churn alerts go to the client's AM by email, and the weekly CEO digest goes by email
  as well. Fills the channel gap left open in D-010.
- Over: Teams messages, or email for the AM alerts with a Teams post for the digest.
- Why: Operator ruling.
- Cost: An alert sits in an inbox, so an AM who ignores one is only caught by the next weekly
  digest. Two email sends need consent set to auto for the run-as user, and the sending mailbox
  is whichever account Zach's M365 connection holds.

### D-014: "Attachment rate" means upsell and cross-sell measured against MRR
- Date: 2026-11-23
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Attachment rate is upsell and cross-sell compared with a customer's monthly recurring
  revenue, not a count of services bought against the full catalog. Replaces the inferred
  definition in `NOTES.md`.
- Over: Counting how many services or products a customer buys out of the catalog, or the share
  of their devices or seats that Entech covers.
- Why: Operator ruling, Jeff's own reading of the CEO's phrase.
- Cost: The metric needs two clean numbers per customer, upsell and cross-sell revenue and MRR.
  MRR per customer is not yet confirmed as available from CWM, so the feature may start partial.
  A ratio also weighs differently in the score than a product count would.

### D-015: Success criteria for the detector
- Date: 2026-11-30
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: The detector is judged against six measures, all set or approved on 2026-11-30:
  1. Backtest recall: flags at least 70% of the customers who churned in the last 12 to 24 months,
     at least once inside the 90 days before they left.
  2. Lead time: median 90 days between the first at-risk alert and the cancellation or non-renewal.
     Set above the proposed 60.
  3. False alarms: at least 75% of the alerts an AM receives are rated worth knowing, measured by a
     blind review of 20 past alerts.
  4. Coverage: at least 95% of active customers scored on every run.
  5. Explainability: every at-risk score names its top three drivers, each traceable to a row in
     `signals`.
  6. Runtime: a full nightly run under 30 minutes, and the 12-month backfill completed overnight.
- Over: (a) recall at 80%, which would likely need more than CWM and delay the MVP; (b) leaving the
  thresholds unset until the backtest produced numbers, which makes "it works" an opinion.
- Why: Operator ruling on recall, lead time and coverage. False alarms, explainability and runtime
  approved as proposed. The three that decide whether this is real are recall, lead time and false
  alarms: recall without lead time is a postmortem, and noisy alerts get muted.
- Cost: 70% recall accepts missing roughly three churners in ten. A median lead time tolerates half
  the first alerts arriving later than 90 days.

### D-016: What counts as a churn in the backtest
- Date: 2026-11-30
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: A churn is a full departure: the customer leaves, or the agreement is cancelled or not
  renewed. A customer who left and came back still counts as a churn, dated the day they left. A
  partial downgrade, where the customer stays and spends less, does not count as a churn.
- Over: (a) excluding customers who returned, because they are active today; (b) counting any
  downgrade as a partial churn, or counting only downgrades above a set share.
- Why: Operator ruling. Counting the departure keeps the label set larger and dates it correctly.
  Excluding downgrades keeps the test set clean, since a small seat change is not a churn.
- Cost: Partial churn is invisible to the backtest, so a customer who is quietly shrinking can score
  healthy and nothing records that as a miss. Downgrades remain a usable signal; they are just not
  a label the score is graded against.

### D-017: Version control: private GitHub repository, OneDrive as a snapshot
- Date: 2026-11-30
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: The project folder becomes a git repository with a private GitHub remote at
  `Documents/GitHub/entech-churnrisk`. OneDrive keeps a snapshot copy rather than being the master.
  Closes open question 8.
- Over: OneDrive only, with no history beyond its own file versions.
- Why: Operator ruling. Line-level history and labeled changes from the first build, which matters
  because the spine is the only record of every ruling.
- Cost: Needs a GitHub connection where the push happens, and this session has none, so the
  repository has to be created with GitHub connected here or in a one-time setup on Jeff's Mac. Two
  copies of the same files can drift if the OneDrive copy is edited directly.

### D-018: Phase 2 approved: access and read-only data discovery
- Date: 2026-11-30
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Jeff approved starting Phase 2. Zach may connect Entech's systems in Entech's tenant and
  pull read-only samples to check data quality, working `PHASE2-KICKOFF.md` section 3 in order.
- Over: Waiting until every planning item closed before touching the tenant.
- Why: Operator ruling. The remaining unknowns (MRR per customer, whether the HubSpot connector can
  read logged email, the ToS property, ScalePad's operations, SmileBack's history) can only be
  answered from the real systems.
- Cost: D-005 still forbids building. No workflow is published, no datastore written and no alert
  sent, and Phase 3 needs its own separate approval.

### D-019: Per-customer MRR is the sum of MRR Billed across active agreements
- Date: 2026-12-07
- Type: Operator ruling (Zach Johonnett)
- Status: Active
- Decision: A customer's monthly recurring revenue is the sum of the MRR Billed figure across that
  customer's active agreements. Cancelled or inactive agreements contribute nothing. This is the
  number attachment rate (D-014) divides into.
- Over: Summing agreement `billAmount`, which on 2026-12-07 was shown to mix one-time retainers,
  contract-year amounts and time-and-materials agreements sitting at zero.
- Why: Operator ruling. `billAmount` is not a recurring figure, so a ratio built on it would be
  meaningless.
- Cost: Depends on MRR Billed being readable through the connector. As of 2026-12-07 it is not among
  the custom fields on a company record or on either agreement sampled (agreement captions seen:
  Age, Auto Increase, Computer Installs, Legacy Agr?, Initial Contract Term). Its home still has to
  be confirmed. If it is a report column rather than a stored field, the connector cannot read it
  and MRR has to come from agreement additions instead.

### D-020: MRR is read from the latest agreement invoice, not from agreement additions
- Date: 2026-12-07
- Type: Operator ruling (Zach Johonnett) plus confirmed data
- Status: Active. Amends the calculation in D-019, which keeps its rule that only active agreements
  count.
- Decision: A customer's MRR is taken from the product lines of the most recent closed agreement
  invoice per agreement, summed across that customer's active agreements.
- Over: summing each agreement's additions and extended prices, which was the D-019 method.
- Why: On 2026-12-07 the additions behind one managed services agreement summed to 16,390.50 while
  its December invoice billed 19,088.94. The invoice carries two products that are not additions at
  all, a data protection fee of 2,453.06 and workstation backup of 158.00, plus one extra
  workstation from a true-up at 99.00. Zach's own instruction: read the invoice products.
- Cost: Depends on a closed invoice existing for each agreement each month, so a customer whose
  latest invoice is open or missing has no MRR until it closes. Line totals can still differ from
  the invoice total by a small amount: one invoice's lines summed to 19,100.56 against a stated
  19,088.94, so the collector needs a tolerance rather than an equality check.

### D-021: The ToS-view signal is dropped from the detector
- Date: 2026-12-07
- Type: Operator ruling (Jeff Hirth)
- Status: Active. Closes the ToS follow-up left open under D-012.
- Decision: No ToS-view signal is used. It is not one of the scored signals, and no capture step is
  built for it in Phase 2 or Phase 3.
- Over: Adding a form or page-view property to HubSpot to capture the view, or holding the build
  until the existing property could be located.
- Why: On 2026-12-07 the property definitions were read on the live HubSpot connection for both
  objects. Companies carry 436 properties and contacts 651, and a search of names and labels for
  tos, terms, terms of service and t&c matches none of them. The stamp Jeff described on 2026-11-23
  does not exist in the tenant, so there is nothing to read. Operator ruling: drop it rather than
  build capture for it.
- Cost: One of the eight signals in D-006 is gone. The remaining signals have to carry the model, and
  the backtest in D-015 decides whether they do. If customers do open the ToS link, capturing that
  is a separate project.

### D-022: A cancellation counts as churn only when nothing live is left
- Date: 2026-12-11
- Type: Operator ruling (Jeff Hirth), applying D-016
- Status: Active
- Decision: A customer counts as churned only when the cancellation leaves no live agreement standing.
  Cancelling one agreement while the customer keeps others is not churn, whatever the reason: a
  replacement or a signed renewal, or a service they no longer need after a change in their business.
- Over: Treating every cancelled agreement as a churn event, which gave 150 cancellations across 78
  companies against the 46 companies that actually left.
- Why: Operator ruling on 2026-12-11. Jeff named Canterbury School, Royal Auction Group and Caymas
  Terrace as customers who signed a renewal and are still with Entech, and confirmed that single
  agreement cancellations are often a business-need change rather than a departure. The data agrees:
  each of those three had a replacement agreement start within days of its cancellation.
- Cost: The backtest set is 46 companies rather than 78, a smaller sample to prove recall against, and
  each of the 46 still needs an eyeball pass before it is final.

### D-023: The 48 departed companies are the backtest set
- Date: 2026-12-14
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: The 48 companies on `entech_departed_customers.xlsx`, those whose cancellations since
  2024-12-10 left nothing live standing, are confirmed as churned clients. They are the backtest set
  for the D-015 recall measure.
- Over: Holding the list back for a further review pass.
- Why: Jeff reviewed the list on 2026-12-14 and confirmed every company on it is a churned client. The
  pull behind it is a plain CWM fact, not a judgement: each company's last agreement was cancelled on
  the date shown and no live agreement remained.
- Cost: The set is 48 companies over roughly 19 months, so the recall measure rests on a small sample.
  Any name that turns out wrong should be struck and the count corrected rather than quietly kept.

### D-024: Phase 3 approved, ConnectWise only, shadow mode
- Date: 2026-12-14
- Type: Operator ruling (Jeff Hirth)
- Status: Active
- Decision: Phase 3 is approved. It builds one CWM collector with a 12-month backfill, five datastore
  tables, a deterministic score, and a weekly digest to Jeff. Scope is ConnectWise only, in shadow
  mode: scores are computed and visible to Jeff, nothing is written back to CWM, no customer is
  contacted, and no alert goes to an account manager.
- Over: Waiting for the SmileBack, ScalePad and Microsoft 365 connections before building anything.
  They feed later collectors and are not on this build's critical path.
- Why: The first build reads CWM alone, which is connected, and whose MRR method is settled (D-020);
  the backtest set of 48 confirmed departures is in hand (D-023). Operator approval 2026-12-14.
- Cost: The detector stays unproven until the backtest runs, and the weekly digest is the only part
  that leaves the tenant. HubSpot, ScalePad and SmileBack signals are absent from the first scores, so
  recall has a ceiling until those collectors arrive.

### D-025: Joining a customer to HubSpot when two records carry one CWM id
- Date: 2026-12-14
- Type: Design ruling (agent, drafted for operator sign-off)
- Status: Proposed. The collector's join depends on it, so Jeff or Zach should confirm or reverse it
  before the HubSpot collector is built.
- Decision: A customer joins to HubSpot on its CWM id alone, exactly as stored, with archived records
  excluded. Where one HubSpot company carries the id, that is the match. Where several do and exactly
  one proves it is the customer, by a domain equal to the CWM website host or a name equal after
  normalizing case, punctuation and legal suffixes, that one is the match and the others are listed as
  mis-keyed. Where several carry it and more than one proves it, the customer exists twice in HubSpot:
  all of them are read, their activity is attributed to the one customer, and the pair is queued for a
  merge. Where none proves it, there is no join: the client is marked ambiguous, scores on ConnectWise
  alone, and its candidate records are listed for a human. Every client row carries `match_status`
  (matched, ambiguous or missing), a HubSpot id only when matched, and candidate ids when ambiguous.
  No branch takes the newest record, and no branch matches on names alone.
- Over: Taking the most recently modified record, the rule first proposed in `NOTES.md` on 2026-12-14,
  and fuzzy name matching.
- Why: Twelve of the 542 matched active customers have a CWM id carried by more than one HubSpot
  company, and the records are usually different organizations. CWM id 36034 (Avast Business (V)) is
  carried by Alzheimer's Germ Quest, Paper Airplanes and The CREST Network, so newest-modified would
  attach whichever was touched last in HubSpot to a customer that is none of them. Nine of the twelve
  resolve on a domain or name tie-breaker; Depend-O-Drain and Silver Rock Enterprises are one customer
  twice; Avast Business (V) cannot be joined at all.
- Cost: HubSpot signals reach 541 of the 1,541 active customers rather than 542, and 1,000 score on
  ConnectWise alone. Two merges and one cleared id in HubSpot would recover the gap.
