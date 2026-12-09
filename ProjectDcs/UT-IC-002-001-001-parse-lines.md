# UT-IC-002-001-001-parse-lines

@BABOK Related: UC-IC-002, FR-IC-002, BR-IC-001

**Module:** ksf_FA_InventoryCount
**Satisfies:** see @BABOK refs in code

## Unit Test

- Implementation: `tests/Unit/ImportServiceTest.php::testParse*`
- Verifies: Parser handles qty column, comments, blanks.

## Result

PASS (`vendor/bin/phpunit`)

## Relationships

**Parent:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-002-bulk-import-and-export-counts.md`
**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-002-bulk-import-and-export-counts.md`
**Children:** _none_
**Requirements tested:** BR-IC-001, FR-IC-002
