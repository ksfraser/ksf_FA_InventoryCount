# UAT-IC-005-record-and-report-counted-data

@BABOK Related: UC-IC-005, BR-IC-005, FR-IC-005-001, FR-IC-005-002, FR-IC-004-002
Status: Draft — not executed
Module: ksf_FA_InventoryCount

## Use Cases

- `ksf_FA_InventoryCount/ProjectDcs/UC-IC-005-record-and-report-counted-data.md`

## Objective

Prove counted data is recorded, the counted quantity is written when an
over/under is applied, and the last-counted and overdue reports are correct.

## Preconditions

- Counts have been processed for several items at one or more locations.
- At least one item has never been counted.

## Test Cases

### TC1 — Last counted date report

- **Given** items with processed counts
- **When** the last-counted-date report is run
- **Then** each item/location shows its most recent count date

### TC2 — Items not counted in X days

- **Given** items counted at different times
- **When** the overdue report is run for X days
- **Then** exactly the items outside the window are listed

### TC3 — Counted quantity written on apply

- **Given** an over/under is about to be applied
- **When** it is applied
- **Then** the counted quantity for the item is recorded with the adjustment

### TC4 — Partial counts are additive

- **Given** a partial count of 4 followed by a second count of the same item
- **When** the counts are applied
- **Then** the recorded total reflects the additive policy, not an inclusive overwrite

### TC5 — Never counted

- **Given** an item with no count history
- **When** the reports are run
- **Then** the item is reported as never counted

## Traceability

- **Use Case(s):** UC-IC-005
- **Business Requirements:** BR-IC-005
- **Functional Requirements:** FR-IC-005-001, FR-IC-005-002, FR-IC-004-002

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-005-record-and-report-counted-data.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-005-record-and-report-counted-data.md`
**Children:** _none_
**Requirements tested:** BR-IC-005, FR-IC-005-001, FR-IC-005-002, FR-IC-004-002
