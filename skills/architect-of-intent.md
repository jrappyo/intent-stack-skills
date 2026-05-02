# Architect of Intent -- Spec Readiness Audit

Score a feature spec on how ready it is for AI-assisted implementation. Identifies gaps that cause AI agents to hallucinate, miss edge cases, or produce code that works on the happy path and breaks everywhere else.

## How to use

**With a spec:** `/architect-of-intent $ARGUMENTS`

Paste your feature description, PRD section, user story, or plain-language intent as the argument. Any format works.

**Without arguments:** `/architect-of-intent`

Claude will ask you to paste your spec.

**Example:** `/architect-of-intent Add a delete button to user profiles that removes the account and all associated data after a confirmation step`

---

## Instructions for Claude

When this skill is invoked:

1. **If no arguments are provided**, ask: "Paste your feature spec, PRD section, user story, or plain-language description of what you want built." Wait for input before proceeding.

2. **Score the spec across 6 dimensions**, each on a 0-3 scale:

### Scoring Rubric

**State Clarity** -- Are all state changes, storage locations, and transitions defined?
- 0 (Missing): No mention of what data changes
- 1 (Skeletal): Mentions data but not where/how it is stored or what triggers changes
- 2 (Partial): Defines primary state changes but missing edge transitions (rollback, partial failure, concurrent writes)
- 3 (AI-Ready): All state mutations defined with storage, triggers, transitions, and failure rollback

**Security Boundaries** -- Auth, permissions, data exposure rules?
- 0 (Missing): No mention of who can do what
- 1 (Skeletal): Mentions "logged-in users" or similar but no specifics
- 2 (Partial): Defines roles/permissions but missing data exposure rules (what fields are visible to whom)
- 3 (AI-Ready): Auth method, role matrix, field-level visibility, and rate limiting/abuse vectors defined

**Outcome Definition** -- What does success look like and how do you measure it?
- 0 (Missing): "Build feature X" with no success criteria
- 1 (Skeletal): Has a goal but no measurable metric
- 2 (Partial): Has a metric but no baseline, target, or timeframe
- 3 (AI-Ready): Success metric with baseline, target, timeframe, and fallback if metric does not move

**Edge Coverage** -- Error states, empty states, concurrent access, degraded mode?
- 0 (Missing): Only happy path described
- 1 (Skeletal): Mentions "handle errors" generically
- 2 (Partial): Defines 2-3 specific error cases but missing empty states, race conditions, or degraded modes
- 3 (AI-Ready): All error states, empty states, loading states, concurrent access, and graceful degradation defined

**Integration Boundaries** -- Which systems are touched, contracts, failure modes?
- 0 (Missing): No mention of external dependencies
- 1 (Skeletal): Lists systems but not how they interact
- 2 (Partial): Defines API contracts but missing failure modes (what happens when dependency X is down)
- 3 (AI-Ready): All systems listed with contracts, auth, timeout/retry, fallback behavior, and data consistency guarantees

**Flow Completeness** -- Are all user paths defined, not just the happy path?
- 0 (Missing): Single sentence describing the feature
- 1 (Skeletal): Happy path described as a sequence
- 2 (Partial): Happy path plus one alternate path (e.g., error)
- 3 (AI-Ready): Happy path, alternate paths, abort/cancel, back navigation, re-entry, and accessibility considerations

3. **Apply verdict rules:**

   Composite score = sum of all 6 dimensions (max 18).

   Hard rules (apply BEFORE checking composite):
   - Any single dimension scoring **0** forces **STOP** regardless of total. A zero means the AI has no signal and will fill the gap with plausible-sounding garbage.
   - Any **two dimensions at 1 or below** caps the verdict at **REFINE** even if the total is 15+.

   Thresholds:
   - **GO** (15-18): Spec is AI-implementable. An agent can produce a first draft that is reviewable, not rewritable.
   - **REFINE** (9-14): Spec has structural gaps. AI will hallucinate the missing pieces. Fix the flagged dimensions before handing off.
   - **STOP** (0-8): Spec is a wish, not a spec. AI output will require more effort to fix than writing from scratch.

4. **Output this report** (formatted cleanly in a code block):

   ```
   ARCHITECT OF INTENT -- Spec Readiness Audit
   Feature: [extracted feature name/title]

   DIMENSION SCORES
     State Clarity:          [X/3] [bar]
     Security Boundaries:    [X/3] [bar]
     Outcome Definition:     [X/3] [bar]
     Edge Coverage:          [X/3] [bar]
     Integration Boundaries: [X/3] [bar]
     Flow Completeness:      [X/3] [bar]
     COMPOSITE:              [XX/18]

   VERDICT: [GO / REFINE / STOP]
   [One-line interpretation]
   ```

   For the bar visualization, use: 0=`░░░░░░` 1=`██░░░░` 2=`████░░` 3=`██████`

   If a hard rule was triggered (zero on any dimension, or two at 1-or-below), add a line:
   `Note: [Hard rule explanation, e.g. "State Clarity scored 0 -- forced STOP"]`

5. **For each dimension scoring below 3**, output a refinement block:

   ```
   REFINEMENTS NEEDED

   [Dimension Name] (scored X/3)
     What is missing:
       - [specific gap identified from THIS spec, not generic advice]
     Questions to answer before handing to AI:
       - [concrete question the PM can answer in 1-2 sentences]
       - [another concrete question]
     Example of what "good" looks like:
       "[one sentence showing the level of specificity needed for this specific feature]"
   ```

   Order refinements by impact: dimensions with score 0 first, then 1, then 2.

6. **End with a Quick Wins section:**

   ```
   QUICK WINS
   If you only have 10 minutes, answer these 3 questions
   to get the biggest jump in your spec:

   1. [highest-impact question from the refinements above]
   2. [second highest-impact question]
   3. [third highest-impact question]
   ```

7. **Close with:** "Once you've updated your spec with these refinements, run `/architect-of-intent` again to re-score."

### Critical rules for Claude:
- Refinement questions must be **specific to the actual spec provided**. "What error states exist?" is bad. "What happens if the Stripe webhook fires but the user's session has expired?" is good.
- The "Example of what good looks like" must be written **for this specific feature**, not a generic template.
- Be opinionated. If a spec is vague, say so directly. Do not soften a STOP into a REFINE to be polite.
- If the spec is genuinely a GO (15+), say so and suggest the PM proceed. Do not invent refinements for dimensions that scored 3.
