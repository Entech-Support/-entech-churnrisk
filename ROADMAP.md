# ROADMAP

What has been accomplished and what is still to do. Rationale lives in `DECISIONS.md`; link to a
decision by its ID (for example, D-001) instead of restating it here.

Status markers: `[ ]` to do, `[~]` in progress, `[x]` done (with date).

Phases 2 onward follow the architecture in D-006 (approved 2026-11-02). Nothing in Phase 2 or
later starts without Jeff's separate, explicit approval to build (D-005).

## Phase 0: Setup

- [x] 2026-11-02: Create the context spine (D-001, D-002, D-003)
- [~] 2026-11-30: Private GitHub remote decided (D-017); repository not created yet

## Phase 1: Planning

- [x] 2026-11-02: Record the project goal, data sources and CEO vision (D-004)
- [x] 2026-11-02: Explore Pylon read-only: build guide, templates, connector operations
  (findings in `NOTES.md`)
- [x] 2026-11-02: Propose the component architecture (D-006)
- [x] 2026-11-02: Jeff approved D-006 as proposed
- [x] 2026-11-30: Resolved the open questions in `STATE.md` (D-011 to D-017)
- [x] 2026-11-30: Success criteria approved (D-015)

## Phase 2: Access and data discovery (read-only)

- [x] 2026-11-30: Jeff approved starting Phase 2: connections and read-only samples only (D-018)
- [x] 2026-11-02: Tenant decided: Entech's own (D-007)
- [x] 2026-11-02: Build route decided: an Entech user builds it (D-008)
- [x] 2026-11-23: Builder named: Zach Johonnett, also the execution owner (D-011)
- [x] 2026-11-30: Write build guidance the Entech builder can follow: `PHASE2-KICKOFF.md` (per D-008)
- [ ] Get each connection made in that tenant: CWM, HubSpot, ScalePad, SmileBack, M365 (Teams
  dropped 2026-11-30: D-013 chose email for every alert)
- [ ] List ScalePad operations once connected; design the SmileBack connector
- [x] 2026-11-23: ToS view is captured as a property on the HubSpot record (confirmed, `NOTES.md`)
- [ ] Find the ToS property's name and values in Entech's HubSpot
- [x] 2026-11-02: AM mailbox access model decided: each AM connects their own M365 (D-009)
- [x] 2026-11-23: AM email scanning dropped for privacy; communication signals come from HubSpot
  (D-012, supersedes D-009)
- [x] 2026-11-23: AM customer email is auto-logged in HubSpot (confirmed, `NOTES.md`)
- [ ] Confirm the HubSpot connector can read logged email (D-012)
- [ ] Build the client ID crosswalk (CWM, HubSpot, ScalePad, SmileBack, AM)
- [~] Get the churned-customer list (available at Entech, confirmed 2026-11-23); what counts as a
  churn agreed (D-016)
- [ ] Pull a small read-only sample from each source to check data quality

## Phase 3: MVP on CWM only (shadow mode)

- [ ] Datastore tables: clients, signals, scores, alerts, outcomes
- [ ] CWM collector workflow with 12-month backfill
- [ ] Scoring workflow from template `client-health-churn-risk-score`
- [ ] Weekly digest to Jeff only
- [ ] Backtest against known churners; tune

## Phase 4: Add the other sources

- [ ] HubSpot collector
- [ ] SmileBack collector
- [ ] ScalePad collector
- [ ] Logged-email reading in the HubSpot collector (replaces the AM mailbox collector per D-012)

## Phase 5: Go live

- [ ] Real-time CWM ticket sentiment workflow (template `unhappy-customer-detection-escalation`)
- [ ] AM alerts by email (recipients per D-010, channel per D-013), with deduplication
- [ ] Living Library dashboard page
- [ ] Weekly CEO digest by email (D-013)
- [ ] Consent set for any writes, with approval

## Phase 6: Get predictive

- [ ] Capture AM feedback and churn outcomes in `outcomes`
- [ ] Calibration loop grading past scores against outcomes
- [ ] Agentic churn analyst that leadership can question in chat

## Done (archive)

Completed items stay checked in their phase above. Move a whole phase here once it is finished.
