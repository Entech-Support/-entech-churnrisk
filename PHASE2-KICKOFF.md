# Entech Churn Risk Detector: What Has to Happen Next

Written 2026-11-30 for Jeff Hirth and Zach Johonnett. This is build guidance, not a build. Jeff
approved Phase 2 on 2026-11-30 (D-018), which covers connections and read-only sample pulls. D-005
still forbids building anything until Phase 3 gets its own approval.

## Where things stand

Phase 1 is closed. The architecture (D-006) was approved 2026-11-02; questions 2 to 7 were answered
on 2026-11-23 (D-011 to D-014); and the success criteria, the churn definition, version control and
the approval to start Phase 2 were all settled on 2026-11-30 (D-015 to D-018).

Nothing exists yet in any tenant. There is no datastore, no workflow, no connector and no
connection. That is deliberate, not a gap.

## 1. The two decisions that came before the tenant

### 1.1 Success criteria (set 2026-11-30)

All six were set or approved on 2026-11-30 and are recorded as D-015. They are what "the detector
works" means from here on.

- **Backtest recall:** flags at least 70% of the customers who actually churned in the last 12 to 24
  months, at least once inside the 90 days before they left.
- **Lead time:** median 90 days between the first at-risk alert and the cancellation or
  non-renewal, so an AM has time to act. Set 2026-11-30 above the proposed 60. 90 is the smallest
  step that matches the window the recall measure already uses; if 90 is still too late to save an
  account, raise it to 120.
- **False alarms:** at least 75% of the alerts an AM receives are rated worth knowing, so no more
  than one in four is noise. Measured after the backtest by having AMs blind-review 20 past alerts
  and mark each one worth knowing or noise.
- **Coverage:** at least 95% of active customers scored on every run, approved 2026-11-30. A
  customer that is never scored fails silently, which is worse than no detector.
- **Explainability:** every at-risk score names its top three drivers, and each driver traces back
  to a row in the signals table.
- **Runtime:** a full nightly run in under 30 minutes, and the one-time 12-month backfill completed
  overnight.

Recall, lead time and false alarms are the three that decide whether this is real. Recall without
lead time is a postmortem, and a generous lead time with noisy alerts gets muted by week three.

### 1.2 Version control (decided)

Decided 2026-11-30 (D-017): a private GitHub repository at `Documents/GitHub/entech-churnrisk`, with
OneDrive kept as a snapshot copy rather than the master. Do it before Zach writes the first workflow
definition, so the history exists from the first build.

Two practical notes. This session has no GitHub connection, so the repository gets created either
with GitHub connected to a session that can push, or in a one-time setup on Jeff's Mac. And if
anyone edits the OneDrive copy directly, the two copies can drift; the repository is the master.

## 2. The gate

D-005 is explicit: no code, no Pylon objects, no connections, no deploys until Jeff approves. Jeff
approved Phase 2 on 2026-11-30 (D-018). That approval covers connecting Entech's systems in Entech's
tenant and pulling read-only samples to check data quality.

It does not cover publishing workflows, scoring customers or sending anything. That is Phase 3 and
needs its own approval.

## 3. Zach's sequence, in order

Each step produces one recorded fact. Do them in this order: later steps depend on earlier ones, and
step 9 cannot start until step 3 has answered whether MRR exists.

1. Sign in to Entech's Pylon tenant with his own account. Confirm he can create workflows and
   datastores, or identify the administrator who can grant that. Record the tenant name and id, and
   whether he is owner or builder.
2. Connect ConnectWise Manage with his own API keys and security role. Read-only is enough at this
   stage. Record the security role the API member uses, so we know what it can and cannot see.
3. Pull a small sample from CWM: [5] customers, 12 months of tickets, notes, invoices, agreements
   and agreement additions, opportunities, sales activities, schedule entries and company notes.
   Record ticket and note volume per customer, whether AR aging fields populate, and the key
   question: does an agreement or addition give a clean MRR number per customer?
4. Connect HubSpot and answer one question, since the second is now closed: can the connector read
   logged email at all? Its operation list shows calls, meetings, notes and tasks, not email. The
   ToS question is settled, there is no such property (D-021).
