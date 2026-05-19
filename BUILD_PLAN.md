# Reauthorization Workflow — Build Plan

**Status:** Plan approved · ready to build
**Target launch:** June 1, 2026
**Source requirements:** `Reauthorization Workflow Overview.docx` (Kara, Horizons ABA)
**Source discussion:** `call_recording.txt` (May 8, 2025 automations catch-up)

---

## Table of Contents

1. [Why we're building this](#1-why-were-building-this)
2. [End-to-end story — what one BCBA experiences](#2-end-to-end-story--what-one-bcba-experiences)
3. [The review team loop](#3-the-review-team-loop)
4. [Maryland Medicaid branch](#4-maryland-medicaid-branch)
5. [Monday board foundation](#5-monday-board-foundation)
6. [SuperForms](#6-superforms)
7. [Make.com scenario architecture](#7-makecom-scenario-architecture)
8. [The "Discharged" halt](#8-the-discharged-halt)
9. [Cleanup that ships alongside](#9-cleanup-that-ships-alongside)
10. [Verification](#10-verification)
11. [Sequencing](#11-sequencing)
12. [Outstanding question for Kara](#12-outstanding-question-for-kara)
13. [Appendix — Monday column reference](#13-appendix--monday-column-reference)

---

## 1. Why we're building this

Insurance pays for ABA therapy only while an **active authorization** exists. To extend the auth, the BCBA has to:

1. **Observe and reassess** the kiddo (in-person for some payers).
2. **Write a progress report** documenting outcomes and the new treatment hours requested.
3. **Submit that report to insurance** — and insurance reviews/pends/approves on their own timeline.

Today the only reminder fires at **45 days** before expiry. That's not enough runway because:

- The internal review team needs **24–72 hours** to give feedback.
- The BCBA needs **24–48 hours** to make edits.
- Insurance wants the submission **at least 30 days** before expiry, and often *pends* (sends back questions), eating more days.
- If the auth expires before approval, services rendered after that date can't be billed → Horizons either eats the cost or has to pause therapy mid-stream.

Kara flagged this on the May 8 call as **top of the list / compliance issue**, with a hard launch target of **June 1**.

### The timeline, working backwards from expiry

```
Expiry  → -30 days  : insurance submission deadline
              ↑
        + 7 days  → Day 37 : draft due to review team
              ↑
        + 9 days  → Day 46 : observation must be DONE by here
              ↑
       +14 days  → Day 60 : observation must be SCHEDULED by here
              ↑
        + 7 days  → Day 67 : WORKFLOW STARTS — first email to BCBA
```

Every gate has a reminder + an escalation. Miss the gate, the next message ratchets up the pressure and eventually loops in `care@horizonsaba.com` so a human jumps in.

---

## 2. End-to-end story — what one BCBA experiences

Imagine BCBA "Janae" has a client whose auth expires **August 1**.

### Day 67 — May 26

- Janae gets an email titled *"Reauthorization Timeline & Observation/Reassessment Scheduling for [HIPAA Name]"*.
- Email contains:
  - The full timeline (observation must be done between **June 2 and June 16**; report due **June 25**; insurance deadline **July 2**).
  - A link to **schedule the observation** (SuperForm A).
  - A link to her **personalized progress-report template** (Google Doc, already on the Monday item as `PR Link`).
- Behind the scenes: Make sets `Progress Report Status = Initial Document Created` and (if `PR Link` is empty) fires the existing "Send New Progress Report" generation flow to populate it.
- **If client is Maryland Medicaid:** Janae *also* gets a parallel MD-specific email reminding her observation must be in-person.

### Day 67 → Day 60 — May 26 → June 2

- Janae clicks the SuperForm link, picks June 10 as the observation date, submits.
- The form writes `June 10` to the `Observation/Reassessment Date` column and sets `Progress Report Status = Reassessment Scheduled`.
- That **suppresses the Day 60 reminder** — Make checks status before sending.

### If Janae doesn't schedule by Day 60 — June 2

- She gets a reminder email (**CC: `care@`** so the care team starts watching).
- MD-Medicaid variant fires again if applicable.

### June 11 — 1 day after observation date

- Janae gets a Yes/No SuperForm: *"Did the observation actually happen?"*
- **Yes** → status → `Reassessment Completed`; she gets a "good — now the report is due June 25" reminder.
- **No** → status stays put; she gets an email asking her to reschedule (CC: `care@`).

### Day 46 — June 16

- If status still isn't `Reassessment Completed`, she gets an urgent "window closing" email.

### Day 44 — June 18 — one week before report due

- Friendly nudge: *"PR draft due in one week."*

### Day 38 — June 24

- If status isn't yet `Sent for Review`: *"PR draft due to review team tomorrow."* (CC: `care@`)

### Day 37 — June 25 @ 1 PM EST

- Still not `Sent for Review`: *"PR draft due today."* (CC: `care@`)

### Day 36 — June 26 @ 9 AM

- Still not submitted: **escalation email to `care@` + `authorizations@`** — care team takes over and calls Janae directly.

### When Janae uploads the report

- Someone (Janae or Chris) flips status to `Sent for Review` — the review team loop kicks in.

---

## 3. The review team loop

Three reviewers in priority order: **Reece** (default) → **Madeline** (backup) → **Jill** (last resort). The `Clinical Reviewer` column on the Clients board stores who actually owns it; Chris updates it if Reece reassigns.

| Trigger | Action |
|---|---|
| `Progress Report Status → Sent for Review` | Email `clinicalreview@` with case details. If `Clinical Reviewer` is unset, scenario sets it to **Reece**. |
| 24h later (Day 2) | Reminder to reviewer. |
| 48h later (Day 3) | Escalation (CC `care@`) — "what's the holdup?" |
| `Status → Feedback Sent to BCBA` | Email BCBA with edits requested + `PR Link`. Review-team follow-ups **stop**. |
| `Status → Resubmitted with Edits-Review` | Email review team for final approval. Day-2/Day-3 cycle does **not** restart. |
| `Status → Approval Requested` or `Approved by Review Team` | All follow-up loops stop. Report goes to insurance. |

---

## 4. Maryland Medicaid branch

Maryland Medicaid is the strictest payer on this dimension:

- Observation for reauth must be **in-person** (no remote/telehealth).
- If the assigned BCBA can't do in-person, Horizons has to **pair them with an in-person BCBA** to complete the observation — hence the existing `InPerson BCBA` column on the board.
- Submissions without a compliant in-person observation can be **denied**.

At **Day 67 and Day 60**, MD-Medicaid clients get an **extra, parallel email** spelling this out and asking the BCBA to either confirm in-person capability or flag they need an in-person BCBA partner.

**Detection logic:**

```
State == "MD"  AND  Insurance Category ∈ {Medicaid, Both}
```

Both columns already exist — no new fields. "Both" matters because some clients have Medicaid as secondary; if Medicaid is anywhere on the policy, the in-person rule applies.

---

## 5. Monday board foundation

**Board:** Clients · ID `7504609679` · workspace "CRM" (`8239011`)

### Already on the board (verified via API)

| Doc says... | Reality on the board | Column ID |
|---|---|---|
| Auth Expiration Date | `Auth Expiration Date` (date) | `date_mkqj490y` |
| HIPAA Name | `HIPAA` (text) | `text_mkr4g7ne` |
| Supervising BCBA + email | `Supervising BCBA`, `Supervising BCBA Email`, `Supervising BCBA First Name` | `dup__of_assessing_bcba__1`, `email_mkpey7qx`, `text_mkpfr117` |
| ReAuth BCBA + email | `ReAuth BCBA`, `ReAuth BCBA Email`, `ReAuth BCBA First Name` | `board_relation_mm2c3mth`, `lookup_mm2cjme`, `lookup_mm2cs3eg` |
| InPerson BCBA (MD handoff) | `InPerson BCBA` | `board_relation_mm08fmyj` |
| State | `State` (status; `MD`=label `105`) | `label_15__1` |
| Insurance Category | `Insurance Category` (status; `Medicaid`=`105`, `Both`=`0`, `Commercial`=`3`) | `label_18__1` |
| Personalized PR Link | `PR Link` (populated by existing "Send New Progress Report" flow) | `link_mkz68hyd` |
| Treatment Plan link | `TP Link` | `link_mkz5gdz4` |
| Draft / Final PR links | `Draft PR Link`, `Final PR Link` | `link_mkrsnn9n`, `link_mkrsxg0h` |
| Clinical Reviewer | `Clinical Reviewer` (status; `Reece`=1, `Madeline`=0, `Jill`=2) | `color_mm35gj0t` |
| PR Draft file | `Progress Report Draft` | `file_mkrscfq0` |
| Final PR file | `Final Progress Report` | `file_mkrs93r0` |
| Progress Report Status (the spinal column) | All 13 doc-required statuses already configured | `color_mkxewa5w` |

### Progress Report Status — the workflow's spinal column

`color_mkxewa5w`. All statuses we need already exist:

| Label | Index | Role |
|---|---|---|
| `Initial Document Created` | 4 | Set at Day 67 |
| `Reassessment Scheduled` | 10 | Set when BCBA submits the date form |
| `Reassessment Completed` | 11 | Set on "Yes" from completion form |
| `Sent for Review` | 0 | BCBA uploaded draft, review begins |
| `Feedback Sent to BCBA` | 3 | Reviewer sent edits back |
| `Resubmitted with Edits-Review` | 12 | BCBA resubmitted after edits |
| `Approval Requested` | 2 | Reviewer ready to ship to insurance |
| `Approved by Review Team` | 8 | Terminal happy path |
| `Discharged` | 13 | **Terminal halt** — every scenario skips |
| `PR Signed`, `Sent DRAFT to Parent`, `Waiting for Final Signatures`, `Waiting for BCBA Signature` | 1, 6, 7, 9 | Existing parent/signature flow — unchanged |

**Naming note:** Doc uses "Observation Scheduled / Completed". Board uses "Reassessment Scheduled / Completed". Same gate. **Keep the existing labels.** Email copy uses "Observation/Reassessment" (matches the doc's own wording).

### Needs to be created (six columns)

| Column | Type | Formula / source |
|---|---|---|
| `67 days until auth expires` | date (formula) | `Auth Expiration Date − 67` |
| `60 days until auth expires` | date (formula) | `Auth Expiration Date − 60` |
| `46 days until auth expires` | date (formula) | `Auth Expiration Date − 46` |
| `37 days until auth expires` | date (formula) | `Auth Expiration Date − 37` |
| `30 days until auth expires` | date (formula) | `Auth Expiration Date − 30` |
| `Observation/Reassessment Date` | date | Populated by SuperForm A |

Why formula columns instead of computing offsets in Make at runtime: lets the daily scheduler do a simple one-shot `today == column` comparison per row.

---

## 6. SuperForms

Two new SuperForms, both cloned from existing initial-auth equivalents:

### Form A — Observation/Reassessment Date Confirmation

- **Sent as:** link in the Day 67 email (and reused in Day 60 reminder, "No" branch reschedule email, Day 46 urgent email).
- **Pre-filled with:** HIPAA name, BCBA email (URL parameters).
- **BCBA action:** pick observation date + time.
- **On submit:** webhook → Make scenario →
  - writes the date to `Observation/Reassessment Date`,
  - sets `Progress Report Status = Reassessment Scheduled`.
- **Pattern reuses:** initial-auth "Confirm Assessment Date" form that writes to `Assessment Date` (`date6__1`).

### Form B — Observation Completion Yes/No

- **Sent:** 1 day after the date stored in `Observation/Reassessment Date`.
- **BCBA action:** Yes or No.
- **Yes branch:** webhook → set status `Reassessment Completed` → fire confirmation + PR timeline email.
- **No branch:** webhook → fire reschedule email with Form A's link (CC `care@`). If BCBA fills in a rescheduled date directly in Form B, that overwrites `Observation/Reassessment Date` and the +1-day cycle restarts.
- **Pattern reuses:** existing `Post Assess. Survey` button (`button_mkpeehvb`) + link column (`link_mkpeq8s5`).

---

## 7. Make.com scenario architecture

Three trigger paradigms in this build.

### A. The daily heartbeat (one scenario, runs once a day)

Runs ~7 AM EST every day. Steps:

1. Query Clients board for items where `Progress Report Status != Discharged`.
2. For each item, check: does `today` equal any of these columns?
   - `67 days until auth expires`
   - `60 days until auth expires`
   - `46 days until auth expires`
   - `Observation/Reassessment Date + 1`
   - `Observation/Reassessment Date + 14`
   - `37 days until auth expires − 7` (Day 44 nudge)
   - `38 days until auth expires` — Day 38 reminder
3. Route through a switch:

| Match | Action |
|---|---|
| Day 67 | Set status → `Initial Document Created`; fire PR-link gen if empty; send BCBA email; if MD-Medicaid, fire MD email |
| Day 60 | If status ≠ `Reassessment Scheduled`: send reminder (CC care@); MD variant if applicable |
| Day 46 | If status ≠ `Reassessment Completed`: urgent email (CC care@) |
| Observation Date +1 | Send Yes/No form |
| Observation Date +14 | PR follow-up check-in |
| Day 44 | PR draft reminder |
| Day 38 | If status ≠ `Sent for Review`: "due tomorrow" (CC care@) |

Why one scenario instead of many: cuts Make ops cost, keeps the `Discharged` check in one place.

### B. Time-of-day scheduled scenarios

Two scenarios that need specific times, not just "today":

| Scenario | Time | Condition |
|---|---|---|
| Day 37 "due today" | 1:00 PM EST | If status ≠ `Sent for Review` |
| Day 36 escalation | 9:00 AM EST | If status ≠ `Sent for Review` — email to care@ + authorizations@ |

### C. Status-change webhooks (review team loop)

Monday → Make webhook fires when `Progress Report Status` changes. Single scenario inspects the new value and routes:

- `Sent for Review` → email review team + default Reviewer to Reece
- `Feedback Sent to BCBA` → email BCBA with `PR Link`
- `Resubmitted with Edits-Review` → email review team for final approval

Plus two **delayed** triggers chained off the `Sent for Review` transition:
- After 24h → Day 2 reminder
- After 48h → Day 3 escalation
- Both **re-check status at fire time** — if it's moved past `Sent for Review`, abort.

### D. The new daily digest

Standalone scenario, runs once daily (time **TBD pending Kara's answer**):

1. Query Clients board.
2. Filter to items where `Progress Report Status` ∈ {`Sent for Review`, `Feedback Sent to BCBA`, `Resubmitted with Edits-Review`, `Approval Requested`} (reauth).
3. Also pull items where `Treatment Plan Status` = `TP In Review` (initial auths).
4. Format as a table: HIPAA Name · BCBA · Type (Reauth/Initial) · Reviewer.
5. Send to `clinicalreview@`, CC `authorizations@` + `care@`.

---

## 8. The "Discharged" halt

Decision locked: **filter at trigger time only**. Every scenario starts with:

```
IF Progress Report Status == "Discharged"  → skip, log, exit
```

Why not actively cancel in-flight follow-ups (like a Yes/No form already scheduled for tomorrow): Make doesn't have great "cancel pending job" primitives, and the simple check at fire time covers 95% of cases.

**Known edge case:** an already-sent email to a now-discharged client cannot be un-sent. If this becomes a problem, we'd add a one-time "this client has been discharged, please ignore" auto-reply. v1: don't worry about it.

---

## 9. Cleanup that ships alongside

### a) Kill the old 45-day reminder

There's an existing Make scenario (or Monday automation) sending an "auth expires in 45 days" email. If we don't disable it, BCBAs get two streams of reminders and the new workflow loses credibility on day one. Audit existing scenarios → identify → disable as part of launch.

### b) Update the existing "Sent for Review" email template

Current template doesn't mention the 24–72h review SLA or the 24–48h edit SLA. Kara wants these baked in so review team and BCBAs see consistent expectations.

### c) HIPAA name stale-merge fix

On the May 8 call, Kara/Mika flagged emails going out with the wrong child's HIPAA name (e.g., *"Young's treatment plan is ready"* when "Young" was the parent's last name from when the lead was first created). Root cause: HIPAA name is computed at lead creation and never refreshed when the actual client name is corrected.

Jay committed to a tiny scenario that re-derives `HIPAA` whenever the client `Name` changes. This isn't reauth-specific but **every reauth email merges `HIPAA`** — so stale names would undermine the workflow's credibility on day one. Worth shipping alongside this launch.

---

## 10. Verification

Create 3–4 test clients with synthetic auth dates to walk every trigger path:

| Test client | `Auth Expiration Date` | Other setup | What we verify |
|---|---|---|---|
| A | Today + 67d | Standard | Day 67 email fires; status flips to `Initial Document Created`; `PR Link` populates |
| B (MD Medicaid) | Today + 67d | State=MD, Insurance Category=Medicaid | MD email fires **in addition to** the standard Day 67 email |
| C | Today + 38d | Status still `Initial Document Created` | Day 38 escalation fires (status check works) |
| D | Today + 67d | `Progress Report Status = Discharged` | **No** emails fire on any trigger |

Plus manual SuperForm submissions to confirm the date-write + status-flip + downstream-email chain works end-to-end.

Cross-check `care@` CC behavior: present only on overdue / at-risk gates (Day 60 reminder, Day 46 urgent, No-branch reschedule, Day 38/37/36) — **not** on routine Day 67 / observation-scheduled emails.

---

## 11. Sequencing

1. **Ask Kara** the digest timing question — async, doesn't block anything else.
2. **Add the six new Monday columns** (5 date formulas + observation date). Reversible, no automations attached yet, so harmless to live users.
3. **Build the two SuperForms** by cloning initial-auth equivalents. Test in isolation against test clients.
4. **Build the daily-heartbeat Make scenario** with all gate triggers. Run against test clients in "dry run" mode first (log what would send, don't actually send).
5. **Build the review-team loop scenarios** (mostly extending existing TP scenarios).
6. **Build the daily digest scenario** once Kara confirms timing.
7. **Update the existing "Sent for Review" template** + **kill the old 45-day reminder** — these have to happen *at the same time* as launch, not before, or the team loses notifications mid-flight.
8. **Soft launch** with 2–3 real clients in the next reauth window, monitor for a week, then full launch by **June 1**.

---

## 12. Outstanding question for Kara

**What time should the daily review-team digest send?**
- Option 1: 8 AM EST (aligns with the Day 36 9 AM escalation cadence — reviewers see their queue before any escalation lands)
- Option 2: Match the existing recruiting daily digest cadence so the team has one consistent rhythm
- Bonus: confirm recipients list is correct (`clinicalreview@`, CC `authorizations@` + `care@`)

---

## 13. Appendix — Monday column reference

**Workspace:** CRM · `8239011`
**Clients board:** `7504609679`
**Authorizations board:** `7504609523`
**Sub-items board:** `7611300737` (Clients) · `7504610419` (Authorizations)

### Columns referenced in this workflow

| Title | Type | ID | Used for |
|---|---|---|---|
| Auth Expiration Date | date | `date_mkqj490y` | Anchor date for all "N days until expiry" formulas |
| HIPAA | text | `text_mkr4g7ne` | Merged into every email subject + body |
| Progress Report Status | status | `color_mkxewa5w` | Spinal column — every scenario reads and/or writes |
| Re-Auth Status | status | `color_mkrsftyk` | High-level dashboard status (separate from PR Status) |
| Treatment Plan Status | status | `color_mkw2tk8z` | Drives `TP In Review` row in daily digest |
| State | status | `label_15__1` | Half of MD-Medicaid branch (MD = label 105) |
| Insurance Category | status | `label_18__1` | Other half (Medicaid=105, Both=0) |
| Supervising BCBA | board_relation | `dup__of_assessing_bcba__1` | Default email recipient |
| Supervising BCBA Email | email | `email_mkpey7qx` | To: field |
| Supervising BCBA First Name | text | `text_mkpfr117` | Email greeting |
| ReAuth BCBA | board_relation | `board_relation_mm2c3mth` | Overrides Supervising BCBA if set |
| ReAuth BCBA Email | mirror | `lookup_mm2cjme` | To: field override |
| ReAuth BCBA First Name | mirror | `lookup_mm2cs3eg` | Greeting override |
| InPerson BCBA | board_relation | `board_relation_mm08fmyj` | MD-Medicaid handoff target |
| Clinical Reviewer | status | `color_mm35gj0t` | Reece=1 / Madeline=0 / Jill=2 |
| PR Link | link | `link_mkz68hyd` | Personalized progress-report Google Doc |
| TP Link | link | `link_mkz5gdz4` | Personalized treatment plan |
| Draft PR Link | link | `link_mkrsnn9n` | Draft upload URL |
| Final PR Link | link | `link_mkrsxg0h` | Final upload URL |
| Progress Report Draft | file | `file_mkrscfq0` | BCBA-uploaded draft |
| Final Progress Report | file | `file_mkrs93r0` | Final version submitted to insurance |
| Send New Progress Report | button | `button_mm0fvn8y` | Existing button that generates `PR Link` |
| Post Assess. Survey | button | `button_mkpeehvb` | Existing initial-auth pattern Form B clones |
| Post Assess. Survey Link | link | `link_mkpeq8s5` | Existing initial-auth pattern |
| Assessment Date | date | `date6__1` | Existing initial-auth pattern Form A clones |

### New columns to create

| Title | Type | Notes |
|---|---|---|
| 67 days until auth expires | date (formula) | `Auth Expiration Date − 67` |
| 60 days until auth expires | date (formula) | `Auth Expiration Date − 60` |
| 46 days until auth expires | date (formula) | `Auth Expiration Date − 46` |
| 37 days until auth expires | date (formula) | `Auth Expiration Date − 37` |
| 30 days until auth expires | date (formula) | `Auth Expiration Date − 30` |
| Observation/Reassessment Date | date | Populated by SuperForm A |
