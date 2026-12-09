# UC-IC-001 — Perform a partial or full inventory count

Status: Draft — proposed
Scope : ksf_FA_InventoryCount
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-IC-001, FR-IC-001-001, FR-IC-001-002, FR-IC-001-003, FR-IC-001-004, FR-IC-001-005

## Use Case
Count a location by scanning or manual entry, resolve foreign/alternate codes, maintain count lines, review over/short, and apply the result through the configured HOLDING tank location.

## Actors
- **Primary:** Inventory counter (store staff) with the Inventory Count manage area

## Preconditions
1. The module is active and a HOLDING tank location is configured.
2. The counter is logged in with the manage security area.
3. A barcode scanner or manual SKU entry is available.

## Flow
1. Select the location and count date and start a count cart.
2. Scan an item; repeated scans of the same SKU accumulate on one line.
3. An unresolved or foreign/alternate code is resolved to a stock item (FR-IC-001-002).
4. Add, edit or delete count lines and quantities (FR-IC-001-003).
5. Review the over/short summary per item (FR-IC-001-004).
6. Process the count: each difference is transferred to or from the HOLDING tank (FR-IC-001-005).
7. Publish the adjusted items and record the last-count date and history.

## Alternative / Exception Flows
- A1 **Unknown code** — the line is flagged unresolved and counting continues.
- A2 **HOLDING tank unset/invalid** — processing is blocked with a clear error.
- A3 **Partial count** — only counted lines are adjusted; uncounted items are untouched.
- A4 **Matched item** — over and short are both zero, so no transfer is made.

## Acceptance
1. Repeated scans accumulate on one line.
2. Foreign/alternate codes resolve to a stock item.
3. Count lines can be added, edited and deleted.
4. The over/short summary classifies each item correctly.
5. Adjustments are booked through the HOLDING tank, never by direct core edit.
6. Adjusted items are published and last-count history is recorded.

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/BR-IC-001`
**Children:** _none_
**Requirements covered:** BR-IC-001, FR-IC-001-001, FR-IC-001-002, FR-IC-001-003, FR-IC-001-004, FR-IC-001-005
**Tests:** UAT-IC-001, UT-IC-001-001-001, UT-IC-001-001-002, UT-IC-001-002-001, UT-IC-001-003-001, UT-IC-001-003-002, UT-IC-001-003-003, UT-IC-001-004-001, UT-IC-001-004-002, UT-IC-001-004-003, UT-IC-001-004-004, UT-IC-001-005-001, UT-IC-001-005-002, UT-IC-001-005-003, UT-IC-001-005-004, UT-IC-001-005-005
**Supersedes:** `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-006-inventory-taking-module-recognize-foreign-codes.md`, `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-008-count-inventory-breq.md`, `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-011-have-holding-tank-for-over-under-breq.md`
