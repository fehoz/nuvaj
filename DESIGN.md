# tuhoj design notes

These design notes explain why tuhoj keeps its analyze count report sorted, small and free of runtime dependencies.

Goals: analyze count for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Comments can hide parts of a statement from naive splitters, so the parser treats that case explicitly.
