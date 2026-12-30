# kiwig design notes

These design notes explain why kiwig keeps its slug stats report sorted, small and free of runtime dependencies.

Scope: slug stats for text strings, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Grapheme clusters, not code points, are what users see as characters, so the parser treats that case explicitly.
