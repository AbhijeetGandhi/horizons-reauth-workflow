# Horizons ABA — Reauthorization Workflow

Architecture documentation for an automated reauthorization workflow built for Horizons ABA, an applied behavior analysis (ABA) therapy provider.

## Problem

Insurance authorizations for ABA therapy expire on fixed dates. To extend an auth, the supervising BCBA must complete an observation/reassessment, draft a progress report, route it through clinical review, and submit it to insurance — typically 30+ days before expiry.

The legacy process fired a single reminder at 45 days. BCBAs routinely missed the submission deadline, leaving the agency unable to bill insurance for therapy delivered during gap periods. This was both a compliance issue and a revenue leak.

## Solution

A Make.com-orchestrated workflow that auto-starts **67 days** before authorization expiry and drives a status-gated cadence of reminders, escalations, and review-team handoffs through to insurance submission.

Built on top of:
- **Monday.com** — system of record for clients, BCBAs, statuses, dates
- **Make.com** — orchestration (5 scenarios)
- **SuperForm** — BCBA-facing data capture (observation date confirmation + completion Yes/No)
- **Gmail (Google Workspace)** — outbound email

## Contents

| File | What it is |
|---|---|
| [`BUILD_PLAN.md`](./BUILD_PLAN.md) | End-to-end build plan: workflow story from a BCBA's perspective, Monday foundation, SuperForm contracts, cleanup work, verification approach. |
| [`MAKE_ARCHITECTURE.md`](./MAKE_ARCHITECTURE.md) | Make.com scenario design: 5 scenarios, module-by-module breakdowns, flow diagrams (Mermaid), cross-cutting concerns (dedupe, PR link timing, BCBA fallback, holidays). |
| [`Reauthorization Workflow Overview.docx`](./Reauthorization%20Workflow%20Overview.docx) | Original requirements doc authored by the Horizons ABA care team. Source of truth for email copy and trigger gates. |
| [`call_recording.txt`](./call_recording.txt) | Transcript of the May 8, 2025 automations catch-up call where the reauth workflow was scoped. Includes the rationale, urgency, and adjacent issues discussed (HIPAA name stale-merge, etc.). |

## Status

Plan approved · target launch **June 1, 2026**.

## Sequencing

1. Confirm daily digest send time with stakeholder.
2. Add the new Monday formula date columns + observation date column.
3. Build the two SuperForms (clone initial-auth equivalents).
4. Build the daily-heartbeat Make scenario in dry-run mode.
5. Build review-team loop scenarios.
6. Build daily digest scenario.
7. Update the existing "Sent for Review" template + kill the legacy 45-day reminder at launch.
8. Soft launch with 2–3 real clients, then full launch.
