## 2024-05-22 - Pandas Apply vs Vectorization
**Learning:** The codebase relies heavily on pandas but uses `apply` for simple arithmetic, which is significantly slower than vectorization.
**Action:** Look for other `apply` usages in notebooks and convert them to vectorized operations where possible.
