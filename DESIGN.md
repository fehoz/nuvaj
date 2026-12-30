# givud design notes

These design notes explain why givud keeps its ragged stats report sorted, small and free of runtime dependencies.

Scope: ragged stats for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Empty trailing columns change the field count per row, so the parser treats that case explicitly.