5. Connect ScalePad. Its operations are invisible until it is connected, so this cannot be planned
   from here. Record the operation names it exposes, and whether hardware age, warranty and
   end-of-life share are among them.
6. SmileBack is not in the Pylon connector catalog, and ScalePad cannot stand in for it (checked
   2026-12-07). SmileBack now sits under ConnectWise and authenticates with a Client ID and Client
   Secret, exchanged for a token at the account's /api/token endpoint, so the credential is not a
   single API key. Two things Zach does now, with no code and no build: generate the Client ID and
   Secret in SmileBack's API settings, then use SmileBack's own Swagger page to run one dated call
   reaching back 12 months. That answers the history question inside Phase 2. Building the connector
   itself waits for Phase 3.
7. Connect Microsoft 365 for sending. Per D-013 both the AM alerts and the weekly digest go by
   email. Record which mailbox sends them: Zach's own, or a shared one such as
   [churn-alerts@entech-domain].
8. Build the client ID crosswalk for all active customers: CWM company id, HubSpot company id,
   ScalePad client id, SmileBack company, AM name and email, renewal date and MRR. Start with [20]
   customers, and record how many fail to match across all sources. Where this has got to on
   2026-12-14 is in `NOTES.md`: join on the HubSpot `cwm_id` property, never on names.
9. Pull the churned-customer list for the last 12 to 24 months. Done 2026-12-14 and confirmed by
   Jeff (D-023): 48 companies, 117 cancelled agreements, exits from 2025-05-08 to 2026-12-08. The
   test is D-022, a cancellation counts as churn only when nothing live is left standing, so a
   single cancelled agreement, a replacement or a signed renewal never counts. The list is
   `entech_departed_customers.xlsx` and is final as the backtest set.
10. Set consent to auto for the write operations once the automations exist and Zach has approved
    each one. Pylon defaults writes to ask, and unattended runs refuse ask with no human present.
    Record each operation approved, for his connection, on the run-as user the automation actually
    uses.

One correction to the roadmap: it lists six connections including Teams. D-013 chose email for every
alert, so no Teams connection is needed. Five connections: CWM, HubSpot, ScalePad, SmileBack and
Microsoft 365.

## 4. What Phase 2 has to answer

Six facts decide the design, and each has to come back as a recorded answer. Five are now closed and
one remains open:

- ANSWERED 2026-12-07: yes, MRR comes from the product lines of each active agreement's latest
  closed invoice, not from `billAmount` and not from additions (D-020). One customer reconciled at
  24,359.02 across three agreements.
- ANSWERED 2026-12-07: no. Searching the connector's operation names and descriptions for email
  returns nothing, so logged email cannot be read through it and D-012's fallback holds.
- CLOSED 2026-12-07: there is no ToS property. All 436 company and 651 contact properties were
  searched on the live connection and none matches ToS or terms, so Jeff dropped the signal (D-021).
- ANSWERED 2026-12-07: yes, ScalePad exposes hardware age and warranty. GET
  /app/v1/assets/hardware/dashboard returns, for one client or the whole account, age bands in
  completed years since purchase, assets due for replacement, and warranties expired or expiring,
  each with counts and the window it uses. It needs a paid Lifecycle Manager subscription, which
  Entech has to confirm, and age bands only exist where purchase dates are populated.
- PARTLY ANSWERED 2026-12-14: the route exists and works, but the depth is still unproven. SmileBack is
  not a connector here; it is reached through a published Pylon workflow, "Smileback reviews - token and
  list", which authenticated, pulled review rows and succeeded in 9.5 seconds when it ran on 2026-12-14
  at 13:36 Eastern. Each row carries id, agent, rating, status, ticket, comment, company, contact,
  rated_on and permalink, which is every field the signal needs. But the run returned exactly 100 rows
  from a single reviews call with no paging step, so it is one page and not 12 months, and all 100 rows
  carried rating 1, which may be a filter on the worst reviews rather than the whole book. Two things
  settle it: a dated call reaching back 12 months, and a second page. One design consequence is already
  clear, and it is not small: the review carries the customer as a name, never as a CWM id, so under
  D-025 these rows cannot be attached to a customer until Zach records an identifier on the review or
  Jeff agrees a mapping rule.
