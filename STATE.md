# STATE: where we are right now

Last updated: 2026-12-14

## Project

- Name: `entech-churnrisk`.
- Goal: an autonomous customer churn risk detector for Entech (Synthreo partner, MSP), running on
  Synthreo Pylon and alerting on potential churn as it finds it. Full charter in D-004.
- Location: `/Users/jyhirth/Documents/GitHub/entech-churnrisk`
- Git: local repository initialized 2026-12-14 (`07cb44b`), and the whole spine is pushed to the
  private repository `Entech-Support/-entech-churnrisk`, branch `main`. The repository name carries a
  stray leading hyphen; rename it to `entech-churnrisk` before anyone clones. The GitHub connection is
  a GitHub App installation and it answered 403 `Resource not accessible by integration` on repository
  creation, so the repository was created by hand and every file pushed through the connector.

## Hard constraint

Phase 2 was read-only discovery. **Phase 3 is approved 2026-12-14 (D-024): ConnectWise only, shadow
mode, no writes anywhere.** No contact with a customer, no alert to an account manager, nothing sent
except the weekly digest to Jeff.

## Current phase

Phase 3: build. Phase 2 is almost closed: four of the six facts are answered, the departures list is
final, and two facts remain (SmileBack history, the sending mailbox).

## Active task

Zach builds `PHASE2-KICKOFF.md` section 8 in Entech's tenant, in the order at 8.7.

## Next step

1. Rename the repository from `-entech-churnrisk` to `entech-churnrisk` before anyone clones (D-017
   is otherwise satisfied: the spine is in GitHub and it is the master).
2. SmileBack: the route is a working Pylon workflow, not a connector, and it has been read (NOTES,
   2026-12-14). It returns a single page of 100 reviews with every field the signal needs, so what is
   left is the depth: one dated call reaching back 12 months, and a second page. Separately, the review
   carries the customer as a name and D-025 refuses name-only matching, so an identifier or a mapping
   rule is needed before SmileBack rows can reach a score.
3. Record which mailbox sends the Monday digest: Zach's own, or a shared one.
4. Build in the order at section 8.7: the five tables, the collector checked by hand on one customer,
   then the 48 departed plus 20 active, then the score, then the backtest and tuning, digest last. The
   five tables are specified column by column in section 8.10, with Pylon types and business keys, so
   step 1 is create-as-written. Section 8.11 specifies the collector's seven reads and the eight signal
   formulas, so step 2 is build-as-written once two facts are confirmed on the first customer: where the
   account manager sits, and whether cw_finance_get_invoice returns product lines. Section 8.12 settles
   the score: seven scored signals, 21 points, a fixed denominator, provisional v0 bands that the
   backtest replaces.
5. Crosswalk and its duplicate rule are drafted: `entech_hubspot_crosswalk.xlsx` for the data, D-025
   and section 8.9 of `PHASE2-KICKOFF.md` for the rule. Join on `cwm_id`, never on names. 542 of 1,541
   active customers have a HubSpot record and 999 do not; 33 of the 48 departed have one. Applying the
   rule to the 153 duplicated ids leaves 541 joinable and one ambiguous (Avast Business (V)). D-025 is
   marked Proposed and waits on Jeff or Zach to confirm it.

## Blockers

None for planning or for the spine. For building: the solution runs in Entech's tenant (D-007), which
no agent here can reach (the Pylon MCP here is Synthreo's tenant, Jeff's own connections). Zach
Johonnett builds and runs it (D-008, D-011).

## Open questions (for the operator)

No open operator questions as of 2026-12-14.

The follow-ups that remain are Phase 2 discoveries for Zach, not operator decisions, and each gets
recorded in `NOTES.md` marked confirmed with evidence.

## Last session

2026-12-14 (session 7): Jeff approved Phase 3 (D-024) on a scope of ConnectWise only, shadow mode, no
writes anywhere, and the Phase 3 build guide was written as section 8 of `PHASE2-KICKOFF.md`. The
crosswalk was started against live systems and found that HubSpot's company object carries a `cwm_id`
property, so a CWM company joins to its HubSpot record on that number with no fuzzy matching; 33 of
the 48 departed companies have a HubSpot record and 15 do not, and CWM id 38279 is carried by two
different HubSpot records. The active CWM book was read at 1,541 companies.

