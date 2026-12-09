# UT-IC-004-001-001-missing-holdtank-rejected

@BABOK Related: UC-IC-004, FR-IC-004-001, BR-IC-004

**Module:** ksf_FA_InventoryCount
**Satisfies:** see @BABOK refs in code

## Unit Test

- Implementation: `tests/Unit/InventoryCountServiceTest.php::testMissingHoldingTankThrows`
- Verifies: Missing config raises HoldingTankNotConfiguredException.

## Result

PASS (`vendor/bin/phpunit`)

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-004-configure-holding-tank-install-schema-and-secure.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-004-configure-holding-tank-install-schema-and-secure.md`
**Children:** _none_
**Requirements tested:** BR-IC-004, FR-IC-004-001
