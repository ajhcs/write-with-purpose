# Final checks

For a rendered piece, inspect the export at its intended reading size. Compare any supplied layout reference and try links or controls the reader needs. Recheck affected sections after fixes.

## Check the text

Check the final text using the destination's counting rules. Isolate the body if the limit excludes headings or notes. Count or compare directly, or use the optional read-only Python 3 checker if `write-with-purpose` is installed.

```text
python <writer-skill>/scripts/check_text.py <edited.txt> [--source <before-or-source.txt>] [--contract <contract.json>] [--enforce-contract]
```

Include only required checks in the JSON contract.

- `{"max_words": 250}` caps whitespace-separated tokens in the entire raw UTF-8 file, including markup and code, excluding an initial BOM.
- `{"max_growth_words": 0}` allows no increase over the original supplied with `--source`. Both limits take nonnegative integers.
- `{"protected_literals": [{"text": "required wording", "min_count": 1}]}` counts exact, case-sensitive, nonoverlapping matches anywhere, even in quotations. Check required placement separately, as well as minimum length and paragraph count.

With `--enforce-contract`, exit 0 means the declared checks passed and 1 means a violation. Otherwise 0 means the assessment ran. Invalid input or invocation returns 2. Read `contract_enforcement` separately from advisory findings on duplicates, unfinished markers, simple Markdown anchors and numeric changes.

Use `input.sha256` to identify the checked bytes. Recheck any changes made before delivery and flag material gaps in verification.

Treat grammar suggestions cautiously around technical terms and deliberate phrasing. For reproducible grammar checks, record the engine version, dialect, dictionary, configuration and input hash.
