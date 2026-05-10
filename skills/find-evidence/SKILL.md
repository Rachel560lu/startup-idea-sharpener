# Skill: Find Evidence

Find supporting evidence for an idea or assumption.

## Sources

Use available local files first:

- `ideas/`
- `research/`

If the agent has web access, search public sources such as:

- GitHub issues/discussions
- Reddit threads/comments
- Hacker News
- Product Hunt / launch pages
- app reviews
- docs/changelogs
- public competitor pages

## Output

```md
## Evidence For

- [source, date] [source type] "quote or exact signal" — URL

## Coverage Gaps

- <what we still do not know>
```

Allowed source types:

```text
direct pain | workaround | competitor claim | proxy | speculation
```

## Rules

- Preserve URLs.
- Include a source type for every evidence item.
- Do not invent dates, quotes, traction, or competitors.
- If evidence is thin, say so plainly.
