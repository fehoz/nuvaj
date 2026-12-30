# jirud design notes

These design notes explain why jirud keeps its secret audit report sorted, small and free of runtime dependencies.

Scope: secret audit for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- .env files have no single standard for quoting or escaping, so the parser treats that case explicitly.
