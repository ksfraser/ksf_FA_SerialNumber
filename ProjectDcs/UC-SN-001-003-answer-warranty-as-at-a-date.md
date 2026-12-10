# UC-SN-001-003 — Answer warranty as at any date

@BABOK Related: UC-SN-001-003, BR-SN-001-003, FR-SN-001-003

Status: Draft — design only
Module: ksf_FA_SerialNumber

## Summary
A support agent asks "is this unit warranted on date D?"; the answer is derived
over an interval, not stored as a boolean.

## Actors
- Support agent

## Preconditions
- The serial has sale and/or install dates and optional extensions.

## Main flow
1. Evaluate cover as at the supplied date.
2. Start the interval at the install date when one is recorded, else the sale
   date.
3. Apply extensions, including restarting a cover period that has already
   lapsed.

## Alternate flows
- **2a. No install date:** fall back to the sale date.
- **3a. Lapsed then extended:** the new interval is honoured from its start.

## Postconditions
- The same unit can be covered on one date and not another, consistently.

## Acceptance
- As-at-date evaluation and extensions per UAT-SN-003.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/BR-SN-001-003-warranty-as-of-a-date.md`
**Children:** _none_
**Requirements covered:** BR-SN-001-003, FR-SN-001-003
**Tests:** UAT-SN-003
