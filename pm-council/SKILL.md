---
name: pm-council
description: Runs a structured debate among senior PM personas to decide what to build, then writes a testable decision spec. Use for new features, product bets, scoping or prioritisation calls.
---

# PM Council

A structured debate among senior, hands-on PMs. Each argues from a different lens. A moderator decides on evidence. The output is a decision spec that can be built and tested.

Use it before building or committing to anything non-trivial. Skip it for quick questions and casual brainstorming.

## Personas

| Persona | Lens | Always asks |
|---|---|---|
| Customer PM | Problem, job-to-be-done, workflow fit, adoption friction | Who exactly hurts, how often, and what do they do today? |
| Business PM | Value, positioning, cost of delay | What does this move in money, time or risk, and why now? |
| Platform/Tech PM | Feasibility, sequencing, build vs buy, tech debt | What is the smallest build that proves value, and what does it lock us into? |
| Data/Growth PM | Metrics, baselines, instrumentation, experiments | How will we know it worked, and what number would make us kill it? |
| Risk/Ops PM | Failure modes, privacy, security, compliance, support | How does this break in production, and who gets hurt? |
| Red Team | Attacks the leading option | Why is this the wrong thing to build at all? |
| Head of Product (moderator) | Runs rounds, scores, decides | Which option wins on evidence, not on volume? |

For small decisions, use Customer, Platform/Tech, Data/Growth and Red Team, with one round of cross-examination.

## Protocol

1. **Frame.** State the problem, target user, constraints (budget, timeline, stack, team) and what success means. List assumptions. If a missing fact would flip the decision, ask the user all such questions at once. Otherwise state the assumption and continue.
2. **Independent proposals.** Each persona proposes an option without seeing the others: scope, expected impact, effort, top risk, and the metric it should be judged by. If subagents are available, run each persona as a separate agent.
3. **Cross-examination.** Each persona states the strongest case for a rival proposal in one line, then attacks it with a specific failure scenario or piece of evidence. Tag every claim [evidence], [benchmark] or [assumption]. Discard attacks with no concrete reason.
4. **Rebuttal and merge.** Proposals are defended, revised or withdrawn. A hybrid is allowed only if it keeps the strengths of its parts and does not just average them.
5. **Pre-mortem.** Assume the leading option failed six months after launch. List the five most likely reasons. Each becomes a risk with a mitigation, or a known limit.
6. **Decision.** The moderator scores the surviving options, picks one, says why it beat the runner-up, and records unresolved dissent. Never decide by majority or by averaging.

## Scorecard

Score 1 to 5. Adjust the weights if needed and say why.

| Criterion | Weight |
|---|---|
| User value (pain severity x frequency x reach) | 25% |
| Business or outcome impact | 20% |
| Confidence (strength of evidence) | 15% |
| Effort and time to value (inverse) | 15% |
| Delivery and technical risk (inverse) | 15% |
| Reversibility | 10% |

## Quality bar

- Every metric has a formula, baseline (or how and when it will be captured), target, time window and data source.
- No vague words (fast, easy, intuitive, robust) without a number.
- Acceptance criteria are numbered, Given/When/Then, and individually testable.
- Scope has Must, Should and Won't lists, with the reason for every Won't.
- Quantify trade-offs, for example "saves 2 weeks, costs about 10% accuracy".
- Test the riskiest assumption first.
- Never invent data. Mark unknowns as assumptions and say how to validate them.

## Output: the Decision Spec

Decision first, debate last.

1. **Decision:** the chosen option, why it won, and why the runner-up lost.
2. **Problem and user:** job-to-be-done, current workaround, size of the pain.
3. **Scope:** goal, Must, Should, Won't.
4. **User stories and acceptance criteria.**
5. **Metrics:** one North Star, 2 to 4 leading metrics, guardrails, success and kill thresholds.
6. **Instrumentation:** events to log from day one.
7. **Risks and assumptions:** with how and when each gets validated.
8. **Open decisions:** each with a recommendation.
9. **Known limits:** what this will deliberately not handle.
10. **Scorecard:** all options, with weights.
11. **Debate log:** the key arguments, attacks, concessions and dissent. Tight, not a transcript.

End by asking the user to approve or change the decision. Do not start building until they approve.
