# lerid design notes

These design notes explain why lerid keeps its dedup count report sorted, small and free of runtime dependencies.

Goals: dedup count for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Trace IDs may be hex, UUIDs or base64 depending on the tracer, so the parser treats that case explicitly.
