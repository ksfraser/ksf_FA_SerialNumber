# UC-SN-001-001 — Track a serial through its controlled lifecycle

@BABOK Related: UC-SN-001-001, BR-SN-001-001, FR-SN-001-001, FR-SN-001-002, FR-SN-003-001

Status: Draft — design only
Module: ksf_FA_SerialNumber

## Summary
A serialised unit moves through a controlled lifecycle, each location change is
logged append-only, and the location is always a fully scoped pick face.

## Actors
- Warehouse operator
- Serial service (system)

## Preconditions
- The item is serial-controlled and the unit exists.

## Main flow
1. Accept legal transitions only: `available → reserved → installed →
   returned/retired`.
2. Refuse illegal transitions with a typed exception; treat `retired` as
   terminal.
3. On each location change, append a log row (never mutate history).
4. Require the location to be a full scoped pick face (site/location/bin).

## Alternate flows
- **2a. Retired unit:** any further transition is refused.
- **4a. Partial pick face:** refused with a typed error.

## Postconditions
- Serial state and movement log agree with the warehouse aggregate.

## Acceptance
- Legal/illegal transitions, append-only log and scoped pick face per
  UAT-SN-001 and UT-SN-003-001.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/BR-SN-001-001-controlled-serial-lifecycle.md`
**Children:** _none_
**Requirements covered:** BR-SN-001-001, FR-SN-001-001, FR-SN-001-002, FR-SN-003-001
**Tests:** UAT-SN-001, UT-SN-003-001-001, UT-SN-003-001-002