- ANSWERED 2026-11-30 (D-016), confirmed 2026-12-11 (D-022) and closed 2026-12-14 (D-023): a churn
  is a full departure, where nothing live is left standing. A single cancelled agreement does not
  count, whether the customer replaced the service or simply stopped needing it. The test yields 48
  companies since December 2024, all confirmed by Jeff, against 96 that cancelled something.

## 5. Who does what

- **Jeff:** approves Phase 2, sets the thresholds, rules on the churn definition, decides version
  control. No technical work.
- **Zach:** everything in section 3, inside Entech's tenant, on his own credentials. He is also the
  execution owner, so every connection the workflows run on is his (D-011).
- **Agents on this project:** maintain the spine, write the Phase 3 build guide from what Zach
  records, and review the data samples. They cannot reach Entech's tenant (D-007, D-008), so they
  cannot build or test anything there.

## 6. Phase 2 is done when

Five connections are live in Entech's tenant and each one has returned real sample data. The
crosswalk covers every active customer, or the unmatched ones are listed and explained.

The churned-customer list is in hand with an agreed definition. The six unknowns in section 4 are
answered and marked confirmed with evidence. Success criteria are approved and written into
`DECISIONS.md`. Version control is settled.

Phase 3 is approved 2026-12-14 (D-024): CWM only, shadow mode, no writes anywhere. The build guide is
section 8.

## 7. What Phase 3 looks like

Datastore tables for clients, signals, scores, alerts and outcomes. One CWM collector workflow on a
nightly schedule with a 12-month backfill, computing the numbers deterministically and using a judge
step only for text. A scoring workflow built from the Pylon template `client-health-churn-risk-score`.
A weekly digest to Jeff alone. Then a backtest against the known churners, tuning, and only after
that the HubSpot, SmileBack and ScalePad collectors, live alerts, the Library dashboard page, and
eventually the calibration loop that makes it genuinely predictive.

## 8. Phase 3 build guide (approved 2026-12-14)

Jeff approved Phase 3 on 2026-12-14 (D-024), scoped to ConnectWise only, in shadow mode, with no
writes anywhere. Zach builds it inside Entech's tenant. This section is what he builds, in what
order, and how we will know it worked.

### 8.1 In and out of scope

In: five datastore tables, one CWM collector on a nightly schedule with a 12-month backfill, one
deterministic score, a weekly email to Jeff, and a backtest against the 48 confirmed departures. Out:
any write to CWM, any contact with a customer, any alert to an account manager, and the HubSpot,
ScalePad and SmileBack collectors. Those arrive only after the backtest shows the thing actually
flags real churn.

### 8.2 The five tables

`clients`: one row per customer, keyed on the CWM company id, with name, identifier, account manager
and MRR. `signals`: one row per customer per signal per run, carrying its value, the date observed,
the source system, and a reference to the row it was computed from. `scores`: one row per customer
per run, with the score, the band, and the three drivers that produced it. `alerts`: one row per
customer flagged red or amber, with the date it was first flagged and its drivers. `outcomes`: one
row per customer that left, with the date and the CWM reference. Signals carries the evidence trail
the explainability criterion depends on, so a driver that cannot point at a signals row is not
allowed into a score.

### 8.3 The collector

It reads agreements of every status, the invoices behind each active agreement with their product
lines, tickets and their notes, and the company record. MRR follows D-020: the product lines of each
active agreement's latest closed invoice, summed per customer, with a tolerance against the stated
invoice total because one invoice's lines came to 19,100.56 against a stated 19,088.94. The signals
it computes per customer per run: MRR and its month-on-month change, ticket volume trend over 90
days, tickets left without a reply, time since the last invoice, time since the account manager's
last logged activity, agreement end date proximity, and aged balance if the AR fields populate once
AR aging is confirmed.

The backfill runs the same code path as the nightly schedule, one customer at a time, so the backtest
measures the workflow that will actually run and not a script written for the test.

### 8.4 The score, and what shadow mode means

