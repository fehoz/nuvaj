# limek design notes

These design notes explain why limek keeps its mac summary report sorted, small and free of runtime dependencies.

Goals: mac summary for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- 4-byte ASNs can be written as plain integers or in asdot notation, so the parser treats that case explicitly.
