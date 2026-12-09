# BR-IC-005 — Record counted data

@BABOK Related: BABOK 7.2 (Requirements Analysis) — imported from Mantis #0002668
Status: Imported (new / open) — needs review
Module: ksf_FA_InventoryCount

## Business Requirement

Record counted data

## Detail (from Mantis)

Enhance so that when going to the over/under screen, the counted data is retained. When the Over/Under is then applied, also write how many were counted for an item.



Q - do we record every count for an item on a day, or do we only keep the last. Example, we count 4, and then find a 5th. Do we keep the fact we counted, and then re-counted? Or do we just keep the last count?



If we keep each count (transparency), then if we printed a "we counted X on yymmdd" then we would only report the last number.



Also, do we have a mechanism (BReq) to do partial counts, so that they are additive and not inclusive? E.g. I have the piper pins in multiple places, so we could count some, and then more, rather than having to know they are scattered and count them all....



Do we have a "rack location" Breq? Then we could count against a rack. Would then want a report telling us how many total we counted in a time period (counting seems to take a few days due to 3000 items) to tell us if we are over/under. Would have to accumulate by rack location.

## Relationships

**Tests:** UAT-IC-005, UT-IC-005-001-001

**Use Cases:** `ksf_FA_InventoryCount/ProjectDcs/UC-IC-005-record-and-report-counted-data.md`

**Parent:** _none (root requirement)_

**Children:** _none_

**Related:** _none_

## Source & traceability

- **Mantis:** [#0002668](https://fhsws002.ksfraser.com/infra/software-devel/mantis/view.php?id=2668) (project: FA - Inventory Taking Module)
- **Import log:** [`ProjectDcs/MANTIS-IMPORT.md`](MANTIS-IMPORT.md)
- **Doc:** `BR-IC-005-record-counted-data.md`
- **Original Mantis status:** new / open

## Acceptance

_To be defined when this archived requirement is promoted._
