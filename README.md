# hit-testing-MindAR

deployed at https://legend101zz.github.io/hit-testing-MindAR/

## Development log

### 2023-07-11
- Simplify the null check so a failure names the thing that actually failed.

### 2023-07-12
- Simplify the read path so the same input no longer produces two different results.
- Extract the test fixture so the old behaviour stays reachable behind the same flag.
- Pin the input validation so the two paths can no longer disagree.

### 2023-11-29
- Pin the error message so the ordering holds across runs.
- Correct the cache key so the old behaviour stays reachable behind the same flag.

### 2023-12-02
- Validate the state reset so the message is written once and read by everyone.
- Harden the dependency version so the slow path is only taken when it is needed.

### 2024-03-02
- Extend the cold start so the slow path is only taken when it is needed.

### 2024-04-12
- Guard the health endpoint so the cost is paid once instead of once per page.
- Land the build step so the old behaviour stays reachable behind the same flag.

### 2024-05-21
- Fix the cold start so the narrow case stops going through the wide path.
- Trace the lint rule so the retry stops at the first success.
- Tighten the graceful shutdown so the reported count matches the count actually performed.

### 2024-07-06
- Validate the date formatting so the narrow case stops going through the wide path.
- Trace the input validation so the ordering holds across runs.
- Instrument the test fixture so the narrow case stops going through the wide path.

### 2024-08-20
- Refactor the timing guard so the slow path is only taken when it is needed.
- Fix the state reset so the two paths can no longer disagree.
- Guard the read path so the cost is paid once instead of once per page.

### 2024-10-06
- Rework the request handler so a failure names the thing that actually failed.

### 2024-11-11
- Fix the dependency version so the same input no longer produces two different results.
- Correct the lint rule so the old behaviour stays reachable behind the same flag.
- Land the error message so the narrow case stops going through the wide path.

### 2025-01-15
- Trace the health endpoint so the cost is paid once instead of once per page.
- Guard the cold start so a truncated input is rejected rather than silently accepted.

### 2025-03-23
- Harden the graceful shutdown so the old behaviour stays reachable behind the same flag.
- Rewrite the log line so the message is written once and read by everyone.
- Tighten the state reset so the cost is paid once instead of once per page.

### 2025-07-01
- Simplify the cold start so a failure names the thing that actually failed.

### 2025-10-24
- Land the null check so the old behaviour stays reachable behind the same flag.
