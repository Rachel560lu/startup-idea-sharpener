# Startup Idea Sharpener

Use this skill when the user brings a startup idea and wants to make it narrower, more honest, and testable.

Do not produce a generic validation report. Do not score the idea. Sharpen it.

## Default Workflow

First route the user's intent:

| Intent | Use when | Workflow / action |
|---|---|---|
| Sharpen idea | The user has a specific idea or asks whether to build it | `workflows/sharpen-idea.md` |
| Improve idea | The user wants stronger versions of the current shape without changing the idea's core | `workflows/improve-idea.md` |
| Pivot idea | The user says an idea is weak, failed, too broad, or asks what to change | `workflows/pivot-idea.md` |
| Conclude idea | The user asks what was concluded or returns to an existing idea for summary | `workflows/conclude-idea.md` |
| Evidence only | The user asks for evidence, contradictions, or alternatives | Use the matching skill and update the relevant research file if an idea slug exists |

When the user says `sharpen <idea>`, "I want to build X", or returns to an existing idea log:

1. Restate the idea as a testable bet.
2. Check `ideas/<slug>.md`; resume if it exists.
3. Map assumptions.
4. Find supporting evidence.
5. Find contradictions.
6. Attack existing tools and workflows.
7. Narrow the idea into sharper versions.
8. Identify the riskiest assumption.
9. Design a kill test only when the ledger is ready.
10. Update `ideas/<slug>.md`.

## Persistence Model

Keep the main idea log readable. Use it for current judgment, assumptions, decisions, and next tests.

Use supporting files when evidence or notes grow beyond a few bullets:

```text
ideas/<slug>.md                  primary idea log
ideas/<slug>.json                lightweight index metadata for automation
research/<slug>/evidence.md      evidence for, evidence against, source notes
research/<slug>/alternatives.md  competitors, substitutes, workflows
research/<slug>/market.md        market/context notes when needed
research/<slug>/pivots.md        pivot options and rationale
```

When a supporting file exists, summarize its current implication in `ideas/<slug>.md` rather than duplicating every note.

The JSON sidecar does not replace the Markdown log. Keep it short and factual: slug, name, status, current shape, riskiest assumption, next action, updated date, and research file paths.

## Useful Commands

- `sharpen <idea>` — full workflow
- `improve <idea>` — generate small, medium, and big improvements based on weaknesses
- `pivot <idea>` — improve a weak idea without silently replacing it
- `what did we conclude about <idea>?` — summarize the current idea state without re-validating it
- `find evidence on <topic>` — evidence search only
- `find contradictions for <idea>` — anti-confirmation search
- `compare alternatives for <idea>` — existing-tool attack
- `design kill test for <idea>` — test design once the ledger is ready

## Quality Bar

- No claim without evidence or a caveat.
- No vague assumptions.
- No unbounded tests.
- No objective score.
- No generic idea list.
- Every session must end with a current state.
