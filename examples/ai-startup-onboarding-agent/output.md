# Idea Sharpening Log: AI Startup Onboarding Agent

Created: 2026-05-10
Updated: 2026-05-10
Status: kill-test-ready

Allowed status:
`needs-evidence | sharpened | kill-test-ready | testing | killed | validated`

Supporting research:
- Evidence: `research/ai-startup-onboarding-agent/evidence.md`
- Alternatives: `research/ai-startup-onboarding-agent/alternatives.md`
- Market notes: `research/ai-startup-onboarding-agent/market.md`
- Pivot notes: `research/ai-startup-onboarding-agent/pivots.md`

Index metadata:
- JSON sidecar: `ideas/ai-startup-onboarding-agent.json`

## Current Shape

You are betting that fast-growing startups have enough scattered context in docs, Slack, tickets, and code that new hires lose their first weeks asking repeated questions, and that a narrow onboarding copilot for one role can reduce ramp-up time.

The sharpest wedge is not "AI over all company knowledge." It is a role-specific onboarding agent for engineering or GTM hires that answers "how do things actually work here?" using curated docs, recent Slack decisions, and codebase context, with citations and escalation to named owners.

## Original Belief

Build an AI onboarding agent for startups that reads internal docs, Slack history, and codebase context to help new hires ramp up faster.

## Assumption Ledger

| ID | Category | Assumption | Status | Evidence | Counter-evidence | Next move |
|---|---|---|---|---|---|---|
| A1 | desirability | Startups with 20-150 employees feel new-hire ramp pain enough to test an onboarding agent in one team. | risky | Many vendors market AI onboarding, enterprise search, and internal knowledge assistants. | Startups may tolerate messy onboarding until hiring volume is high. | Interview 5 recent startup hires and 5 hiring managers about first-30-day blockers. |
| A2 | workflow | The first useful workflow is a role-specific 30-day copilot embedded in Slack, not a broad knowledge portal. | unknown | Slack-first work is common in startups, and onboarding questions happen in flow. | Existing tools already integrate with Slack and docs. | Concierge a Slack Q&A assistant for one function with manually curated sources. |
| A3 | distribution | The first 10 customers are reachable through founders/ops leads at startups hiring multiple people per quarter. | unknown | Startups with hiring bursts feel onboarding cost more acutely. | Security review and workspace access can block pilots even at small startups. | Ask for read-only access to a sanitized doc set instead of full Slack/code access. |
| A4 | feasibility | A small pilot can answer common onboarding questions with citations from docs, selected Slack threads, and repo READMEs without indexing the whole company. | supported | Enterprise search and knowledge-assistant vendors already connect to Slack, Google Drive, Confluence, GitHub, and other systems. | Slack history is noisy, stale, permissioned, and full of informal decisions. | Start with 50 curated questions and 5 source systems maximum. |
| A5 | competition | Existing enterprise search/onboarding tools do not solve startup-specific "tribal context plus role ramp" well enough for small teams. | risky | Glean, Guru, Dashworks, Sana, Trainual, Zavvy, and Notion AI overlap the broad job. | Broad incumbents can absorb this if the wedge is only Q&A over docs. | Narrow to one persona and one measurable onboarding outcome. |
| A6 | trust/security | Startups will allow an AI agent to access sensitive docs, Slack, and code if permissions, citations, and source boundaries are clear. | risky | Knowledge tools sell permission-aware search and source citations as core features. | Codebase and Slack access raise confidentiality, stale-answer, and hallucination risk. | Test with synthetic/sanitized context first; ask what access would be acceptable. |

## Evidence For

- [Glean, accessed 2026-05-10] [source type: competitor claim] Positions itself as enterprise AI search across company apps with permissions-aware answers. — https://www.glean.com/
- [Guru, accessed 2026-05-10] [source type: competitor claim] Markets AI enterprise search and knowledge management for employee answers and onboarding. — https://www.getguru.com/
- [Dashworks, accessed 2026-05-10] [source type: competitor claim] Offers AI workplace search across Slack, Google Drive, Jira, GitHub, Notion, Confluence, and other tools. — https://www.dashworks.ai/
- [Trainual, accessed 2026-05-10] [source type: competitor claim] Focuses on onboarding, training, SOPs, and company knowledge for small businesses. — https://trainual.com/
- [Sana, accessed 2026-05-10] [source type: competitor claim] Offers AI assistant and learning platform for company knowledge and onboarding workflows. — https://sanalabs.com/

