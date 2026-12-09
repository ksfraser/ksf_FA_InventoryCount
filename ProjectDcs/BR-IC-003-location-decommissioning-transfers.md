# BR-IC-003 — Location Decommissioning Transfers

**Module:** ksf_FA_InventoryCount

## Business Need

Temporary selling locations (e.g. trade-fair shops) hold inventory for a
season, then must be emptied back into permanent stores. Counting every item
at both ends is wasteful when the whole location is being moved anyway.

## Business Requirement

The business requires a one-step operation that transfers ALL stocked items
from one location to another (including the HOLDING tank), assuming a full
count will follow later.

## Related

- FR-IC-003-001 (transfer all stock between locations)

## Relationships

**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-003-transfer-all-stock-and-decommission-a-location.md`
**Tests:** UAT-IC-003, UT-IC-003-001-001, UT-IC-003-001-002, UT-IC-003-001-003
