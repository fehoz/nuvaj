# fiwoc design notes

These design notes explain why fiwoc keeps its missed watch report sorted, small and free of runtime dependencies.

Goals: missed watch for cron schedules, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Time zones must be explicit or the host clock decides, so the parser treats that case explicitly.
