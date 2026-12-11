# Final checks

For a rendered piece, inspect the export at its intended reading size. Compare any supplied layout reference and try links or controls the reader needs. Recheck affected sections after fixes.

## Check the text

Use the destination's counting convention. The optional read-only checker accepts UTF-8 files and uses the Python 3 standard library.

```text
python <skill>/scripts/check_text.py <draft.md> [--source <source.md>] [--contract <contract.json>] [--enforce-contract]
```

## Declare actual requirements

Supply a nonempty JSON object with just the applicable keys.

```json
{"protected_literals": [{"text": "required wording", "min_count": 1}], "max_words": 250, "max_growth_words": 0}
```

- `protected_literals` counts exact, case-sensitive, nonoverlapping occurrences of nonempty text anywhere in the file, even in quoted examples or code. The positive integer `min_count` defaults to 1.
- `max_words` caps whitespace-separated tokens in the raw file, including markup and code, excluding an initial UTF-8 BOM.
- `max_growth_words` caps draft words minus `--source` words. It requires the source. Both caps take nonnegative integers.

For a body-only limit, isolate that text in both files. Check placement, minimum length, and paragraph counts separately.

## Interpret the result

By default, exit 0 means the assessment ran. With `--contract` and `--enforce-contract`, exit 0 means the declared checks passed and 1 means a violation. Invalid input or invocation exits 2.

Read `contract_enforcement` separately from the advisory findings on repeated paragraphs, unfinished markers, simple Markdown anchors, and numeric changes against a source. Check individual statuses for unavailable scans. Matching numbers can hide a change from minutes to hours.

Use `input.sha256` to identify the checked bytes. Recheck any changed text in the final deliverable.
