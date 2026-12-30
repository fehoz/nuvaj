# zikam design notes

These design notes explain why zikam keeps its host count report sorted, small and free of runtime dependencies.

Goals: host count for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- IPv6 addresses have several valid textual forms for the same value, so the parser treats that case explicitly.
