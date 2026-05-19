# Make.com Architecture — Reauthorization Workflow

**Companion to:** `BUILD_PLAN.md`
**Goal:** Define the actual Make.com scenarios, module flows, and inter-scenario contracts.

---

## Table of Contents

1. [Architectural shape — why 5 scenarios, not 1](#1-architectural-shape--why-5-scenarios-not-1)
2. [Shared resources](#2-shared-resources)
3. [Scenario 1 — Reauth Daily Heartbeat](#3-scenario-1--reauth-daily-heartbeat)
4. [Scenario 2 — Day 37 @ 1 PM Reminder](#4-scenario-2--day-37--1-pm-reminder)
5. [Scenario 3 — Day 36 @ 9 AM Escalation](#5-scenario-3--day-36--9-am-escalation)
6. [Scenario 4 — Status Change Handler (webhook)](#6-scenario-4--status-change-handler-webhook)
7. [Scenario 5 — Review Team Daily Digest](#7-scenario-5--review-team-daily-digest)
8. [Cross-cutting concerns](#8-cross-cutting-concerns)
9. [Updated Monday columns required](#9-updated-monday-columns-required)
10. [Open implementation questions](#10-open-implementation-questions)

---

## 1. Architectural shape — why 5 scenarios, not 1

Your instinct ("one scenario with a decision tree") is right for **80% of the workflow** — the daily date-based gates collapse into a single Heartbeat scenario with a Router. But three things force splitting:

| Force | Why it can't live in the Heartbeat |
|---|---|
| Day 37 fires at **1 PM EST**, Day 36 at **9 AM EST** | Make's Schedule trigger runs at *one* time per scenario. |
| Status changes need **instant** reaction (e.g., set `Sent for Review Date` the moment status flips) | Webhook trigger, not schedule. |
| Daily digest needs its own time + its own recipient list | Just cleaner to separate from operational nudges. |

### High-level scenario map

```
                            ┌──────────────────────────────────────┐
                            │  Monday Clients board (7504609679)   │
                            └─────────────────┬────────────────────┘
                                              │
            ┌─────────────────┬───────────────┼───────────────┬─────────────────┐
            ▼                 ▼               ▼               ▼                 ▼
    ┌──────────────┐  ┌──────────────┐  ┌──────────┐  ┌──────────────┐  ┌──────────────┐
    │  Scenario 1  │  │  Scenario 2  │  │ Scen. 3  │  │  Scenario 4  │  │  Scenario 5  │
    │   Heartbeat  │  │  Day 37 1PM  │  │ Day 36 9 │  │ Status Hook  │  │ Daily Digest │
    │   7 AM EST   │  │              │  │  AM EST  │  │   (webhook)  │  │   TBD EST    │
    └──────────────┘  └──────────────┘  └──────────┘  └──────────────┘  └──────────────┘
            │                 │               │               │                 │
            └─────────────────┴───────────────┴───────────────┴─────────────────┘
                                              │
                                              ▼
                                   ┌──────────────────────┐
                                   │  Gmail (authorizat-  │
                                   │  ions@horizonsaba)   │
                                   └──────────────────────┘
```

---

## 2. Shared resources

These are configured once and referenced by every scenario.

### Make connections

- **Monday.com connection** — uses the API token from `authorizations_dashboard/.env`
- **Gmail connection** — authenticated as `authorizations@horizonsaba.com` (the send-from address)

### Make data store (recommended) — `reauth_audit_log`

A data store to dedupe notifications. Each row:
```
key:       <item_id>__<gate_name>__<YYYY-MM-DD>
created:   timestamp
sent_to:   email
subject:   string
```

Before any send module: check if key exists → if yes, skip. After send: write the row. This protects against re-runs and accidental double-sends.

*(Alternative: a `Last [Gate] Sent` text column per gate on the Clients board. Less data-store overhead but pollutes the board with 9 new columns.)*

### Email template library

Store every email template as either:
- a Google Doc per template (link-stored in a separate config sheet), or
- inlined into each Email module (simpler, harder to update centrally).

Recommend: **Google Sheet with one row per template** (`template_key`, `subject`, `body_html`). Heartbeat reads the row at runtime via Google Sheets module. Updates take effect immediately, no scenario republish needed.

---

## 3. Scenario 1 — Reauth Daily Heartbeat

**Trigger:** Schedule — every day at **7:00 AM EST**
**Purpose:** All date-based gates that fire at the same time of day.

### Flow diagram

```mermaid
flowchart TD
    Start([Schedule: Daily 7 AM EST]) --> Search[Monday: Search Items<br/>Clients board 7504609679<br/>WHERE Progress Report Status ≠ Discharged<br/>AND Auth Expiration Date is set]
    Search --> Iter[Iterator: each item]
    Iter --> Router{Router}

    Router -->|Day 67<br/>today = 67d col| D67_status[Update: PR Status = Initial Document Created]
    D67_status --> D67_prlink{PR Link empty?}
    D67_prlink -->|Yes| D67_btn[Trigger 'Send New Progress Report' button]
    D67_prlink -->|No| D67_email
    D67_btn --> D67_wait[Sleep 30s — let PR Link populate]
    D67_wait --> D67_email[Gmail: Day 67 BCBA email]
    D67_email --> D67_md{State=MD AND<br/>Ins Category ∈ Medicaid,Both?}
    D67_md -->|Yes| D67_md_email[Gmail: MD in-person observation email]
    D67_md -->|No| Done1([end])
    D67_md_email --> Done1

    Router -->|Day 60<br/>today = 60d col<br/>AND status ≠ Reassessment Scheduled| D60_email[Gmail: Day 60 reminder<br/>CC: care@]
    D60_email --> D60_md{MD-Medicaid?}
    D60_md -->|Yes| D60_md_email[Gmail: MD Day 60 reminder]
    D60_md -->|No| Done2([end])

    Router -->|Day 46<br/>today = 46d col<br/>AND status ≠ Reassessment Completed| D46[Gmail: Day 46 urgent<br/>CC: care@]

    Router -->|Day 44<br/>today = 44d col| D44[Gmail: PR draft reminder]

    Router -->|Day 38<br/>today = 38d col<br/>AND status ≠ Sent for Review| D38[Gmail: due tomorrow<br/>CC: care@]

    Router -->|Observation+1<br/>today = Obs Date + 1| Obs1[Gmail: Yes/No completion form]

    Router -->|Observation+14<br/>today = Obs Date + 14| Obs14[Gmail: PR follow-up nudge]

    Router -->|SfR+1<br/>today = Sent for Review Date + 1<br/>AND status = Sent for Review| SfR1[Gmail: Day 2 review reminder<br/>to clinicalreview@]

    Router -->|SfR+2<br/>today = Sent for Review Date + 2<br/>AND status = Sent for Review| SfR2[Gmail: Day 3 escalation<br/>to clinicalreview@<br/>CC: care@]
```

### Module-by-module breakdown

| # | Module | Type | Config |
|---|---|---|---|
| 1 | **Schedule** | Trigger | `0 7 * * *` (7am daily, timezone America/New_York) |
| 2 | **Monday: Search Items by Column Value** | Action | Board: `7504609679`. Filter: `Progress Report Status` (`color_mkxewa5w`) ≠ index 13 (Discharged) AND `Auth Expiration Date` is not empty. Limit: 500. |
| 3 | **Iterator** | Tool | Input: items array from #2 |
| 4 | **Router** | Tool | 9 routes (see below) |

#### Router routes (each route starts with a Filter)

##### Route 1 — Day 67
- **Filter:** `today` = `{{67_days_until_auth_expires}}`
- **Modules:**
  1. *Data store: Get record* `key = {item_id}__day67__{today}` → if exists, exit (dedupe)
  2. *Monday: Change column value* — `Progress Report Status` → `Initial Document Created` (index 4)
  3. *Router (mini)*: branch A if `PR Link` empty, branch B if populated
     - Branch A: *Monday: Click Button* `Send New Progress Report` (`button_mm0fvn8y`) → *Sleep 30s* → re-fetch item to get fresh `PR Link`
     - Branch B: skip to email
  4. *Google Sheets: Get row* → template `day_67_bcba`
  5. *Gmail: Send email* — To: `Supervising BCBA Email` (or `ReAuth BCBA Email` if set), Subject + body from template, merge fields: `HIPAA`, dates, `PR Link`, observation form link
  6. *Router (MD check)*: if `State` (label 15 = "MD") AND `Insurance Category` ∈ {Medicaid=105, Both=0}:
     - *Google Sheets: Get row* → template `day_67_md_medicaid`
     - *Gmail: Send email* — same recipient, MD-specific copy
  7. *Data store: Add record* `key = {item_id}__day67__{today}`

##### Route 2 — Day 60
- **Filter:** `today` = `{{60_days_until_auth_expires}}` AND `Progress Report Status` ≠ `Reassessment Scheduled` (10)
- **Modules:**
  1. Dedupe check
  2. *Gmail: Send email* (template `day_60_reminder`) — CC: `care@horizonsaba.com`
  3. MD-Medicaid sub-branch → MD Day 60 template
  4. Write dedupe record

##### Route 3 — Day 46
- **Filter:** `today` = `{{46_days_until_auth_expires}}` AND `Progress Report Status` ≠ `Reassessment Completed` (11)
- **Modules:** dedupe → Gmail (template `day_46_urgent`, CC care@) → dedupe write

##### Route 4 — Day 44
- **Filter:** `today` = `{{44_days_until_auth_expires}}`
- **Modules:** dedupe → Gmail (template `day_44_pr_reminder`) → dedupe write

##### Route 5 — Day 38
- **Filter:** `today` = `{{38_days_until_auth_expires}}` AND `Progress Report Status` ≠ `Sent for Review` (0)
- **Modules:** dedupe → Gmail (template `day_38_due_tomorrow`, CC care@) → dedupe write

##### Route 6 — Observation +1
- **Filter:** `today` = `{{Observation/Reassessment Date}} + 1 day`
- **Modules:** dedupe → Gmail (template `obs_yesno_form`) with Form B link → dedupe write

##### Route 7 — Observation +14
- **Filter:** `today` = `{{Observation/Reassessment Date}} + 14 days`
- **Modules:** dedupe → Gmail (template `obs_followup_2wk`) → dedupe write

##### Route 8 — Sent for Review + 1
- **Filter:** `today` = `{{Sent for Review Date}} + 1 day` AND `Progress Report Status` = `Sent for Review` (0)
- **Modules:** dedupe → Gmail to `clinicalreview@` (template `sfr_day2_reminder`) → dedupe write

##### Route 9 — Sent for Review + 2
- **Filter:** `today` = `{{Sent for Review Date}} + 2 days` AND `Progress Report Status` = `Sent for Review` (0)
- **Modules:** dedupe → Gmail to `clinicalreview@` (template `sfr_day3_escalation`, CC care@) → dedupe write

### Estimated operations per run

Assuming ~50 active clients on the board:
- Search Items: 1 op (or paginated, ~2)
- Iterator: 50 ops × 1
- Router: 50 ops × 1
- For each item that matches a route (avg ~3 items/day across all routes): ~5 ops per match
- Email sends: ~3/day
- **Total: ~155–200 ops/day** — well within free-tier budget

---

## 4. Scenario 2 — Day 37 @ 1 PM Reminder

**Trigger:** Schedule — every day at **1:00 PM EST**
**Purpose:** "PR draft due today" (single time-specific reminder)

```mermaid
flowchart TD
    A([Schedule: 1 PM EST]) --> B[Monday: Search<br/>today = 37d col<br/>AND status ≠ Sent for Review<br/>AND status ≠ Discharged]
    B --> C[Iterator]
    C --> D[Data store dedupe check<br/>key: item_id__day37__today]
    D --> E[Gmail: 'due today' email<br/>CC: care@]
    E --> F[Data store write]
```

**Modules:** 5 total. ~5 ops/day.

---

## 5. Scenario 3 — Day 36 @ 9 AM Escalation

**Trigger:** Schedule — every day at **9:00 AM EST**
**Purpose:** Escalation to care + auth teams when draft never landed

```mermaid
flowchart TD
    A([Schedule: 9 AM EST]) --> B[Monday: Search<br/>today = 36d col<br/>AND status ≠ Sent for Review<br/>AND status ≠ Discharged]
    B --> C[Iterator]
    C --> D[Data store dedupe check]
    D --> E[Gmail: escalation email<br/>To: care@<br/>CC: authorizations@]
    E --> F[Data store write]
```

**Modules:** 5 total. ~5 ops/day. *(Note: needs a `36 days until auth expires` formula column.)*

---

## 6. Scenario 4 — Status Change Handler (webhook)

**Trigger:** Custom webhook fired by Monday automation
**Purpose:** Instant reaction to `Progress Report Status` transitions

### Setup — Monday side

Create a Monday automation on the Clients board:
> **When** column `Progress Report Status` (`color_mkxewa5w`) **changes**, **then** send `POST` to `<Make webhook URL>` with item_id + new status

### Flow diagram

```mermaid
flowchart TD
    Hook([Webhook: Monday status change]) --> Get[Monday: Get Item<br/>by item_id]
    Get --> Router{Router on<br/>new status}

    Router -->|Sent for Review| SfR_date[Monday: Set<br/>Sent for Review Date = today]
    SfR_date --> SfR_rev{Clinical Reviewer<br/>empty?}
    SfR_rev -->|Yes| SfR_set[Monday: Set<br/>Clinical Reviewer = Reece]
    SfR_rev -->|No| SfR_email
    SfR_set --> SfR_email[Gmail: New PR Submitted<br/>To: clinicalreview@<br/>CC: authorizations@]

    Router -->|Feedback Sent to BCBA| FB[Gmail: Feedback email<br/>To: Supervising BCBA<br/>CC: authorizations@<br/>Body includes PR Link]

    Router -->|Resubmitted with Edits-Review| Resub[Gmail: Resubmission notice<br/>To: clinicalreview@<br/>CC: authorizations@]

    Router -->|Approval Requested OR<br/>Approved by Review Team| NoOp([No-op — natural exit])

    Router -->|Discharged| Halt([No-op — Heartbeat handles skip])

    Router -->|Reassessment Scheduled| ObsDate{Observation Date set?}
    ObsDate -->|No| Warn[Gmail: alert to Chris/care@<br/>status set without date]
    ObsDate -->|Yes| ObsDone([end])
```

### Module-by-module breakdown

| # | Module | Config |
|---|---|---|
| 1 | **Custom Webhook** | URL → register in Monday automation |
| 2 | **Monday: Get Item** | Pull full row by item_id from webhook payload |
| 3 | **Router** | 5 branches (see diagram) |

#### Branch: Sent for Review
1. *Monday: Change column value* — `Sent for Review Date` (NEW column) = today
2. *Router*: if `Clinical Reviewer` is empty → set to Reece (index 1); else skip
3. *Gmail: Send email* — template `new_pr_submitted`, To `clinicalreview@`, CC `authorizations@`. Body addresses Reece (or current Reviewer) by name.

#### Branch: Feedback Sent to BCBA
1. *Gmail: Send email* — template `feedback_to_bcba`, To: Supervising BCBA (or ReAuth BCBA), CC `authorizations@`, body includes `PR Link`

#### Branch: Resubmitted with Edits-Review
1. *Gmail: Send email* — template `resubmitted_for_final`, To `clinicalreview@`, CC `authorizations@`

#### Branch: Approval Requested / Approved by Review Team
1. No-op (terminal happy paths; loops naturally stop because Heartbeat status filters exclude these from SfR+1, SfR+2)

#### Branch: Reassessment Scheduled
- Confirms the data integrity invariant. If status flipped to Reassessment Scheduled but `Observation/Reassessment Date` is empty, something's wrong (probably manual status change instead of via SuperForm A). Send an internal alert.

---

## 7. Scenario 5 — Review Team Daily Digest

**Trigger:** Schedule — every day at **TBD EST** *(pending Kara confirmation)*

```mermaid
flowchart TD
    A([Schedule: TBD EST]) --> B[Monday: Search<br/>Clients board<br/>Progress Report Status ∈<br/>Sent for Review, Feedback Sent to BCBA,<br/>Resubmitted with Edits-Review,<br/>Approval Requested]
    B --> C[Monday: Search<br/>Clients board<br/>Treatment Plan Status = TP In Review]
    C --> D[Array Aggregator<br/>Build rows with:<br/>HIPAA, BCBA, Type, Status, Reviewer]
    D --> E{Total rows > 0?}
    E -->|Yes| F[Gmail: Daily digest<br/>To: clinicalreview@<br/>CC: authorizations@, care@<br/>HTML table body]
    E -->|No| G[Skip — no email]
```

### Module-by-module breakdown

| # | Module | Config |
|---|---|---|
| 1 | Schedule | TBD time, daily |
| 2 | Monday: Search Items | Filter on `Progress Report Status` ∈ {0, 3, 12, 2} |
| 3 | Monday: Search Items | Filter on `Treatment Plan Status` = `TP In Review` *(need to confirm exact label index — appendix this once column inspected)* |
| 4 | Array Aggregator | Merge both arrays into one with `Type` field added (`Reauth` / `Initial`) |
| 5 | Filter | Only continue if array length > 0 |
| 6 | Gmail: Send email | Body uses an HTML table generated from the aggregated array. Subject: `Daily Review Queue — {{count}} cases ({{date}})` |

### Email body shape

```
HIPAA Name      BCBA           Type          Status                         Reviewer
─────────────────────────────────────────────────────────────────────────────────────
J. M.           Janae Lewis    Reauth        Sent for Review               Reece
K. L.           David Chen     Reauth        Feedback Sent to BCBA         Reece
M. P.           Sarah Adams    Initial Auth  TP In Review                  Madeline
...
```

---

## 8. Cross-cutting concerns

### Dedupe / idempotency
**Decision:** use a Make data store (`reauth_audit_log`) keyed by `{item_id}__{gate}__{YYYY-MM-DD}`. Every email-sending route checks → sends → writes the key. Re-runs on the same day become no-ops.

### PR Link generation timing
**Decision:** Heartbeat checks if `PR Link` is empty at Day 67. If empty, fire the existing `Send New Progress Report` button, *sleep 30s*, re-fetch the item, then send the email. If `PR Link` still empty after 30s, send the email with a placeholder text and log a warning.

**Better long-term:** generate `PR Link` proactively at an earlier lifecycle stage (e.g., when a client enters active therapy), so Day 67 always has it ready.

### Unassigned BCBA fallback
If `Supervising BCBA Email` AND `ReAuth BCBA Email` are both empty: send the email to `care@horizonsaba.com` with subject prefixed `[NO BCBA ASSIGNED]` so the care team triages.

### Holidays / weekends
**v1 decision:** ignore. Emails fire on weekends and holidays. BCBAs see them when they're back. If Kara wants weekday-only later, add a Filter at the top of each route checking `formatDate(now, 'dddd')` not in `Saturday, Sunday`.

### Auth Expiration Date changing mid-flow
The day-count formula columns recalculate automatically. If insurance grants a 30-day extension on Day 50 of the workflow, the Day 46 gate just won't fire (it's already past) and Day 30 shifts to a new calendar date. Generally fine — no special handling needed.

### Auth Expiration Date in the past
Daily heartbeat will keep matching old expired records on the negative-day gates. Add a filter at the top: `Auth Expiration Date >= today` to exclude expired auths from processing.

### Email send-from authentication
`authorizations@horizonsaba.com` is the send-from for every scenario. Confirm the Gmail connection in Make is authenticated as that mailbox (not a personal account). All replies should land in `authorizations@`.

---

## 9. Updated Monday columns required

This expands on the `BUILD_PLAN.md` column list with new ones surfaced during architecture design.

### New formula date columns (auto-derived from Auth Expiration Date)

| Title | Days offset | Used by |
|---|---|---|
| `67 days until auth expires` | −67 | Heartbeat Day 67 route |
| `60 days until auth expires` | −60 | Heartbeat Day 60 route |
| `46 days until auth expires` | −46 | Heartbeat Day 46 route |
| `44 days until auth expires` | −44 | Heartbeat Day 44 route |
| `38 days until auth expires` | −38 | Heartbeat Day 38 route |
| `37 days until auth expires` | −37 | Scenario 2 (Day 37 1PM) |
| `36 days until auth expires` | −36 | Scenario 3 (Day 36 9AM) |
| `30 days until auth expires` | −30 | (Future use — insurance submission target, surfaced in some emails as a merge field) |

### New plain columns

| Title | Type | Set by |
|---|---|---|
| `Observation/Reassessment Date` | date | SuperForm A |
| `Sent for Review Date` | date | Scenario 4 (Status Change Handler) when status → `Sent for Review` |

**Total new columns: 10** (8 formulas + 2 plain).

### Optional: per-gate dedupe text columns

Instead of (or in addition to) the Make data store, you can store `Last Day 67 Sent`, `Last Day 60 Sent`, etc. as text columns. Trades data store complexity for board column count. **Recommend sticking with the data store.**

---

## 10. Open implementation questions

1. **Daily digest send time?** — Asking Kara. Suggested 8 AM EST.
2. **`TP In Review` label index on `Treatment Plan Status`?** — Need to inspect (current API check returned that column but didn't confirm the exact `TP In Review` label exists — it might be implied via another column like `Re-Auth Status` = `PR In Review`).
3. **Should "30 days until auth expires" trigger any automation?** — Currently it's just a merge field date in the Day 67 email. No active trigger. Confirm with Kara whether anything should fire at Day 30.
4. **Holiday-aware sending?** — v1 no. v2 candidate.
5. **What happens if observation is rescheduled via Form B's "No" branch?** — Does the new date overwrite `Observation/Reassessment Date`, restarting the +1 and +14 cycles? Recommend: **yes**, simpler mental model.
6. **What if `Auth Expiration Date` is set retroactively (e.g., a client gets added with an expiry already 50 days away)?** — Day 67 gate is past. Should the workflow skip them, or "catch up" by firing the most recent gate they passed? Recommend: **catch up to the latest gate they passed**, then resume normally. Add a one-time backfill route.
7. **Audit logging beyond dedupe?** — Should every email fire also write a row to a "communications log" subitem on the Monday item? Useful for Chris/care@ to see history at a glance. *(Adds complexity but valuable for compliance audits.)*
