# Idea Index Fields

`templates/idea-index.json` is a lightweight sidecar for indexing and automation. It does not replace `ideas/<slug>.md`.

Keep it valid JSON. Do not add comments to the JSON file.

## Required Fields

| Field | Type | Description |
|---|---|---|
| `slug` | string | File-safe idea identifier matching `ideas/<slug>.md`. |
| `name` | string | Human-readable idea name. |
| `status` | string | One of `needs-evidence`, `sharpened`, `kill-test-ready`, `testing`, `killed`, or `validated`. |
| `current_shape` | string | The current narrowed version of the idea. |
| `updated` | string | Last update date in `YYYY-MM-DD` format. |
| `research` | object | Paths to supporting research files for this idea. |

## Optional But Recommended Fields

| Field | Type | Description |
|---|---|---|
| `original_belief` | string | The user's initial idea before sharpening. |
| `riskiest_assumption` | string | The assumption most likely to kill or reshape the idea. |
| `next_action` | string | The next concrete action or test. |

## Research Object

Use these keys even when the files do not exist yet:

```json
{
  "evidence": "research/<slug>/evidence.md",
  "alternatives": "research/<slug>/alternatives.md",
  "market": "research/<slug>/market.md",
  "pivots": "research/<slug>/pivots.md"
}
```

## Rules

- Keep values short enough to scan.
- Do not duplicate the full idea log.
- Do not put evidence tables or long quotes here.
- Update this file whenever the idea status, current shape, riskiest assumption, next action, or updated date changes.
