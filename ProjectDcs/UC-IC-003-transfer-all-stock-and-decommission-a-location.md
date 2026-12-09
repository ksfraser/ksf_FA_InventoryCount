# UC-IC-003 — Transfer all stock and decommission a location

Status: Draft — proposed
Scope : ksf_FA_InventoryCount
Author: KSF (BABOK-v2 modeled)
@BABOK Related: BR-IC-003, FR-IC-003-001

## Use Case
Move every stocked item from a source location to a destination in one step, then decommission the source, guarding against blank or invalid locations before any core transfer.

## Actors
- **Primary:** Inventory manager

## Preconditions
1. Source and destination locations exist.
2. The source may hold stock (including the HOLDING tank).

## Flow
1. Select the source and destination locations.
2. Pre-check that both locations are valid and non-blank (a guard before the FA transfer).
3. Transfer all stocked items from source to destination.
4. An empty source produces a no-op.
5. The source is decommissioned; a full count may follow later.

## Alternative / Exception Flows
- A1 **Blank or invalid location** — the operation is blocked before the core transfer.
- A2 **Empty source** — no-op, nothing transferred.
- A3 **Invalid location pair** — rejected with a message.

## Acceptance
1. All stocked items move to the destination.
2. An empty source is a clean no-op.
3. Blank/invalid locations are rejected before transfer.
4. No FrontAccounting core code is modified.

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/BR-IC-003`
**Children:** _none_
**Requirements covered:** BR-IC-003, FR-IC-003-001
**Tests:** UAT-IC-003, UT-IC-003-001-001, UT-IC-003-001-002, UT-IC-003-001-003
**Supersedes:** `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-013-fa-core-transfer-allows-a-blank-location-freq.md`
