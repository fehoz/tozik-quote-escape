# tozik-quote-escape design notes

These design notes explain why tozik-quote-escape keeps its quote escape report sorted, small and free of runtime dependencies.

Goals: quote escape for CSV files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Empty trailing columns change the field count per row, so the parser treats that case explicitly.