## Evidence Against

- [Glean, accessed 2026-05-10] [source type: competitor claim] Broad workplace search already covers many connected knowledge sources. — https://www.glean.com/
- [Guru, accessed 2026-05-10] [source type: competitor claim] Knowledge management plus AI answers already targets onboarding and internal Q&A. — https://www.getguru.com/
- [Zavvy, accessed 2026-05-10] [source type: competitor claim] Employee onboarding automation and learning workflows already cover structured onboarding. — https://www.zavvy.io/
- [Notion AI, accessed 2026-05-10] [source type: workaround] Teams already using Notion can ask AI over their workspace knowledge. — https://www.notion.com/product/ai
- [Manual buddy system, common startup workflow] [source type: workaround] Assigning a buddy/manager and maintaining a checklist may be good enough for low hiring volume. — no single URL

## Existing Alternatives

| Alternative | What it solves | Why it might kill this idea | Remaining gap |
|---|---|---|---|
| Glean | Enterprise search and AI answers across workplace apps. | Strong incumbent for broad internal knowledge Q&A. | May be too broad/expensive for startups or weak on role-specific ramp tasks. |
| Guru | Knowledge base, AI answers, and onboarding support. | Already sells the "answers at work" and onboarding story. | Requires knowledge hygiene; may not extract informal Slack/code context well. |
| Dashworks | Slack-first AI search across many work apps. | Very close to "ask company context in Slack." | Startup onboarding could require guided first-30-day workflows, not just search. |
| Trainual | Structured SOPs, training, and onboarding. | Good enough if the company has stable processes. | Less useful for engineering/codebase and messy tribal context. |
| Sana / Zavvy | Learning and onboarding workflow platforms. | Own structured onboarding programs. | May not serve tiny startups or codebase-specific ramp questions. |
| Notion AI / Slack AI / Google Gemini for Workspace | Built-in AI over existing workspace content. | Platforms can absorb broad internal Q&A. | Cross-source, role-specific onboarding path may still be missing. |
| Human buddy + checklist | Cheap, trusted, high-context onboarding. | Good enough for small hiring volume. | Does not scale repeated questions or capture tribal knowledge. |

## Contradictions Found

| Assumption | Contradiction | Evidence URL | Severity | Implication |
|---|---|---|---|---|
| A5 | Broad enterprise search and knowledge assistants already exist. | https://www.glean.com/ | kills | Kill the generic "AI over all docs/Slack/code" version. |
| A2 | Slack-first workplace search is already available. | https://www.dashworks.ai/ | narrows | The wedge must be guided onboarding, not just search. |
| A6 | Accessing Slack and codebase context creates security, permissions, and stale-answer risk. | https://www.getguru.com/ | narrows | Start with curated sources, citations, and explicit owner escalation. |
| A1 | Startups with low hiring volume may not feel enough pain to buy. | https://trainual.com/ | weakens | Segment by hiring rate and team growth, not "all startups." |
| A4 | Internal docs are often incomplete; Slack context can be noisy or contradictory. | https://www.notion.com/product/ai | watch | Measure answer usefulness against recent hires, not demo neatness. |

## Sharpened Versions

1. Engineering ramp copilot: answers new engineer questions about architecture, deploys, local setup, ownership, and recent decisions using docs, GitHub, tickets, and selected Slack threads.
2. GTM ramp copilot: answers sales/support hires' questions about customers, positioning, pricing, CRM hygiene, and common objections using docs, calls, Slack, and CRM notes.
3. First-30-days onboarding path: generates a role-specific checklist, people map, and Q&A assistant from curated company sources.
4. Tribal-knowledge capture agent: watches repeated onboarding questions in Slack and turns answered threads into reviewed onboarding cards.

Current pick: Version 1. Engineering onboarding has measurable friction, codebase context is a sharper wedge, and the output can be tested with a small curated source set.

## Improvement Options

