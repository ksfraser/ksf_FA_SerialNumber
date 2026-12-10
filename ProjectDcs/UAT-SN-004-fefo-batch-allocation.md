# UAT-SN-004 — FEFO batch allocation

@BABOK Related: UC-SN-001-004, BR-SN-001-004, FR-SN-001-004

| | |
|---|---|
| ID | UAT-SN-004 |
| Status | Draft — not executed |
| Module | ksf_FA_SerialNumber |
| Environment | FA 2.4.19 + ksf_FA_SerialNumber, MySQL |

## Use Cases

- `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-004-allocate-batch-stock-fefo.md`

## Test Cases

### UAT-SN-004-001-oldest-first

**Given** batches expiring 2026-01 and 2026-06,
**When** stock is allocated,
**Then** the January batch is consumed first.

### UAT-SN-004-002-expiry-inclusive

**Given** a batch expiring today,
**When** allocated today,
**Then** it is usable.

### UAT-SN-004-003-undated-last-and-expired-skipped

**Given** an expired batch, an undated batch and a dated usable batch,
**When** allocating,
**Then** the expired batch is skipped and the undated one is used only after dated stock.

### UAT-SN-004-004-shortfall-reported

**Given** a request larger than usable stock,
**When** allocating,
**Then** the shortfall is reported, not silently truncated.

## Relationships

**Parent:** `ksf_FA_SerialNumber/ProjectDcs/UC-SN-001-004-allocate-batch-stock-fefo.md`
**Requirements covered:** BR-SN-001-004, FR-SN-001-004
**Tests:** _none_
