# Workflow: Conclude Idea

Use this workflow when the user says "what did we conclude about <idea>?", "return to <idea>", or asks for the current state of an existing idea.

## Goal

Summarize the current idea state without restarting validation, inventing new evidence, or changing the idea log.

This is a read-first workflow. Only write files if the user explicitly asks to update the log or if the summary reveals a small metadata mismatch that can be corrected without changing the conclusion.

## Reads

Always read:

```text
SKILL.md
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

## Writes

Usually write nothing.

Only write when the user asks for an update or when repairing a small metadata mismatch:

```text
ideas/<slug>.md
ideas/<slug>.json
```

## Steps

### 1. Resolve The Idea

Compute the likely slug from the user's phrase. If multiple idea logs could match, list the candidates and ask one concise clarification question.

If no matching idea log exists, say that plainly and suggest `sharpen <idea>` to create one.

### 2. Load Current State

Read `ideas/<slug>.md` first, then `ideas/<slug>.json` if it exists.

Use research files only to clarify evidence, alternatives, pivots, or market notes already referenced by the idea log.

### 3. Summarize

Return a short, decision-focused summary:

```md
## Current State

- Status:
- Current shape:
- Original belief:
- Riskiest assumption:
- Main evidence for:
- Main evidence against:
- Existing alternatives that matter:
- Next action:
- What would change the conclusion:
```

### 4. Preserve Uncertainty

Do not upgrade confidence, mark an idea validated, or design a new test unless the user explicitly asks for more work.

If evidence is thin, say so.

### 5. Optional Repair

If `ideas/<slug>.json` is missing or stale compared with `ideas/<slug>.md`, ask before repairing it unless the user explicitly requested maintenance.

## Done Means

- The user can see the current state without reading the full log.
- No new claims were introduced without evidence.
- The idea's current status is clear.
- The workflow did not silently mutate the idea.