The number is computed deterministically from the signals, so the same inputs always produce the same
score and any score can be explained a month later. A judge step is used only for text, turning note
and ticket language into a short label and citing the rows it read; it never touches the number.
Three bands, red, amber and green, with cut-offs set from the backtest rather than guessed. In shadow
mode the scores and bands are written to the tables and visible to Jeff alone. Nothing is emailed to
an account manager and nothing is written back to CWM.

### 8.5 The weekly digest

One email each Monday to Jeff, listing the customers that moved into red or amber that week with
their three drivers and the date each was first flagged. It is the only part of Phase 3 that leaves
the tenant, which is why it is built last, and it goes from Zach's own mailbox until Zach records the
shared one in step 7.

### 8.6 The backtest

Run the backfill over the 12 months ending 2026-12-08 for the 48 departed companies and for a control
group of customers who stayed. Then measure the three things D-015 set: recall, meaning the share of
the 48 flagged at least once inside the 90 days before they left, against a target of 70%; median
lead time from first flag to exit, against 90 days; and the number of alerts per account manager,
which decides whether anyone will read them. Then Jeff and one account manager blind-review 20 past
alerts and mark each worth knowing or noise, against the 75% false alarm criterion. Tune the cut-offs
once, rerun, and record the result in `DECISIONS.md` whether it passes or not.

### 8.7 Order of work

1. Create the five tables.
2. Build the collector and run it for one customer, checking the MRR by hand against that customer's
   invoice.
3. Run it across the 48 departed companies and 20 active ones.
4. Add the score and write the drivers.
5. Backtest and tune.
6. Build the digest last.

Each step ends with a number Zach records, so a failure shows up at the step that caused it rather
than at the end.

### 8.8 Phase 3 is done when

The nightly run scores at least 95% of active customers in under 30 minutes. The backtest meets the
recall and lead time targets, or falls short and the shortfall is written into `DECISIONS.md` with a
decision about what changes. And the digest arrives with Jeff on two consecutive Mondays, listing
real customers whose drivers can be traced back to a signals row.

### 8.9 The cwm_id duplicate rule

Twelve of the 542 matched active customers carry a CWM id that more than one HubSpot company also
carries, and the records are usually not the same company. CWM id 36034, Avast Business (V), is
carried by Alzheimer's Germ Quest, Paper Airplanes and The CREST Network, three unrelated
organizations. Taking the newest record, or the first one returned, would attach another company's
meetings and notes to the customer, and a detector fed the wrong company's activity is worse than one
with no HubSpot signal at all.

1. Match on the CWM id alone, exactly as stored, and drop any archived HubSpot record before matching.
   Never match on name or domain without the id.
2. One HubSpot company carries the id: that is the customer. Write matched, with its HubSpot id.
3. Several carry it and exactly one of them proves it is the customer, by a domain equal to the CWM
   website host or a name equal after normalizing case, punctuation and legal suffixes: join that one,
   write matched, and list the other records as mis-keyed so someone can clear the id in HubSpot.
4. Several carry it and more than one proves it is the customer, which means the same customer exists
   twice in HubSpot: read all of them, attribute their activity to the one customer, and queue the
   merge. Do not keep one and discard the rest, because that loses real notes and meetings.
5. Several carry it and none of them proves it: do not join. Write ambiguous, score that customer on
   ConnectWise alone, and list every candidate record with its CWM id for a human to settle.
6. Whatever the branch, the client row records match_status (matched, ambiguous or missing), a HubSpot
   id only when the branch is matched, and the candidate ids when it is ambiguous.

Run against the active book on 2026-12-14, the rule resolves nine of the twelve: one record is the
customer's and the others carry the id by mistake. Two, Depend-O-Drain and Silver Rock Enterprises, are
the same customer twice in HubSpot, so both records are read as one customer. One, Avast Business (V),
has three unrelated companies on its id and cannot be joined at all. HubSpot signals therefore reach
541 of the 1,541 active customers, and the other 1,000 score on ConnectWise alone until a record exists
or an id is repaired. Clearing those against HubSpot is ten minutes of work by hand and worth doing
before the HubSpot collector is built.

Two shortcuts are ruled out. Newest-modified wins is not a rule, because for CWM id 36034 the newest
record belongs to a different organization. And a fuzzy name match is not a rule, because HubSpot
already carries the CWM id, so matching on names adds risk and no coverage.

