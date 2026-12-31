# UAT-SN-002 — Serial ownership history

@BABOK Related: UC-SN-001-002, BR-SN-001-002, FR-SN-002-001

| | |
|---|---|
| ID | UAT-SN-002 |
| Status | Draft — not executed |
| Module | ksf_FA_SerialNumber |
| Environment | FA 2.4.19 + ksf_FA_SerialNumber, MySQL |

## Use Cases

- `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-002-retain-serial-ownership-history.md`

## Test Cases

### UAT-SN-002-001-retain-transfers

**Given** a unit sold in 2024 and resold in 2026,
**When** the resale is recorded,
**Then** both owners and effective dates remain in history.

### UAT-SN-002-002-one-open-owner

**Given** a unit with an open owner,
**When** a second open owner is added,
**Then** it is refused.

### UAT-SN-002-003-typed-owner

**Given** an owner entry,
**When** a free-text owner is submitted,
**Then** it is rejected in favour of a typed owner.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-002-retain-serial-ownership-history.md`
**Requirements covered:** BR-SN-001-002, FR-SN-002-001
**Tests:** _none_
