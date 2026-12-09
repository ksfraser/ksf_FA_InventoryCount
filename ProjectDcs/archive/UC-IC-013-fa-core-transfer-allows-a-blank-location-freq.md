# UC-IC-013 — FA CORE Transfer allows a blank location [FReq]

> **ARCHIVED** — superseded by `ksf_FA_InventoryCount/ProjectDcs/UC-IC-003-transfer-all-stock-and-decommission-a-location.md`. Retained for Mantis provenance; do not edit.

@BABOK Related: (standalone import — no BR ancestor) — imported from Mantis #0000179
Status: Imported (new / open) — needs review
Module: ksf_FA_InventoryCount
Imported as: Use Case (Mantis type: IDEA)

## Primary Actor

_To be determined when promoted (from Mantis #0000179)._

## Flow / Detail (from Mantis)

If the HOLDING TANK variable isn't set, the FA transfer routine allows the usage of a blank/invalid value (I guess its assumption its builtin screens for a selection/default).



Because we don't want to modify core code if we can help it, we need a check before calling the transfer that the locations are valid.

## Relationships

**Superseded by:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-003-transfer-all-stock-and-decommission-a-location.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** `ksf_FA_InventoryCount/ProjectDcs/archive/UC-IC-012-holding-tank-config-freq.md` ([#0000178](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=178))

## Source & traceability

- **Mantis:** [#0000179](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=179) (project: FA - Inventory Taking Module)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](../MANTIS-IMPORT.md)
- **Doc:** `UC-IC-013-fa-core-transfer-allows-a-blank-location-freq.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived use case is promoted._
