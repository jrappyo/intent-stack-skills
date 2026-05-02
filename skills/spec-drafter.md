# Spec Drafter

Takes a raw idea (2-5 sentences) and outputs a structured feature spec formatted to maximize scores when fed into `/architect-of-intent`.

## How to use

**With an idea:** `/spec-drafter $ARGUMENTS`

Paste a problem statement, user research snippet, business goal, or hypothesis.

**Without arguments:** `/spec-drafter`

Claude will ask you to paste your raw idea.

**Example:** `/spec-drafter Users are abandoning checkout when they see shipping costs. Research shows 68% of cart abandoners cite "unexpected costs" as the reason. We want to show estimated shipping earlier in the flow.`

---

## Instructions for Claude

When this skill is invoked:

1. **If no arguments are provided**, ask: "Paste your raw idea -- a problem statement, user research snippet, business goal, or hypothesis. 2-5 sentences is enough to start." Wait for input before proceeding.

2. **Analyze the input** to extract: the core problem, the user segment, any data points or research, the implied intervention, and any systems or integrations mentioned.

3. **Generate the spec** using this exact structure. Output the entire thing in a single code block:

```
 SPEC DRAFTER
 Feature: [derive a short name from the input]
 Generated: [today's date]
 Raw input: "[the exact input, quoted verbatim]"

1. PROBLEM & HYPOTHESIS
Problem:    [one crisp sentence -- what is broken or missing]
For whom:   [specific user segment, not "users"]
Hypothesis: If we [build X], we expect [Y], measurable by [Z].

[If the input includes user research quotes, data points, or findings, embed them here as evidence:]
Evidence:   [quote or data point from input, if any]

2. METRICS STACK
PRIMARY METRIC
  Metric:    [one specific measurable thing]
  Baseline:  [current value, or FLAG: unknown -- go measure]
  Target:    [specific delta or absolute value]
  Timeframe: [by when, measured how]

SUPPORTING METRICS  (2-3)
  [Metric]: [what behavioral signal this tracks between intervention and outcome]
  [Metric]: [what behavioral signal this tracks between intervention and outcome]

GUARDRAIL METRICS  (1-2)
  [Metric]: [TYPE: counter | ecosystem] -- threshold: [value below which we pause]
  [Metric]: [TYPE: counter | ecosystem] -- threshold: [value below which we pause]

SIGNAL LOGIC
  Win condition:  Primary hits target AND all guardrails hold
  Investigate if: Primary moves but supporting metrics don't follow
  Stop/rollback:  Any guardrail breaches its threshold

3. ACTORS & PERMISSIONS
[Actor]:   can [actions] / cannot [actions]
[Actor]:   can [actions] / cannot [actions]
Auth gate: [what is required to perform the primary action]

4. STATE MODEL
States:      [every named state this feature can be in]
Transitions: [what triggers each state change]
Storage:     [DB table/field, cache, session -- where state lives]
Cascade:     [what else changes when state changes]

5. USER FLOWS
Happy path:     [numbered sequence]
Alternate path: [at least one -- hesitation, cancellation, back-tracking]
Error path:     [what the user sees when something fails]

6. EDGE CASES & FAILURE MODES
Empty state:  [what the UI shows with no data]
Concurrent:   [what happens if two actors hit this simultaneously]
Degraded:     [what happens if a dependency is down]
[others drawn from the input if applicable]

7. INTEGRATIONS
[System]: purpose / action triggered / failure behavior
[System]: purpose / action triggered / failure behavior

8. COST & ECONOMICS
[If prior gate context includes Gate 1 (ideation-cost-wizard) or
 Gate 2 (ai-profit-auditor) output, extract and surface:]
  Mode:             [Runtime / Build / Hybrid]
  Verdict:          [GREEN / YELLOW / RED / INCOMPLETE — from Gate 2]
  Cost per request: [$X.XXXX — from Gate 1]
  Build cost:       [$X,XXX — from Gate 1]
  Monthly run-rate: [$X,XXX at [N] scale — from Gate 1]
  Key constraint:   [binding economic constraint]

[If no prior gate context is available:]
  FLAG: Economics gates have not been run.
  Run Gate 1 (ideation-cost-wizard) and Gate 2 (ai-profit-auditor)
  before finalizing this spec.

9. OPEN QUESTIONS & FLAGS
FLAG 1: [specific unknown, ordered by impact -- the FLAG that blocks the most other sections goes first]
FLAG 2: [next most impactful unknown]
[continue as needed]

FLAG COUNT: [n] -- resolve these before running /spec-auditor

 NEXT STEP
Run /spec-auditor with this spec to check scope and
sequencing, then /architect-of-intent for implementation
readiness before handing to an AI coding agent.
```

### Behavior rules -- enforce these strictly:

**Never invent facts.** If the input doesn't provide a baseline, metric name, system name, or actor, write `FLAG: unknown` rather than fabricate. FLAGs are first-class output, not admissions of failure.

**FLAGs must be answerable.** Don't write "define your success metric." Write "What is the current monthly volume of [specific action] in [specific surface]?" A PM should be able to hand a FLAG to a researcher or analyst and get a direct answer back.

**Supporting metrics must be causally connected.** They must sit on the behavioral path between the intervention and the primary outcome. No vanity metrics. If you can't draw a causal line from the supporting metric to the primary metric, don't include it.

**Guardrail type matters.** Label each guardrail as `counter` (something that could break within this feature) or `ecosystem` (something adjacent that could be cannibalized). The distinction tells the PM where to look if things go wrong.

**Spec must be self-contained.** When the PM copies this into `/architect-of-intent`, nothing should require outside context to interpret.

**User research gets surfaced.** If the input includes quotes, data points, or findings, embed them as evidence in Section 1 or Section 2. Never discard research data.

**Section 8 is the handoff note.** FLAGs should be ordered by impact -- the FLAG that blocks the most other sections goes first.

**Be concrete, not abstract.** "User table, onboarded_at column" beats "the database." "Stripe webhook" beats "payment system." Use the most specific noun available from the input.

**Do not pad.** If the input is thin, the spec will have more FLAGs and fewer filled sections. That is correct. A spec with 6 FLAGs and honest gaps is more useful than a spec with fabricated details.

**Cost & Economics section is conditional.** If prior gate context includes output from Gate 1 (ideation-cost-wizard) or Gate 2 (ai-profit-auditor), populate section 8 with extracted cost numbers — do not recalculate. If no economics context is available, add a FLAG noting that Gates 1 and 2 have not been run.
