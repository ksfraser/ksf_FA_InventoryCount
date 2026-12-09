# MANTIS-IMPORT — Imported Mantis items for ksf_FA_InventoryCount

**Repo:** `ksf_FA_InventoryCount`  
**Source:** Mantis — https://fhsws002.ksfraser.com/infra/software-devel/mantis/  
**Source project(s):** FA - Inventory Taking Module, Frontaccounting  
**Imported:** 2026-12-08 by opencode  
**Items:** 16 total (16 active, 0 resolved historical) — Business Requirement 1, Idea 8, Defect 7

> **Import log, not a spec.** Each entry preserves the original Mantis id for traceability (source of truth). Items may be stale and/or superseded by newer requirements or code — verify before implementing, then mint a formal `BR-/FR-/UT-` doc (see AGENTS_ARCH.md) and link it back here.

**Legend:** BR=Business Requirement · FR=Functional Requirement · IDEA=idea/proposal · BUG=defect · HOWTO=developer note · UT/FT/AT=tests · MOD=module/architecture.  
**Disposition:** *Active* = needs assessment · *Historical* = resolved in Mantis · *Already documented* = existing ProjectDcs file(s) cover it.

## Business Requirements

### Mantis #0002668 — [BReq] Record counted data
- **Type:** Business Requirement (BR)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0002668 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2668
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/BR-IC-001-perform-inventory-counts.md`, `ksf_FA_InventoryCount/ProjectDcs/FR-IC-001-001-barcode-scan-entry.md`

> Enhance so that when going to the over/under screen, the counted data is retained. When the Over/Under is then applied, also write how many were counted for an item.
> 
> Q - do we record every count for an item on a day, or do we only keep the last. Example, we count 4, and then find a 5th. Do we keep the fact we counted, and then re-counted? Or do we just keep the last count?
> 
> If we keep each count (transparency), then if we printed a "we counted X on yymmdd" then we would only report the last number.
> 
> Also, do we have a mechanism (BReq) to do partial counts, so that they are additive and not inclusive? E.g. I have the piper pins in multiple places, so we could count some, and then more, rather than having to know they are scattered and count them all....
> 
> Do we have a "rack location" Breq? Then we could count against a rack. Would then want a report telling us how many total we counted in a time period (counting seems to take a few days due to 3000 items) to tell us if we are over/under. Would have to accumulate by rack location.



## Ideas / Proposals

### Mantis #0000055 — Inventory Taking Module - Recognize Foreign Codes
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000055 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=55
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/FR-IC-001-002-scanned-code-resolution.md`

> extend cart to lookup foreign codes too so that we can do an inventory count


### Mantis #0000056 — Inventory Taking Module - Import CSV
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000056 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=56
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/FR-IC-002-bulk-import-export.md`

> Import a text file of SKUs.
> 
> 2 versions 
> 
> - CSV - SKU + count
> 
> - 1 SKU per line, multiple duplicates allowed (i.e. scan with barcode scanner into text file, import later).
> 
> Which version changes which routine to use - 1 per line is equivalent to scanning in the GUI. sku+count is equivalent to using GUI to add a line item.


### Mantis #0000170 — Count Inventory [BReq]
- **Type:** Idea (IDEA)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0000170 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=170
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/BR-IC-001-perform-inventory-counts.md`

> Be able to count inventory and update totals. Handle Partial Counts. Handle Split display locations.


### Mantis #0000175 — Report last counted date [BReq]
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000175 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=175
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/FR-IC-005-002-report-last-counted-date.md`

> Have a report that lists the last count date for an item.


### Mantis #0000176 — Report Items not counted in X days [BReq]
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000176 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=176
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/FR-IC-005-001-report-items-not-counted-in-x-days.md`

> Have a report that details items overdue for counting.


### Mantis #0000177 — Have Holding Tank for Over/Under [BReq]
- **Type:** Idea (IDEA)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0000177 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=177
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/BR-IC-001-perform-inventory-counts.md`

> Because of our counting scenarios (non perfect case - in cart/in stock room/etc) we need a place to store overs and unders.
> 
> This will need to be a configurable item.
> 
> The location needs to be a location within FA so that the inventory count is there, and included in all of the FA reports.


### Mantis #0000178 — Holding Tank Config [FReq]
- **Type:** Idea (IDEA)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0000178 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=178
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/FR-IC-004-001-holding-tank-config.md`

> As part of the module configuration variables, store the HOLDING tank location.
> 
> *UI passes the variable through the controller to the CONFIG model.
> 
> *Before the TRANSFER can occur, the HOLDING tank location needs to be loaded.


