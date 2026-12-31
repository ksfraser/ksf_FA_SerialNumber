# UC-SN-001-002 — Retain serial ownership history

@BABOK Related: UC-SN-001-002, BR-SN-001-002, FR-SN-002-001

Status: Draft — design only
Module: ksf_FA_SerialNumber

## Summary
Ownership is an append-only history of typed owners with effective dates, not a
single mutable `sold_to` column.

## Actors
- Sales/support user
- Serial service

## Preconditions
- A serial exists and may have prior owners.

## Main flow
1. Record a transfer with a typed owner (not free text) and an effective date.
2. Keep every prior transfer; never overwrite.
3. Enforce at most one open owner per serial.
4. Answer warranty entitlement for a specific owner's interval.

## Alternate flows
- **3a. Second open owner:** the transfer is refused (typed exception).

## Postconditions
- The resale trail is intact and each period has exactly one owner.

## Acceptance
- Single-open-owner, typed owner and retained history per UAT-SN-002 and
  UT-SN-002-001.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/BR-SN-001-002-ownership-history.md`
**Children:** _none_
**Requirements covered:** BR-SN-001-002, FR-SN-002-001
**Tests:** UAT-SN-002, UT-SN-002-001-001, UT-SN-002-001-002
