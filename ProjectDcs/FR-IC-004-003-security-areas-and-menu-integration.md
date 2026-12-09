# FR-IC — Security areas and menu integration

**Module:** ksf_FA_InventoryCount
**Parent:** BR-IC-004

## Functional Requirement

Module activation SHALL define distinct security areas for viewing
(`SA_ksf_FA_InventoryCountVIEW`) versus managing (`SA_ksf_FA_InventoryCountMANAGE`)
inventory counts, register the module menu entries, and deny manage operations
(processing counts and transfers) to users who lack the manage area.

## Acceptance

- A view-only user can open reports but cannot process counts or transfers.
- A manage user can perform counts and transfers.
- Menu entries are shown only to users permitted to use them.

## Traceability

- UAT-IC-004

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/BR-IC-004-configurable-auditable-security.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-004-configure-holding-tank-install-schema-and-secure.md`
**Tests:** UAT-IC-004
