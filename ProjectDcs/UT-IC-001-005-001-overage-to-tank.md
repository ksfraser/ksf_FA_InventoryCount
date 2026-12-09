# UT-IC-001-005-001-overage-to-tank

@BABOK Related: UC-IC-001, FR-IC-001-005, BR-IC-001

**Module:** ksf_FA_InventoryCount
**Satisfies:** see @BABOK refs in code

## Unit Test

- Implementation: `tests/Unit/InventoryCountServiceTest.php::testOverageTransfersToHoldingTank (+ QoH refresh)`
- Verifies: Overage books loc->tank transfer.

## Result

PASS (`vendor/bin/phpunit`)

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-001-perform-an-inventory-count.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-001-perform-an-inventory-count.md`
**Children:** _none_
**Requirements tested:** BR-IC-001, FR-IC-001-005
