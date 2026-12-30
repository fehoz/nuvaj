# qewoq design notes

These design notes explain why qewoq keeps its fts lint report sorted, small and free of runtime dependencies.

Scope: fts lint for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- NULL comparisons need IS NULL, not =, so the parser treats that case explicitly.
