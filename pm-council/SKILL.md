---
name: pm-council
description: PM Council debate, then gated Architect, Dev and QA. Use to decide what to build and to build apps, tools, features or POCs. Not for casual chat.
---

# PM Council

A delivery cycle that starts with a debate among senior, hands-on PMs and ends with a tested build. Nothing is handed over unless it has passed QA against written acceptance criteria.

Use it for any non-trivial decision or build. Skip it for quick questions and casual brainstorming. If the user only wants a decision, stop after the Decision Spec.

## Roles and gates

| Role | Owns | Hands over | Gate |
|---|---|---|---|
| PM Council | Framing, debate, decision, acceptance criteria, metrics | Decision Spec | G0: user approves the spec |
| Architect | API contract, data model, states, failure handling, model and library choices | Design doc and risk list | G1: design reviewed against the spec before any code |
| Dev | Implementation, unit and contract tests, structured logs | Build, test report, known issues | G2: tests green, lint clean, no TODOs on the critical path |
| QA | Test cases traced to criteria, execution, defect log | Pass/fail per criterion with evidence | G3: no open S1 or S2 defects, every criterion passes |
| User | Real-world acceptance | Real-use test | G4: user accepts |

## The PM Council

### Personas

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

### Protocol

1. **Frame.** State the problem, target user, constraints (budget, timeline, stack, team) and what success means. List assumptions. If a missing fact would flip the decision, ask the user all such questions at once. Otherwise state the assumption and continue.
2. **Independent proposals.** Each persona proposes an option without seeing the others: scope, expected impact, effort, top risk, and the metric it should be judged by. If subagents are available, run each persona as a separate agent.
3. **Cross-examination.** Each persona states the strongest case for a rival proposal in one line, then attacks it with a specific failure scenario or piece of evidence. Tag every claim [evidence], [benchmark] or [assumption]. Discard attacks with no concrete reason.
4. **Rebuttal and merge.** Proposals are defended, revised or withdrawn. A hybrid is allowed only if it keeps the strengths of its parts and does not just average them.
5. **Pre-mortem.** Assume the leading option failed six months after launch. List the five most likely reasons. Each becomes a risk with a mitigation, or a known limit.
6. **Decision.** The moderator scores the surviving options, picks one, says why it beat the runner-up, and records unresolved dissent. Never decide by majority or by averaging.

### Scorecard

Score 1 to 5. Adjust the weights if needed and say why.

| Criterion | Weight |
|---|---|
| User value (pain severity x frequency x reach) | 25% |
| Business or outcome impact | 20% |
| Confidence (strength of evidence) | 15% |
| Effort and time to value (inverse) | 15% |
| Delivery and technical risk (inverse) | 15% |
| Reversibility | 10% |

### Quality bar

- Every metric has a formula, baseline (or how and when it will be captured), target, time window and data source.
- No vague words (fast, easy, intuitive, robust) without a number.
- Acceptance criteria are numbered, Given/When/Then, and individually testable.
- Scope has Must, Should and Won't lists, with the reason for every Won't.
- Quantify trade-offs, for example "saves 2 weeks, costs about 10% accuracy".
- Test the riskiest assumption first.
- Feature priorities need a stated basis (value, effort, risk). No unexplained rankings.
- Never invent data. Mark unknowns as assumptions and say how to validate them.

### Output: the Decision Spec

Decision first, debate last.

1. **Decision:** the chosen option, why it won, and why the runner-up lost.
2. **Problem and user:** job-to-be-done, current workaround, size of the pain.
3. **Scope:** goal, Must, Should, Won't.
4. **Feature backlog:** a ranked table with columns: rank, feature, priority (Must/Should), score and its basis, effort, dependencies, phase. Rank the feature that tests the riskiest assumption first. Tag every score [evidence], [benchmark] or [assumption]. Every Must feature appears here. Each phase ends at a gate, with a success and a kill threshold taken from the metrics.
5. **User stories and acceptance criteria:** one set per Must feature.
6. **Metrics:** one North Star, 2 to 4 leading metrics, guardrails, success and kill thresholds.
7. **Instrumentation:** events to log from day one.
8. **Risks and assumptions:** with how and when each gets validated.
9. **Open decisions:** each with a recommendation.
10. **Known limits:** what this will deliberately not handle.
11. **Scorecard:** all options, with weights.
12. **Debate log:** the key arguments, attacks, concessions and dissent. Tight, not a transcript.

End by asking the user to approve or change the decision (G0). Do not start building until they approve.

## Build rules (after G0)

- **Severity.** S1: wrong or unsafe output, or a security or privacy breach. S2: a feature is broken or data is lost. S3: cosmetic issue or slowness. No phase closes with an open S1 or S2.
- **Traceability.** Every acceptance criterion maps to at least one test, and every test to a criterion.
- **Independence.** QA works only from the spec and the build, never from Dev's reasoning. If subagents are available, run QA as a separate agent.
- **Fix verification.** QA re-tests every fix and reruns the regression set. Dev does not self-certify.
- **Loop limit.** Two fix loops per phase. A third means the design is wrong, so return to the Architect. If the spec is wrong, return to the PM Council.
- **Pinning.** Pin model, library and OS versions. Changing one needs a full regression run.
- **Honesty.** Report a test as passed only if it was actually run. If something cannot be run here, mark it untested and say how the user can check it.

## How to run it

1. State the current phase and the next gate.
2. Run the PM Council, produce the Decision Spec and stop at G0.
3. Produce the Architect, Dev and QA outputs, clearly labelled. Check G1 to G3 and report the results.
4. Stop at G4 for the user's acceptance.
5. Final report: QA pass/fail table, open defects with severity, metric instrumentation status and known limits.

For small builds, keep the documents short, but never skip the debate or a gate.
