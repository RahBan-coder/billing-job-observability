# Billing Job Observability
Monitoring and anomaly detection for telecom billing jobs, using Splunk and Python.

# Billing Job Observability

Monitoring and anomaly detection for telecom billing jobs, using Splunk and Python.

## The problem
Billing batch failures are often discovered hours or days late, through tickets, and
finding *where* they failed takes hours of manual checks across systems. This project
aims to **detect** failures in minutes (metrics), **locate** them (traces) and
**explain** them (logs), reducing MTTD and MTTR.

## Data
All data is **synthetic**, modelled on Oracle BRM billing operations. No client data is used.
Format: `key=value` lines, so fields are self-describing and extracted automatically by Splunk.

### Log 1: Job runs (one START and one END line per run)

| Field | Example | Purpose |
|---|---|---|
| ts | 2026-12-01T03:00:05 | Event time |
| job | pin_bill_accts | Which job |
| run_id | BILL-20261201-0300 | Links START and END (trace ID) |
| event | START / END | START without END = stuck or still running |
| status | SUCCESS / FAILED / PARTIAL | Outcome (END only) |
| duration_sec | 1820 | Run time (END only) |
| records_total | 6000 | Volume, to separate "slow due to volume" from other causes |
| records_failed | 12 | Partial failures |
| error_code | PIN_ERR_BAD_VALUE | Root cause |
| host | billapp01 | Server-specific issues |
| trigger | SCHEDULED / ON_DEMAND | Splits Bill Now from scheduled runs |

Example:
```
ts=2026-12-01T03:00:05 job=pin_bill_accts run_id=BILL-20261201-0300 event=START host=billapp01 trigger=SCHEDULED
ts=2026-12-01T03:30:25 job=pin_bill_accts run_id=BILL-20261201-0300 event=END status=PARTIAL duration_sec=1820 records_total=30000 records_failed=12 error_code=PIN_ERR_BAD_VALUE host=billapp01 trigger=SCHEDULED
```

**Schedule**

| Job | When | Depends on | Typical volume |
|---|---|---|---|
| Usage processing | Hourly, 06:00–00:00 | None | ~10K records/day |
| pin_deferred_act | 02:00 | None | ~500 |
| pin_bill_accts | 03:00 | pin_deferred_act | ~6K (4–5× at month-end) |
| pin_inv_accts | 04:00 | pin_bill_accts | ~6K (4–5× at month-end) |
| Bill Now | 15:00, on demand | None | ~1K |

### Log 2: Order events (one line per stage an order reaches)

| Field | Example | Purpose |
|---|---|---|
| ts | 2026-12-01T10:15:02 | Event time |
| order_id | ORD-0004512 | Follows one order across stages (trace) |
| order_type | NEW / RENEWAL / EXPIRY / MODIFY | Splits failures by order type |
| stage | RECEIVED / VALIDATED / SENT_TO_BRM / COMPLETED | Where the order is |
| status | OK / VALIDATION_FAILED / STUCK | Outcome at that stage |
| error_code | PIN_ERR_BAD_VALUE | Root cause, if failed |

### Injected scenarios
- Failed runs and partial failures
- Slow runs with normal volume (non-volume cause)
- Slow runs at month-end due to 4–5× volume (expected, not an anomaly)
- Missing runs (no START)
- Dependency breaks (invoicing runs after billing failed)
- Bulk failures of one order type (e.g. EXPIRY)

## Questions this project answers
- Did the billing job complete, and how long did it take?
- If it was slow, was that due to volume or something else?
- Did any other jobs fail, and why?
- Did month-end orders go through? Did failures happen at validation, or are orders stuck in processing?
- Did any renewals or expiries fail?