Recorded as D-025, status Proposed.

### 8.10 The five tables, exactly

Zach creates one datastore in Entech's tenant and five tables in it, named and typed as below. Pylon's
datalake types are used, so a column with no type given is text; a type of number carries decimals and
must not be integer, because MRR has cents. Create the datastore first, then the five tables, then read
each table's columns back before the collector is pointed at it. The names below are the contract: the
collector, the score and the digest all refer to these columns, so a rename later means editing three
places.

**clients**

| column | type | what it holds |
| --- | --- | --- |
| client_id | text | CWM company id, exactly as CWM stores it. The business key. |
| name | text | CWM company name. |
| status | text | CWM status name, for example 2. Active. |
| account_manager | text | AM name as it sits on the CWM company record. |
| am_email | text | AM email. Empty in shadow mode, used once alerts go live. |
| mrr | number | Latest monthly recurring revenue under D-020, two decimals. |
| mrr_as_of | datetime | The invoice date the MRR came from. |
| renewal_date | datetime | Earliest active agreement end date. Null when noEndingDateFlag is set. |
| updated_at | datetime | When this row was last written. |

**signals**

| column | type | what it holds |
| --- | --- | --- |
| signal_id | text | client_id, signal_key and run date joined by a pipe. The business key. |
| client_id | text | CWM company id. |
| run_id | text | The workflow execution id, so every row traces to one run. |
| signal_key | text | One of the signal names in 8.3, for example mrr_mom_pct. |
| value | number | The number. Null when the signal is text only. |
| value_text | text | A short label when the signal is text, for example a judge label. |
| observed_at | datetime | The date the signal describes, not the date of the run. |
| source | text | cwm today; hubspot, scalepad or smileback when those arrive. |
| source_ref | text | The CWM record the number came from, for example the invoice id. |

**scores**

| column | type | what it holds |
| --- | --- | --- |
| client_id | text | CWM company id, with run_id the business key. |
| run_id | text | The workflow execution id. |
| scored_at | datetime | When the score was computed. |
| score | number | The deterministic number, 0 to 100. |
| band | text | red, amber or green. |
| driver_1 | text | The strongest driver, in words. |
| driver_1_signal_id | text | The signals row driver 1 traces to. Repeat for driver_2 and driver_3. |
| model_version | text | The cut-off set and weights in force, so a score can be reproduced later. |

**alerts**

| column | type | what it holds |
| --- | --- | --- |
| client_id | text | CWM company id. The business key, one row per client. |
| band | text | red or amber, the band when it was first flagged. |
| first_flagged_at | datetime | The date it first entered red or amber. Written once, never overwritten. |
| first_flagged_run_id | text | The run that first flagged it, which the lead time measure needs. |
| drivers | json | The three drivers and their signal ids as they stood at the first flag. |
| status | text | open or closed, for the review loop in 8.6. |

**outcomes**

| column | type | what it holds |
| --- | --- | --- |
| client_id | text | CWM company id, with outcome_date the business key. |
| outcome | text | churned, stayed or unknown. |
| outcome_date | datetime | The cancellation date for a churn, from dateCancelled. |
| cwm_ref | text | The cancelled agreement ids behind the outcome. |
| source | text | cwm for a live departure, backtest for the 48. |

Every table is written with upsert on its business key, so a rerun over the same day corrects rows
instead of duplicating them, which is what makes the backfill and the nightly run share one code path.
Three rules go with the schema. A row is never deleted to correct it: outcomes keep every departure and
alerts keep their first date. A driver in scores that has no matching signals row is a defect, not a
rounding difference, because D-015 explainability rests on that link. And every id is text, never
integer, because a CWM id that ever loses a digit has to be visible as a string rather than silently
read as a different number.

### 8.11 The collector, read by read

Seven reads, in this order, each one a pass over the whole book rather than a loop of seven calls per
customer. Ticket, invoice and agreement volumes make a per-customer loop impossible inside the 30
minute budget: bulk reads in date windows, grouped by company id in code, and only the last two passes
go customer by customer. Every pass pages with a fixed pageSize, orders by id, and keeps reading until
a page comes back short, because the 100-row cap has already truncated one pull on this project.

