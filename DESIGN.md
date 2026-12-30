# vucuz design notes

These design notes explain why vucuz keeps its bogon report report sorted, small and free of runtime dependencies.

Goals: bogon report for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- 4-byte ASNs can be written as plain integers or in asdot notation, so the parser treats that case explicitly.