### Mantis #0000179 — FA CORE Transfer allows a blank location [FReq]
- **Type:** Idea (IDEA)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000179 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=179
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`, `ksf_FA_InventoryCount/ProjectDcs/FR-IC-001-005-process-count-holding-tank.md`

> If the HOLDING TANK variable isn't set, the FA transfer routine allows the usage of a blank/invalid value (I guess its assumption its builtin screens for a selection/default).
> 
> Because we don't want to modify core code if we can help it, we need a check before calling the transfer that the locations are valid.



## Defects

### Mantis #0000053 — Inventory Taking Module - Transfer ALL loses location
- **Type:** Defect (BUG)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000053 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=53
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`, `ksf_FA_InventoryCount/ProjectDcs/FR-IC-003-001-transfer-all-stock.md`
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> When doing a transfer all, the FROM location becomes set to nothing so it fails


### Mantis #0000054 — Inventory Taking Module - Transfer ALL doesn't reset CART
- **Type:** Defect (BUG)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000054 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=54
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`, `ksf_FA_InventoryCount/ProjectDcs/FR-IC-003-001-transfer-all-stock.md`
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> BUG After trying to do a transfer all - scan foreign code, switch to count tab, have a partial cart of items from who knows where. Obviously cart did not clear.


### Mantis #0000171 — Inventory Count tab - count an issue already in cart clobbers cart
- **Type:** Defect (BUG)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000171 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=171
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> Inventory.php?action=Inventory_form


### Mantis #0000172 — Inventory count tab - editing the cart borks it.
- **Type:** Defect (BUG)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000172 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=172
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> Similar to duplicate count, if you try to edit an item the cart becomes borked.


### Mantis #0000173 — Inventory Count tab - delete an item in cart clobbers cart
- **Type:** Defect (BUG)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000173 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=173
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> Delete an item in the cart, the cart gets borked.


### Mantis #0000174 — Inventory Over and Under tab - empty cart throws errors
- **Type:** Defect (BUG)
- **Mantis status:** new / resolution: open
- **Source:** mantis #0000174 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=174
- **Source project:** FA - Inventory Taking Module
- **Disposition:** Already documented — see `ksf_FA_InventoryCount/ProjectDcs/DEFECTS-IC-001-legacy-defect-mapping.md`
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> Error with empty cart on over/under tab


### Mantis #0000798 — Location Transfer Data inconsistencies
- **Type:** Defect (BUG)
- **Mantis status:** open / resolution: open
- **Source:** mantis #0000798 — https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=798
- **Source project:** Frontaccounting
- **Disposition:** Active — verify against current code (may be superseded)
- **Action:** open defect — see GitHub issue cross-ref in master MANTIS_XREF.md

> Location Transfer from an inventory count - showing FROM and TO being the same location instead of FROM being HOLD.
> 
> LT546.
> 
> In manage/items.php (item transactions) the Location field is showing blank. See BP-M-Reamer (Lil Mac Reamer) 03/05/2022. This isn't the first time I've noticed this over the last few days. ALSO, the Ref number is extremely large.

## Promoted requirement docs (individual files)

Minted per AGENTS.md (one requirement per file). Each doc carries the
Mantis source link and points back to this import log.

| Mantis | Type | Doc |
|---|---|---|
| [#0000055](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=55) | UC | [`archive/UC-IC-006-inventory-taking-module-recognize-foreign-codes.md`](archive/UC-IC-006-inventory-taking-module-recognize-foreign-codes.md) |
| [#0000056](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=56) | UC | [`archive/UC-IC-007-inventory-taking-module-import-csv.md`](archive/UC-IC-007-inventory-taking-module-import-csv.md) |
| [#0000170](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=170) | UC | [`archive/UC-IC-008-count-inventory-breq.md`](archive/UC-IC-008-count-inventory-breq.md) |
| [#0000175](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=175) | UC | [`archive/UC-IC-009-report-last-counted-date-breq.md`](archive/UC-IC-009-report-last-counted-date-breq.md) |
| [#0000176](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=176) | UC | [`archive/UC-IC-010-report-items-not-counted-in-x-days-breq.md`](archive/UC-IC-010-report-items-not-counted-in-x-days-breq.md) |
| [#0000177](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=177) | UC | [`archive/UC-IC-011-have-holding-tank-for-over-under-breq.md`](archive/UC-IC-011-have-holding-tank-for-over-under-breq.md) |
| [#0000178](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=178) | UC | [`archive/UC-IC-012-holding-tank-config-freq.md`](archive/UC-IC-012-holding-tank-config-freq.md) |
| [#0000179](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=179) | UC | [`archive/UC-IC-013-fa-core-transfer-allows-a-blank-location-freq.md`](archive/UC-IC-013-fa-core-transfer-allows-a-blank-location-freq.md) |
| [#0002668](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2668) | BR | [`BR-IC-005-record-counted-data.md`](BR-IC-005-record-counted-data.md) |
