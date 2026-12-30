# tofef design notes

These design notes explain why tofef keeps its slow guard report sorted, small and free of runtime dependencies.

Goals: slow guard for log files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- ANSI colour codes end up in files when a TTY is detected wrongly, so the parser treats that case explicitly.
