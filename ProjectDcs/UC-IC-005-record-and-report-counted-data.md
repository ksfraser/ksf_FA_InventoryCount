# UC-IC-005 — Record and report counted data

Status: Draft — proposed
Scope : ksf_FA_InventoryCount
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-IC-005, FR-IC-005-001, FR-IC-005-002, FR-IC-004-002

## Use Case
Persist counted data, write the counted quantity when an over/under is applied, and report the last-counted date and items overdue for counting.

## Actors
- **Primary:** Inventory manager or accountant

## Preconditions
1. Counts have been performed and processed.

## Flow
1. Persist each scan/count and its history per item and location.
2. When an over/under is applied, write how many were counted for the item.
3. Report the last counted date per item/location.
4. Report items not counted within X days.
5. Apply the configured retention policy (keep the last count, or each count, per the BR question).

## Alternative / Exception Flows
- A1 **No count history** — the item is reported as never counted.
- A2 **Invalid X days** — validation rejects the report parameter.
- A3 **Partial counts** — counts are additive rather than inclusive.

## Acceptance
1. Counted data and history are persisted.
2. The counted quantity is written when an over/under is applied.
3. A last-counted-date report is available.
4. An overdue-items report honours X days.
5. Partial counts are additive.

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/BR-IC-005`
**Children:** _none_
**Requirements covered:** BR-IC-005, FR-IC-005-001, FR-IC-005-002, FR-IC-004-002
**Tests:** UAT-IC-005, UT-IC-005-001-001
**Supersedes:** `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-009-report-last-counted-date-breq.md`, `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-010-report-items-not-counted-in-x-days-breq.md`
