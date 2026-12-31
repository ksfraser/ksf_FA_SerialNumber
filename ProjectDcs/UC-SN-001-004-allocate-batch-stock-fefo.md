# UC-SN-001-004 — Allocate dated batch stock oldest-first (FEFO)

@BABOK Related: UC-SN-001-004, BR-SN-001-004, FR-SN-001-004

Status: Draft — design only
Module: ksf_FA_SerialNumber

## Summary
Dated stock is issued first-expired-first-out, undated batches are a last resort,
and any shortfall is reported rather than silently truncated.

## Actors
- Warehouse / allocation process

## Preconditions
- Batch stock with expiry dates exists for the item.

## Main flow
1. Allocate FEFO, treating the expiry date itself as still usable.
2. Skip expired batches; hold undated batches until last.
3. Never cross item codes.
4. Report any shortfall against the requested quantity.
5. Allow expired batches to be written off and excluded thereafter.

## Alternate flows
- **4a. Insufficient stock:** return allocated rows plus a reported shortfall,
  never a silent partial.

## Postconditions
- Allocation consumes oldest usable stock; expired stock is written off.

## Acceptance
- FEFO order, expiry inclusivity, shortfall reporting and write-off per
  UAT-SN-004.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/BR-SN-001-004-fefo-batch-issue.md`
**Children:** _none_
**Requirements covered:** BR-SN-001-004, FR-SN-001-004
**Tests:** UAT-SN-004
