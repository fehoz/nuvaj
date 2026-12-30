# lagup design notes

These design notes explain why lagup keeps its ini watch report sorted, small and free of runtime dependencies.

Goals: ini watch for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Multi-line values need quotes and are often mishandled, so the parser treats that case explicitly.
