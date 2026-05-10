# Startup Idea Sharpener

> Turn a vague startup idea into a narrower, more honest, testable wedge before you waste a weekend building it.

Clone the repo. Open it in Claude Code, Codex, Cursor, or any agent that can read local files. Bring one messy idea.

No setup. No API keys. No scoring theater.

Startup Idea Sharpener is a lightweight agent workflow pack for indie developers. It pressure-tests one idea at a time, maps assumptions, looks for contradictions, attacks existing alternatives, narrows the wedge, and designs a small kill test.

The point is not to make an idea sound impressive. The point is to make it easier to test.

## Who Is This For?

- Indie developers deciding what to build next
- Solo founders with one vague idea and limited time
- Side-project builders who want a kill test before coding
- Developers tired of generic "startup validation" answers
- Builders who want a local, file-based idea memory their agent can reuse

## Quickstart

1. Open this repo in Claude Code, Codex, Cursor, or another agent that can read local files.

2. Ask the agent to read the workflow contract:

```text
Read SKILL.md first, then follow the repo instructions.
```

3. Bring one idea:

```text
sharpen an AI resume filtering agent for small recruiters
```

Natural language works too:

```text
I want to build an app that helps indie hackers validate ideas before coding
```

The agent should create or update:

```text
ideas/<slug>.md
ideas/<slug>.json
```

If evidence or alternatives get long, the agent should also use:

```text
research/<slug>/
```

## Ways To Use It

### Sharpen

Use when you have a specific idea and want to know what is actually worth testing.

Say:

```text
sharpen <idea>
```

Output:

```text
ideas/<slug>.md
ideas/<slug>.json
```

### Improve

Use when the current idea is plausible but weak, broad, or poorly framed.

Say:

```text
improve <idea>
```

The agent generates small, medium, and big improvements based on known weaknesses.

### Pivot

Use when the current shape is not working and you want constrained alternatives without abandoning the original subject.

Say:

```text
pivot <idea>
```

Each pivot must preserve the core idea and change only 1-2 major variables.

### Conclude

Use when you want the current state without restarting validation.

Say:

```text
what did we conclude about <idea>?
```

The agent summarizes the existing idea log and supporting research without inventing new evidence.

### Evidence, Contradictions, Alternatives

Use these when you want one focused move instead of the full workflow:

```text
find evidence on <topic>
find contradictions for <idea>
compare alternatives for <idea>
```

## What Gets Saved

```text
ideas/
├── <slug>.md       # full idea log for humans
└── <slug>.json     # lightweight index for agents and automation

research/
└── <slug>/
    ├── evidence.md
    ├── alternatives.md
    ├── market.md
    └── pivots.md
```

The Markdown log is the source of truth. The JSON sidecar is intentionally small: status, current shape, riskiest assumption, next action, updated date, and research paths.

## Example

See:

```text
examples/ai-startup-onboarding-agent/
```

The example starts with:

```text
sharpen an AI onboarding agent for startups that reads internal docs, Slack history, and codebase context to help new hires ramp up faster
```

It narrows the idea from broad company search into a role-specific engineering ramp copilot for actively hiring startups, with citations, owner escalation, and a <=2 week kill test.

## Core Loop

```text
Bring Idea -> Restate -> Map Assumptions -> Find Evidence
-> Find Contradictions -> Attack Alternatives -> Sharpen -> Design Kill Test -> Log
```

## Statuses

Each idea ends in exactly one state:

```text
needs-evidence | sharpened | kill-test-ready | testing | killed | validated
```

## Quality Bar

- No claim without evidence or a caveat.
- No "already solved" claim without naming the tool or workflow.
- No vague assumptions; assumptions must be falsifiable.
- No kill test longer than 2 weeks or more than $100.
- No objective scores or fake precision.
- The agent must search for contradictions, not only support.
- The agent must narrow broad ideas before recommending action.
- The user's idea is the subject; the agent may sharpen it, but must not silently replace it.

## Important Files

```text
AGENTS.md                     Agent instructions
SKILL.md                      Canonical workflow contract
workflows/sharpen-idea.md     Main workflow
workflows/improve-idea.md     Improvement workflow for stronger versions
workflows/pivot-idea.md       Pivot workflow for weak ideas
workflows/conclude-idea.md    Summary workflow for existing idea logs
skills/                       Reusable agent moves
templates/idea-log.md         Idea log template
templates/idea-index.json     Lightweight JSON sidecar template
templates/idea-index-fields.md Field requirements for JSON sidecars
examples/                     Example inputs and outputs
ideas/                        Your sharpened idea logs
research/                     Durable evidence, alternatives, market notes, pivots
```
