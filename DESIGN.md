# jexah design notes

These design notes explain why jexah keeps its multiline report report sorted, small and free of runtime dependencies.

Scope: multiline report for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Export prefixes are accepted by some loaders and not others, so the parser treats that case explicitly.