1. Companies. cw_company_list_companies, status name Active or Active (Note), fields id, identifier,
   name, status/name, website, paged and ordered by id. This is the client set: the 1,541 active
   companies, and the same read run for the 48 departed when the backtest runs.
2. Agreements. cw_finance_list_agreements, all statuses in the backfill window and active only for a
   nightly run, fields id, name, company/id, agreementStatus, cancelledFlag, startDate, endDate,
   noEndingDateFlag, billAmount, billingCycle. Cancelled ones matter only so renewal_date and the
   backtest can see what was cancelled and when.
3. Invoices. cw_finance_list_invoices, date inside the last 12 months plus one month, fields id,
   company/id, agreement/id, date, dueDate, status/name, total, subtotal, balance. The latest closed
   invoice per agreement is the one that feeds MRR. Then cw_finance_get_invoice on those invoices only,
   to read the product lines D-020 needs. Confirm on the first customer that the product lines come
   back on that call before the pass is trusted.
4. Tickets. cw_service_list_tickets, dateEntered inside the last 24 months, fields id, company/id,
   dateEntered, closedDate, closedFlag, status/name, owner/identifier, summary. Bulk, grouped by
   company in code.
5. Ticket notes. cw_service_list_ticket_notes, only for tickets still open or closed inside the last 90
   days, fields text, dateCreated, member/id, ticket/id. This is the only text read, and it is the only
   thing a judge step sees.
6. Activities and company notes. cw_sales_list_activities and cw_company_list_company_notes,
   dateEntered inside the last 12 months, for the companies in the client set. This pass is customer by
   customer, so measure it on 20 customers before running the book: if it threatens the 30 minute
   budget, batch it by date instead.
7. Time entries. cw_time_list_time_entries for the same window, as the evidence for the account
   manager's last logged touch when activities are sparse. A customer with no time entries and no
   activities is a real signal, not a missing read.

| signal_key | formula | read it comes from | written as null when |
| --- | --- | --- | --- |
| mrr | Sum of extPrice on the product lines of each active agreement's latest closed invoice, two decimals, with a tolerance check against that invoice's subtotal | Read 3 | An active agreement has no closed invoice in the window |
| mrr_mom_pct | (this month's MRR minus last month's) divided by last month's, times 100 | Read 3 | Last month is zero or missing, so a percentage would divide by zero |
| ticket_volume_90d_trend | Tickets created in the last 90 days divided by tickets created in the 90 days before that, minus 1, times 100 | Read 4 | Both windows are zero, which is a quiet customer and not a trend |
| tickets_no_reply | Count of open tickets where the newest note is from the customer, or where there is no note at all and the ticket is more than 3 days old | Reads 4 and 5 | The note direction field does not exist on the connection, recorded in value_text |
| days_since_invoice | Run date minus the date of the most recent invoice of any status for that company | Read 3 | The company has no invoice at all in CWM |
| days_since_am_activity | Run date minus the latest dateEntered across the AM's activities, company notes and time entries for that company | Reads 6 and 7 | The AM cannot be identified, so there is nobody whose activity to measure |
| days_to_agreement_end | Earliest endDate among active agreements with noEndingDateFlag false, minus the run date | Read 2 | Every active agreement is open-ended |
| aged_balance | Sum of invoice balance where dueDate is more than 30 days before the run date | Read 3 | No invoice carries a balance, which is different from a balance of zero |

A signal that cannot be computed writes null and a short reason in value_text. It never writes zero,
because a zero is a fact about the customer and a null is a fact about the read, and the difference
decides whether the 95% coverage measure in D-015 is telling the truth. The same rule applies at the
end of a run: a customer whose read came back thin is written to scores with band unrated rather than
scored, so a gap shows up as a gap instead of a confident green. Section 8.12 sets that floor
precisely: a non-null MRR and at least five of the seven scored signals.

Two open items sit inside this pass and both are answered on the first customer, not by guessing. The
company record as the connector exposes it carries no account manager field: its fields are identifier,
name, status, address, territory, market, account number, default contact and site. So the AM is either
a custom field read through a custom field condition, or the ticket owner, and which one has to be
recorded before days_since_am_activity means anything. And CWM's own AR aging fields are still
unconfirmed, which is why aged_balance is derived from invoice balance and due date instead of read from
a report.

