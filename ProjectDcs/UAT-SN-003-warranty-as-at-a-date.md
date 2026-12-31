# UAT-SN-003 — Warranty as at a date

@BABOK Related: UC-SN-001-003, BR-SN-001-003, FR-SN-001-003

| | |
|---|---|
| ID | UAT-SN-003 |
| Status | Draft — not executed |
| Module | ksf_FA_SerialNumber |
| Environment | FA 2.4.19 + ksf_FA_SerialNumber, MySQL |

## Use Cases

- `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-003-answer-warranty-as-at-a-date.md`

## Test Cases

### UAT-SN-003-001-covered-on-date

**Given** a unit installed on 2024-01-01 with 2-year cover,
**When** queried as at 2025-06-01,
**Then** the answer is covered.

### UAT-SN-003-002-not-covered-after-expiry

**Given** the same unit,
**When** queried as at 2026-06-01 without extension,
**Then** the answer is not covered.

### UAT-SN-003-003-extension-restart

**Given** cover that lapsed,
**When** an extension starting later is recorded,
**Then** the unit is covered from the extension start.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-003-answer-warranty-as-at-a-date.md`
**Requirements covered:** BR-SN-001-003, FR-SN-001-003
**Tests:** _none_
