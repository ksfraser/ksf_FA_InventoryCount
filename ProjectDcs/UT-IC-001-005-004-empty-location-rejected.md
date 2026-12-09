# UT-IC-001-005-004-empty-location-rejected

@BABOK Related: UC-IC-001, FR-IC-001-005, BR-IC-001

**Module:** ksf_FA_InventoryCount
**Satisfies:** see @BABOK refs in code

## Unit Test

- Implementation: `tests/Unit/InventoryCountServiceTest.php::testEmptyLocationThrows`
- Verifies: Empty location raises LocationNotSetException.

## Result

PASS (`vendor/bin/phpunit`)

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-001-perform-an-inventory-count.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-001-perform-an-inventory-count.md`
**Children:** _none_
**Requirements tested:** BR-IC-001, FR-IC-001-005
