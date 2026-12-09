# UT-IC-001-002-001-find-by-candidates

@BABOK Related: UC-IC-001, FR-IC-001-002, BR-IC-001

**Module:** ksf_FA_InventoryCount
**Satisfies:** see @BABOK refs in code

## Unit Test

- Implementation: `tests/Unit/CountCartTest.php::testFindByCodesMatchesAnyCandidate`
- Verifies: Cart lookup matches any candidate code incl. barcode.

## Result

PASS (`vendor/bin/phpunit`)

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-001-perform-an-inventory-count.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-001-perform-an-inventory-count.md`
**Children:** _none_
**Requirements tested:** BR-IC-001, FR-IC-001-002
