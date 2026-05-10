# Workflow: Sharpen Idea

Use this workflow when the user says `sharpen <idea>`, "I want to build X", or returns to an existing idea log.

## Goal

Turn a vague startup idea into a narrower, more honest, testable wedge.

## Reads

Always read:

```text
SKILL.md
templates/idea-log.md
templates/idea-index.json
templates/idea-index-fields.md
skills/map-assumptions/SKILL.md
skills/find-evidence/SKILL.md
skills/find-contradictions/SKILL.md
skills/compare-alternatives/SKILL.md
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

## Writes

Always write or update:

```text
ideas/<slug>.md
ideas/<slug>.json
```

Write when supporting notes would make the idea log noisy:

```text
research/<slug>/evidence.md
research/<slug>/alternatives.md
research/<slug>/market.md
```

## Steps

### 1. Restate

Restate the idea as:

```text
You are betting that <specific user> has <specific pain/desire> often enough that <specific wedge> is worth testing.
```

If the idea is too broad, ask 1-2 clarifying questions.

### 2. Check Existing Log

Compute a short slug. If `ideas/<slug>.md` exists, read it and resume.

Also check for supporting files:

```text
ideas/<slug>.json
research/<slug>/evidence.md
research/<slug>/alternatives.md
research/<slug>/market.md
research/<slug>/pivots.md
```

Use supporting files as context, but keep the active judgment in `ideas/<slug>.md`.

### 3. Map Assumptions

Use `skills/map-assumptions/SKILL.md`.

The ledger must include:

- desirability
- workflow
- distribution
- feasibility
- competition

### 4. Find Evidence

Use `skills/find-evidence/SKILL.md`.

Find supporting evidence, source URLs, direct quotes, user segments, and coverage gaps.

If there are more than 3-5 useful source notes, write or update `research/<slug>/evidence.md` and summarize the implication in the idea log.

### 5. Find Contradictions

Use `skills/find-contradictions/SKILL.md`.

Search for why the idea might be unnecessary, rare, already solved, badly timed, or aimed at the wrong user.

### 6. Attack Alternatives

Use `skills/compare-alternatives/SKILL.md`.

Name tools, workflows, scripts, spreadsheets, agencies, manual workarounds, or platform features that could kill the idea.

If the alternatives list grows beyond the idea log table, write or update `research/<slug>/alternatives.md` and keep only the most decision-relevant alternatives in the idea log.

### 7. Sharpen

Generate 2-4 narrower versions. Pick the current shape and explain why.

### 8. Identify Riskiest Assumption

Choose the one assumption that would kill the idea if false.

### 9. Design Kill Test

Use `skills/design-kill-test/SKILL.md`.

Only proceed if the ledger has:

- at least 5 assumptions
- at least 1 contradiction or unknown
- at least 1 named alternative
- 1 clear riskiest assumption

### 10. Log

Write or update `ideas/<slug>.md` using `templates/idea-log.md`.

If supporting research files were created or updated, add references under the relevant sections of the idea log.

Write or update `ideas/<slug>.json` using `templates/idea-index.json`. Keep it as a compact index, not a second idea log.

## Done Means

- The idea log exists or is updated.
- The JSON sidecar exists or is updated.
- Any durable supporting research is stored under `research/<slug>/`.
- The assumption ledger is present.
- Contradictions and alternatives are present.
- The idea is either narrowed, killed, needs evidence, ready for kill test, testing, or validated.
