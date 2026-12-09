# UT-IC-005-001-001 — Overdue items report

@BABOK Related: UC-IC-005, FR-IC-005-001, BR-IC-005

**Module:** ksf_FA_InventoryCount

## Unit Test

- Implementation: `tests/Unit/CountHistoryReportServiceTest.php`
- Verifies: never-counted items reported as 'never'; items counted within
  the window excluded; stale items include days_since; empty stock = empty report.
  Also covers FR-IC-005-002 lastCountedDates coverage (UT-IC-005-002-001).

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-005-record-and-report-counted-data.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-005-record-and-report-counted-data.md`
**Children:** _none_
**Requirements tested:** BR-IC-005, FR-IC-005-001
