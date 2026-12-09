# UC-IC-002 — Bulk import and export inventory counts

Status: Draft — proposed
Scope : ksf_FA_InventoryCount
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-IC-001, FR-IC-002

## Use Case
Import counts from a text/CSV file in either supported format and export the current count cart to CSV.

## Actors
- **Primary:** Inventory counter or manager

## Preconditions
1. A target location is selected.
2. A valid import file is available.

## Flow
1. Choose Import and upload the file.
2. The parser reads either one-SKU-per-line (equivalent to repeated scans) or SKU+count (equivalent to adding a line with a quantity).
3. Unresolved SKUs are reported to the user.
4. Import requires a valid target location.
5. Review and process the imported cart as a normal count.
6. Export the current count lines to CSV.

## Alternative / Exception Flows
- A1 **Malformed line** — it is reported/skipped with no silent loss.
- A2 **No location** — the import is blocked.
- A3 **Duplicate SKUs** — they accumulate according to the chosen import mode.

## Acceptance
1. Both import formats parse correctly.
2. Unresolved SKUs are reported.
3. A location is required before import.
4. Exported CSV round-trips into a subsequent count.

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/BR-IC-001`
**Children:** _none_
**Requirements covered:** BR-IC-001, FR-IC-002
**Tests:** UAT-IC-002, UT-IC-002-001-001, UT-IC-002-001-002, UT-IC-002-001-003, UT-IC-002-002-001
**Supersedes:** `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-007-inventory-taking-module-import-csv.md`
