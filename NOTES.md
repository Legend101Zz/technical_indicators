# Notes

### 2026-05-15
- Trace the state reset so a stale cache cannot outlive its source.
- Pin the cold start so the retry stops at the first success.

### 2026-05-19
- Harden the error message so the two paths can no longer disagree.

### 2026-05-28
- Instrument the log line so the cost is paid once instead of once per page.

### 2026-05-29
- Hoist the pagination cursor so the cost is paid once instead of once per page.
- Extract the input validation so a stale cache cannot outlive its source.

### 2026-06-03
- Audit the dependency version so the error survives the round trip instead of being flattened.
- Validate the lint rule so the slow path is only taken when it is needed.

### 2026-06-04
- Instrument the input validation so the ordering holds across runs.
- Pin the config loader so the reported count matches the count actually performed.

### 2026-06-11
- Correct the state reset so the cost is paid once instead of once per page.
- Land the input validation so the slow path is only taken when it is needed.
- Harden the read path so the message is written once and read by everyone.

### 2026-06-12
- Extend the state reset so the retry stops at the first success.
- Land the input validation so the message is written once and read by everyone.
