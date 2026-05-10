# Workflow: Pivot Idea

Use this workflow when the user says `pivot <idea>`, "this is not working", "what should I change?", or returns to a weak idea and wants a better version.

## Goal

Find the smallest honest change that improves the idea while preserving the user's original subject.

Do not silently replace the idea with an unrelated one. Do not score pivots. Do not generate a generic idea list.

## Reads

Always read:

```text
SKILL.md
templates/idea-log.md
templates/idea-index.json
templates/idea-index-fields.md
skills/design-kill-test/SKILL.md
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
research/<slug>/pivots.md
```

Write or update when the pivot changes evidence needs or alternatives:

```text
research/<slug>/evidence.md
research/<slug>/alternatives.md
```

## Entry Conditions

Prefer an existing `ideas/<slug>.md`. If no log exists, first run enough of `workflows/sharpen-idea.md` to create:

- a current shape
- at least 5 assumptions
- at least 1 contradiction or unknown
- at least 1 named alternative
- 1 riskiest assumption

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

Only read supporting files that exist.

### 2. Name The Problem

Identify why the current idea is weak:

- weak desirability
- poor workflow fit
- unreachable first users
- too expensive or slow to test
- already solved well enough
- wrong audience
- unclear wedge

Tie the weakness to a specific assumption, contradiction, alternative, or missing evidence.

### 3. Preserve The Core

State what must remain true for the pivot to still be the user's idea:

```text
The idea still has to be about <core user / pain / workflow / insight>.
```

If nothing worth preserving remains, recommend killing the idea instead of pivoting.

### 4. Generate Pivot Options

Generate 2-4 pivot options. Each option may change only 1-2 variables:

- audience
- use case
- workflow moment
- distribution path
- pricing / buyer
- feature wedge
- service vs product shape

For each pivot, include:

| Pivot | What changes | What stays | Which weakness it addresses | New risk introduced | First test |
|---|---|---|---|---|---|

### 5. Pick Current Shape

Choose one current shape only when there is a clear reason. Otherwise mark the state as `needs-evidence`.

Explain:

- why this pivot is more testable than the current shape
- what evidence would change the decision
- what tradeoff the pivot accepts

### 6. Update Ledger

Update or add assumptions for the chosen pivot. Keep old contradicted assumptions when they still explain why the previous shape weakened.

### 7. Design Or Defer Kill Test

Use `skills/design-kill-test/SKILL.md` only if the pivot has:

- 1 clear riskiest assumption
- a reachable first-user segment
- a test that can fail within <=2 weeks and <=$100

Otherwise, define the missing evidence needed before a kill test.

### 8. Log

Update `ideas/<slug>.md`:

- Current Shape
- Assumption Ledger
- Sharpened Versions
- Riskiest Assumption
- Kill Test, if ready
- Decision History
- Updated Belief
- Conversation Log

Also write or update:

```text
ideas/<slug>.json
research/<slug>/pivots.md
```

Use it for rejected pivot options, rationale, and tradeoffs that would make the main idea log noisy.

## Done Means

- The idea is not silently replaced.
- The pivot options are constrained and tied to known weaknesses.
- The current shape is updated or the idea remains `needs-evidence`.
- `ideas/<slug>.md` is updated.
- `ideas/<slug>.json` is updated.
- `research/<slug>/pivots.md` exists if more than one pivot option was considered.