Session 8 (2026-12-14): the active-book crosswalk was finished: 542 of 1,541 active customers carry
a `cwm_id` in HubSpot and 999 do not, and 153 cwm_id values are duplicated across HubSpot records.
`entech_hubspot_crosswalk.xlsx` holds the result. Session 7 wrote the Phase 3 build guide.

Session 6 (2026-12-14): the 48 departed companies were confirmed by Jeff as the backtest set (D-023),
and `entech_departed_customers.xlsx` was handed over with 48 companies and 117 cancelled agreements.
Session 5 (2026-12-07): MRR settled from invoices (D-020); HubSpot email ruled unreadable; ToS signal
dropped (D-021).

## Session log

Append one line per session: date, what was done, where it left off.

- 2026-11-02: Spine created. Next: project planning.
- 2026-11-02: Goal recorded, Pylon explored, architecture proposed (D-006). Next: Jeff reviews D-006.
- 2026-11-02: Jeff approved D-006 as proposed; status set to Active. Next: open questions 2 to 8.
- 2026-11-02: Jeff ruled it runs in Entech's own tenant (D-007). Next: execution owner and build route.
- 2026-11-02: Jeff ruled an Entech user builds it (D-008). Next: name that user; open questions 3 to 8.
- 2026-11-02: Builder not decided yet. Jeff ruled each AM connects their own M365 (D-009). Next: question 4 (HubSpot ToS).
- 2026-11-02: ToS tracking unknown. Jeff ruled alerts go to the AM plus a weekly CEO digest (D-010). Next: alert channel.
- 2026-11-23: Closed questions 2 to 7: builder and execution owner Zach Johonnett (D-011), no mailbox scanning (D-012), email alerts (D-013), attachment rate against MRR (D-014). Next: question 8 and success criteria.
- 2026-11-30: Phase 2 kickoff and build guidance written (`PHASE2-KICKOFF.md`). Next: Jeff sets the success thresholds, the churn definition, and approves Phase 2.
- 2026-12-07: MRR settled from invoices (D-020); HubSpot email ruled unreadable; ToS signal dropped (D-021). Next: ScalePad operations, then SmileBack history.
- 2026-12-14: 48 departures confirmed as the backtest set (D-023), spreadsheet handed over. Next: SmileBack history.
- 2026-12-14: Phase 3 approved, CWM only, shadow mode (D-024); build guide written as section 8. Crosswalk started: join on `cwm_id`, 33 of 48 departed matched. Next: create the repository, close SmileBack and the sending mailbox, then build section 8.7 step 1.
- 2026-12-14: Crosswalk finished for all 1,541 active customers (542 matched on `cwm_id`, 999 without a HubSpot record, 153 duplicate cwm_ids). Next: rename the repository, close SmileBack and the sending mailbox, then section 8.7 step 1.
- 2026-12-14: Duplicate rule drafted as D-025 and section 8.9; applied to the 12 active duplicates, 541 of 1,541 join to HubSpot and one stays ambiguous. Next: Jeff or Zach confirms D-025, then section 8.7 step 1.
- 2026-12-14: Sections 8.9 (the cwm_id duplicate rule, D-025) and 8.10 (the five tables, column by column with Pylon types) written. Next: Zach creates the tables from 8.10, then the collector on one customer.
- 2026-12-14: Section 8.11 written: seven bulk reads, eight signal formulas with their null conditions, and the unrated band for a thin read. Next: Zach creates the tables (8.10), then builds the collector (8.11) and checks MRR by hand on one customer.
- 2026-12-14: Section 8.12 written: the points index, its seven scored signals, the fixed denominator and the provisional v0 bands. Next: Jeff or Zach confirms D-025, then Zach creates the tables (8.10) and builds the collector (8.11). SmileBack is still open and blocked on access to the artifact.
- 2026-12-14: SmileBack found in this tenant as the workflow 'Smileback reviews - token and list'; its last run returned 100 reviews with company, rated_on, rating and comment, one page, no paging. Depth still unproven. Next: a dated 12-month call and a second page, plus a decision on the name-to-customer mapping.
