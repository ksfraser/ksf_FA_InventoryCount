# UC-IC-004 — Configure the HOLDING tank, install schema and secure the module

Status: Draft — proposed
Scope : ksf_FA_InventoryCount
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-IC-004, FR-IC-004-001, FR-IC-004-002, FR-IC-004-003

## Use Case
Configure the HOLDING tank location, install the scanned/history schema idempotently, and enforce auditable view/manage security areas.

## Actors
- **Primary:** Administrator

## Preconditions
1. Administrator access is available.
2. The module is installed.

## Flow
1. Set the HOLDING tank location in the module configuration.
2. Activation creates `0_ksf_inventory_scanned` (with scan-date trigger) and `0_ksf_inventory_count_history` using the `0_` prefix.
3. Define the view and manage security areas and register the module menu entries.
4. Before any transfer, validate that the HOLDING tank is loaded and valid.
5. Record the installation and security state for audit.

## Alternative / Exception Flows
- A1 **HOLDING tank missing** — transfers are rejected.
- A2 **Schema already exists** — activation is idempotent.
- A3 **Unauthorized user** — view-only users cannot process counts or transfers.

## Acceptance
1. The HOLDING tank configuration persists.
2. The scanned and history tables are created idempotently with the `0_` prefix.
3. View and manage security areas are enforced.
4. A missing/invalid HOLDING tank blocks transfers.

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/BR-IC-004`
**Children:** _none_
**Requirements covered:** BR-IC-004, FR-IC-004-001, FR-IC-004-002, FR-IC-004-003
**Tests:** UAT-IC-004, UT-IC-004-001-001, UT-IC-004-002-001, UT-IC-004-002-002, UT-IC-004-002-003, UT-IC-004-002-004
**Supersedes:** `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-011-have-holding-tank-for-over-under-breq.md`, `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-012-holding-tank-config-freq.md`