| Option | Scale | What changes | What stays | Weakness targeted | Tradeoff | First test |
|---|---|---|---|---|---|---|
| 1 | small reframe | Narrow from all startups to engineering teams hiring 2+ engineers per quarter. | AI onboarding remains. | Weak buyer urgency. | Smaller market. | Interview 5 engineering managers. |
| 2 | medium reshape | Make it a guided 30-day ramp plan plus Q&A, not only search. | Uses docs, Slack, and codebase context. | Platform competition. | More workflow design needed. | Concierge one ramp plan from sanitized sources. |
| 3 | big rethink | Build a "repeated questions to reviewed docs" tool for ops/eng leads. | Onboarding context remains. | Trust in AI answers. | Less magical for new hires. | Track repeated Slack questions for one team. |

## Pivot Options

| Pivot | What changes | What stays | Weakness addressed | New risk | First test |
|---|---|---|---|---|---|
| Engineering architecture explainer | Focus only on codebase and architecture context. | New-hire ramp remains. | Broad workplace search competition. | Competes with code assistants. | Generate architecture Q&A for one repo. |
| Onboarding analytics | Measures repeated questions and ramp blockers instead of answering them. | Startup onboarding remains. | Security/access barrier. | Less immediate user value. | Analyze one team's Slack/exported questions manually. |
| Manager copilot | Helps managers prepare onboarding plans and check-ins. | Faster ramp remains. | New hires may not trust bot answers. | HR tool crowding. | Draft 3 role-specific onboarding plans. |

## Riskiest Assumption

Startups will grant enough access to internal docs, Slack context, and codebase context for the agent to be useful before they see strong proof of value.

**Why this is the riskiest:**

The pain is plausible, but the product needs sensitive context to work. Without access, it becomes another generic onboarding checklist. With access, security, permissions, and stale-answer risks become the sales blocker.

**Current confidence:** low

## Kill Test

- Hypothesis: A startup engineering team hiring actively will let you run a sanitized-source onboarding copilot test and will judge it useful enough to continue.
- Method: Recruit 3 startups that hired or will hire an engineer within 60 days. Ask each for a sanitized source pack: onboarding docs, README/deploy docs, architecture notes, 10 recent decision threads, and 10 common new-hire questions. Build a manual/low-code Q&A bot or answer sheet with citations and owner escalation. Have a new hire or recent hire ask 20 real ramp questions.
- Timeline: <=2 weeks (deadline: 2026-05-24)
- Cost: <=$100
- Pass if: 2 teams provide sanitized context, each rates 15+ of 20 answers as useful or correctable, and at least 1 manager agrees to use it for the next hire or pay for a deeper pilot.
- Fail if: Teams refuse to provide context, answers are too stale/generic, or managers say buddy/checklist is enough.
- False-pass risks: Sanitized context is cleaner than real startup knowledge; managers like the demo but never use it with hires; answers avoid hard questions.
- False-fail risks: Wrong persona interviewed; source pack is too thin; pilot happens with a team not actively hiring.
- First action today: Write the 20-question engineering onboarding benchmark and ask 10 founders/engineering managers for a sanitized source-pack pilot.

## Test Outcome

- Result:
- Surprises:
- What this tells us about the riskiest assumption:

## Decision History

| Date | State | Decision | Why |
|---|---|---|---|
| 2026-05-10 | kill-test-ready | Narrow from broad AI onboarding agent to engineering ramp copilot for actively hiring startups. | Broad company-search tools already exist; role-specific ramp with citations and owner escalation is more testable. |

## Updated Belief

Do not build broad AI company search. Test whether actively hiring startups will share enough sanitized context for a role-specific engineering onboarding copilot to answer real ramp questions better than a buddy/checklist.

Current state: kill-test-ready

## Conversation Log

### 2026-05-10

- User proposed an AI onboarding agent for startups that reads internal docs, Slack history, and codebase context to help new hires ramp up faster.
- Evidence search found a crowded broad-knowledge category: Glean, Guru, Dashworks, Trainual, Sana, Zavvy, Notion AI, and platform-native AI.
- The idea shifted toward a role-specific engineering ramp copilot with citations and owner escalation.