### 8.12 The score, and the cut-offs the backtest tunes

The score is a points index, not a fitted model. Forty-eight churners is far too small a set to train
on without overfitting, and a model nobody can read would break the explainability criterion on day
one. So each signal earns points when it crosses a threshold, a customer's score is those points as a
share of the points available, and the backtest moves the thresholds rather than inventing weights
from nothing. Every threshold below is a stated prior, which is exactly what a backtest is for: it
either supports it or shows where it was wrong, and the tuned set is recorded in DECISIONS.md with the
recall and lead time it produced.

| signal | one point | two points | three points |
| --- | --- | --- | --- |
| mrr_mom_pct | MRR down 5% or more | MRR down 15% or more | MRR down 30% or more, including down to zero |
| aged_balance | Owed 0.25 times monthly MRR or more | Owed 0.5 times monthly MRR or more | Owed a full month of MRR or more |
| days_since_invoice | 35 days or more | 60 days or more | 90 days or more |
| days_to_agreement_end | 120 days or fewer | 60 days or fewer | 30 days or fewer |
| ticket_volume_90d_trend | Change of 25% in either direction | Change of 50% in either direction | A collapse of 75% or more, which is silence |
| tickets_no_reply | 1 open ticket waiting on us | 3 or more | 5 or more |
| days_since_am_activity | 45 days or more | 90 days or more | 180 days or more |

MRR itself carries no points, and that is deliberate: it is the qualifier and the yardstick. A
customer with no MRR has nothing left to lose and is already gone, so it is not scored at all, and a
customer whose MRR is missing is unrated rather than green. Where MRR exists it sets the size-aware
thresholds for aged balance, because a 4,000 overdue means nothing to a customer paying 20,000 a month
and means everything to one paying 2,000. If MRR is present but a balance is not, the score simply
loses that signal and the available points shrink with it.

Seven signals carry points, twenty-one in all, and the score is points earned divided by twenty-one,
times one hundred. The denominator stays fixed instead of shrinking to the signals that were readable,
so missing evidence can never produce a confident red: a customer with only five of the seven readable
tops out at 71. There is a floor on evidence too. A customer needs a non-null MRR and at least five of
the seven scored signals to be scored at all, and anything less is written with band unrated, which is
the rule from 8.11 made precise.

The three drivers are the three signals that earned the most points, ties broken by money first in this
order: mrr_mom_pct, aged_balance, days_to_agreement_end, days_since_invoice, tickets_no_reply,
days_since_am_activity, ticket_volume_90d_trend. Each driver is written into scores with the signal_id
of the row it came from, so a driver that cannot point at a signals row is a defect rather than a
rounding difference. A customer scoring zero still has three drivers: they are the nearest misses,
which is what makes a green score reviewable rather than silent.

The bands start provisional and end tuned. Version v0 carries green below 25, amber from 25 to 44, and
red at 45 and above, and it exists only so the first backtest has something to measure. The tuned
version replaces those three numbers with the ones that meet recall at 70% inside 90 days while keeping
alerts per account manager low enough to be read, and the version string goes on every score row so a
score from last month can still be reproduced. An alert is raised when a customer enters red or amber,
or rises 15 points or more inside one band, and never twice in the same episode: alerts keeps
first_flagged_at and the customer has to sit in green for 30 days before a new episode can open. That
is what stops a wobbling customer from generating a weekly alert forever.

Two things the score is not, and both will be assumed by whoever reads it first. It is not a
probability: 60 does not mean a 60% chance of leaving, and nothing in the build supports that reading,
so the digest and any later dashboard say index rather than likelihood. And it is not a prediction
about the customer's intent, only about Entech's exposure: a customer whose tickets went quiet and
whose invoices stopped is at risk whether or not they are unhappy. The judge step's text labels are
recorded as a signals row with source cwm and key note_sentiment, and they earn no points in v0. They
earn points only after the backtest shows they add recall that the numbers missed, and that change is a
decision, not a tweak.
