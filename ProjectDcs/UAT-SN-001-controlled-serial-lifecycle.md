# UAT-SN-001 — Controlled serial lifecycle

@BABOK Related: UC-SN-001-001, BR-SN-001-001, FR-SN-001-001, FR-SN-001-002, FR-SN-003-001

| | |
|---|---|
| ID | UAT-SN-001 |
| Status | Draft — not executed |
| Module | ksf_FA_SerialNumber |
| Environment | FA 2.4.19 + ksf_FA_SerialNumber, MySQL |

## Use Cases

- `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-001-track-a-serial-lifecycle.md`

## Test Cases

### UAT-SN-001-001-legal-transitions

**Given** an available unit,
**When** it is reserved, installed and returned in turn,
**Then** each legal transition succeeds and is logged.

### UAT-SN-001-002-illegal-transition-refused

**Given** an installed unit,
**When** an operator tries to move it straight back to available,
**Then** a typed exception is raised and no state changes.

### UAT-SN-001-003-retired-is-terminal

**Given** a retired unit,
**When** any transition is attempted,
**Then** it is refused.

### UAT-SN-001-004-scoped-pick-face

**Given** a location change with a partial face (bin only),
**When** it is recorded,
**Then** it is refused; a full site/location/bin face is required.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-001-track-a-serial-lifecycle.md`
**Requirements covered:** BR-SN-001-001, FR-SN-001-001, FR-SN-001-002, FR-SN-003-001
**Tests:** _none_
