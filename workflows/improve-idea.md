# Workflow: Improve Idea

Use this workflow when the user says `improve <idea>`, "make this stronger", "give me better versions", or wants alternate versions of an existing idea without fully pivoting away.

## Goal

Generate a few stronger versions of the current idea based on known weaknesses.

Improvement is not a generic idea list. Each improved version must preserve the core subject and target a named weakness.

## Reads

Always read:

```text
SKILL.md
templates/idea-log.md
templates/idea-index.json
templates/idea-index-fields.md
```

Read if they exist:

```text
ideas/<slug>.md
ideas/<slug>.json
research/<slug>/evidence.md
research/<slug>/alternatives.md
research/<slug>/market.md
research/<slug>/pivots.md
```

If no idea log exists, first use enough of:

```text
workflows/sharpen-idea.md
```

## Writes

Always write or update:

```text
ideas/<slug>.md
ideas/<slug>.json
```

Write if the improvement rationale becomes long:

```text
research/<slug>/pivots.md
```

## Entry Conditions

Prefer an existing `ideas/<slug>.md`. If no log exists, run enough of `workflows/sharpen-idea.md` to create:

- a current shape
- an assumption ledger
- at least 1 weakness, contradiction, unknown, or named alternative

## Steps

### 1. Load State

Read:

```text
ideas/<slug>.md
ideas/<slug>.json
research/<slug>/evidence.md
research/<slug>/alternatives.md
research/<slug>/market.md
research/<slug>/pivots.md
```

Only read files that exist.

### 2. Name The Weaknesses

List the 1-3 weaknesses that most constrain the current idea.

Weaknesses must come from the idea log, assumptions, contradictions, alternatives, or missing evidence. Do not invent a weakness just to make a prettier idea.

### 3. Preserve The Core

State the idea's preserved core:

```text
This should still be about <user / pain / workflow / insight>.
```

If the core is not worth preserving, use `workflows/pivot-idea.md` instead.

### 4. Generate Improvement Options

Generate exactly 3 options:

| Option | Scale | What changes | What stays | Weakness targeted | Tradeoff | First test |
|---|---|---|---|---|---|---|
| 1 | small reframe |  |  |  |  |  |
| 2 | medium reshape |  |  |  |  |  |
| 3 | big rethink |  |  |  |  |  |

Scales:

- **small reframe** — same user and workflow, clearer wedge or promise
- **medium reshape** — changes one major variable such as audience, workflow moment, buyer, or distribution path
- **big rethink** — preserves the core insight but changes the product/service shape

Each option must include a concrete first test that can be attempted within <=2 weeks and <=$100.

### 5. Pick Or Defer

Pick one improved current shape only if there is a clear reason. Otherwise leave the current shape unchanged and mark the idea `needs-evidence`.

Explain:

- which weakness the chosen option targets
- what tradeoff it accepts
- what evidence would make another option better

### 6. Update Files

Update `ideas/<slug>.md`:

- Current Shape, if changed
- Improvement Options
- Assumption Ledger, if assumptions changed
- Riskiest Assumption, if changed
- Kill Test, if ready
- Decision History
- Updated Belief
- Conversation Log

Update `ideas/<slug>.json` using `templates/idea-index.json`.

If the improvement rationale becomes long, write notes to `research/<slug>/pivots.md`; otherwise keep it in the idea log.

## Done Means

- Exactly 3 improvement options are present.
- Each option targets a named weakness.
- The original subject is preserved.
- `ideas/<slug>.md` is updated.
- `ideas/<slug>.json` is updated.
