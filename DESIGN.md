# demuk design notes

These design notes explain why demuk keeps its token watch report sorted, small and free of runtime dependencies.

Goals: token watch for checksums and digests, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Hex digests may be upper or lower case for the same value, so the parser treats that case explicitly.
