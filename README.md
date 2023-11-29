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
