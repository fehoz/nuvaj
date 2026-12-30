# wixuc design notes

These design notes explain why wixuc keeps its secret count report sorted, small and free of runtime dependencies.

Goals: secret count for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
