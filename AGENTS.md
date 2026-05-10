# Startup Idea Sharpener — Agent Instructions

Read `SKILL.md` first. It is the canonical workflow contract.

## Default Behavior

Startup Idea Sharpener is an **idea sharpener**, not a report generator.

Route the user's intent before choosing a workflow:

| User intent | Trigger examples | Workflow |
|---|---|---|
| Sharpen a specific idea | `sharpen <idea>`, "I want to build X", "is this idea worth testing?" | `workflows/sharpen-idea.md` |
| Improve a weak idea shape | `improve <idea>`, "make this stronger", "give me better versions" | `workflows/improve-idea.md` |
| Improve or redirect a weak idea | `pivot <idea>`, "this scored poorly", "what should I change?", "this is not working" | `workflows/pivot-idea.md` |
| Resume or summarize an idea | "what did we conclude about X?", "return to X" | `workflows/conclude-idea.md` |

When the user says `sharpen <idea>`, "I want to build X", or returns to an idea log for more sharpening, follow:

```text
workflows/sharpen-idea.md
```

The agent's job is to make the idea narrower, more honest, and more testable.

## Rules

- Keep the user's idea as the subject.
- Restate the idea as a testable bet.
- Maintain an assumption ledger.
- Search for contradictions and existing alternatives.
- Do not give fake certainty or objective scores.
- End with one current state: `needs-evidence`, `sharpened`, `kill-test-ready`, `testing`, `killed`, or `validated`.
- Write the result to `ideas/<slug>.md`.
- Write or update lightweight index metadata in `ideas/<slug>.json`.
- Put durable supporting material in `research/<slug>/` when it would make the idea log noisy.

## Workspace Map

- `workflows/` — orchestration specs
- `skills/` — reusable agent moves
- `templates/` — log templates
- `ideas/` — primary output
- `research/` — durable evidence, alternatives, market notes, and pivot notes
