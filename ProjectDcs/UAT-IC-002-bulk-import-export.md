# UAT-IC-002-bulk-import-export

@BABOK Related: UC-IC-002, BR-IC-001, FR-IC-002

**Module:** ksf_FA_InventoryCount

## UAT Steps

1. Prepare a text file of UPCs, including one unknown code.
2. Import via module import form. Verify known codes appear in cart; unknown code reported.
3. Export cart CSV; verify header stock_id,barcode,counted_qty,qoh,variance and row values.

## Pass Criteria

All steps complete without PHP errors; resulting FA transactions visible in inquiries.

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-002-bulk-import-and-export-counts.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-002-bulk-import-and-export-counts.md`
**Children:** _none_
**Requirements tested:** BR-IC-001, FR-IC-002
