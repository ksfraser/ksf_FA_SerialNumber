# UC-SN-001-005 — Enforce serial capture at the point of picking

@BABOK Related: UC-SN-001-005, BR-SN-001-005, FR-SN-004-001, FR-SN-004-002, FR-SN-005-001, FR-SN-005-002, FR-SN-006-001, FR-SN-006-002

Status: Draft — design only
Module: ksf_FA_SerialNumber

## Summary
A serial-controlled line cannot be picked without a serial; scanning resolves the
code to its SKU and pick face, and the delivery is gated until every unit is
captured.

## Actors
- Picker
- Delivery/invoice process (system)

## Preconditions
- The item is marked serial-controlled.

## Main flow
1. At scan time, distinguish serial-controlled from ordinary lines.
2. Refuse to treat a serial-controlled line as pickable without a serial.
3. Resolve a scanned code to a discriminated outcome (found / not found /
   wrong SKU / wrong pick face) with the exact scoped pick face.
4. Require one serial per unit on the line.
5. Bind serials to the delivery at post-write.
6. Gate the delivery while any serial is missing.
7. Provide a picker page to scan on.

## Alternate flows
- **3a. Scan mismatch:** return the discriminated outcome so the caller can
  message the picker; never guess.
- **6a. Gate triggered:** posting is blocked until the missing serial is
  captured.

## Postconditions
- No serial-controlled unit leaves without an identity; serials are bound at
  post-write.

## Acceptance
- Scan outcomes, one-per-unit, post-write binding and gating per UAT-SN-005 and
  UT-SN-004/005/006.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/BR-SN-001-005-serial-capture-is-enforceable.md`
**Children:** _none_
**Requirements covered:** BR-SN-001-005, FR-SN-004-001, FR-SN-004-002, FR-SN-005-001, FR-SN-005-002, FR-SN-006-001, FR-SN-006-002
**Tests:** UAT-SN-005, UT-SN-004-002-001, UT-SN-005-001-001, UT-SN-005-002-001, UT-SN-006-001-001, UT-SN-006-001-002
