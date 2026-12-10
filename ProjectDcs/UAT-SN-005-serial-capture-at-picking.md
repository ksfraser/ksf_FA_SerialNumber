# UAT-SN-005 — Serial capture at picking

@BABOK Related: UC-SN-001-005, BR-SN-001-005, FR-SN-004-001, FR-SN-004-002, FR-SN-005-001, FR-SN-005-002, FR-SN-006-001, FR-SN-006-002

| | |
|---|---|
| ID | UAT-SN-005 |
| Status | Draft — not executed |
| Module | ksf_FA_SerialNumber |
| Environment | FA 2.4.19 + ksf_FA_SerialNumber, MySQL |

## Use Cases

- `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-005-enforce-serial-capture-at-picking.md`

## Test Cases

### UAT-SN-005-001-serial-line-not-pickable

**Given** a serial-controlled line with no serial,
**When** the picker tries to pick it,
**Then** it is refused.

### UAT-SN-005-002-scan-discriminated-outcome

**Given** a scanned code,
**When** it is resolved,
**Then** the outcome is found/not-found/wrong-SKU/wrong-pick-face with the exact scoped pick face.

### UAT-SN-005-003-one-serial-per-unit

**Given** a line for quantity 2,
**When** only one serial is captured,
**Then** the line is still incomplete.

### UAT-SN-005-004-bind-at-post-write

**Given** captured serials,
**When** the delivery is posted,
**Then** the serials are bound to the delivery at post-write.

### UAT-SN-005-005-gate-while-missing

**Given** a serial-controlled line missing a serial,
**When** posting is attempted,
**Then** the delivery is gated until it is captured.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-005-enforce-serial-capture-at-picking.md`
**Requirements covered:** BR-SN-001-005, FR-SN-004-001, FR-SN-004-002, FR-SN-005-001, FR-SN-005-002, FR-SN-006-001, FR-SN-006-002
**Tests:** _none_
