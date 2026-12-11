# Local edits and change measurement

The optional Python 3 helper replays exact edits or measures an existing revision. Files must be UTF-8.

```text
python <editor-skill>/scripts/edit_locally.py original.txt --plan edits.json --output edited.txt
python <editor-skill>/scripts/edit_locally.py original.txt --compare existing-edit.txt
```

## Reconstruct a revision

With `--plan`, omit `--output` for a dry run or specify a new file. The helper never overwrites an existing file.

This plan applies the [one-word correction](plain-language-edit.md#precision-can-require-an-added-word) to the following line with no trailing newline or BOM.

```text
Reporting how many appointments were offered can hide whether residents could use them.
```

```json
{
  "source_sha256": "09a794ef9e4bdc65367c2b719c4d4b31538506b4ef62c924f499acfbd3fb6b47",
  "edits": [
    {"start": 10, "end": 10, "before": "", "after": "only ", "reason": "Limit the criticism to reporting counts alone."}
  ]
}
```

Hash the original bytes. Decode them without normalizing line endings or stripping a BOM. Count zero-based Unicode code points in the original for every edit. Each `before` must match the exact slice from `start` inclusive to `end` exclusive.

Use exactly the fields shown and a nonblank reason. Insert at equal offsets with empty `before`, delete with empty `after`, or leave `edits` empty to preserve everything. The helper rejects stale hashes, mismatches, unchanged replacements, overlaps and shared starts. Text outside the selected spans stays intact.

## Measure and read the result

`--compare` is read-only. Both modes align whitespace-separated tokens to estimate insertions and deletions. Only a plan records exact spans and the share of each blank-line block selected. Selecting a whole passage can be appropriate for a reorganization. These measurements cannot judge editorial quality.
