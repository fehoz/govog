# govog design notes

These design notes explain why govog keeps its ipv6 guard report sorted, small and free of runtime dependencies.

Scope: ipv6 guard for network identifiers, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Private and reserved ranges change slowly but do change (RFC 6890 and successors), so the parser treats that case explicitly.
