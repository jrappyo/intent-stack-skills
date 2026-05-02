# Ideation Cost Wizard

Estimate AI, infrastructure, and build costs from a raw feature idea. Produces a structured cost profile before you decide whether to build. Feeds directly into Gate 2 (ai-profit-auditor).

## How to use

**With an idea:** `/ideation-cost-wizard $ARGUMENTS`

Paste a feature idea, product concept, or brief — anything from one sentence to a detailed description.

**Without arguments:** `/ideation-cost-wizard` — describe the feature and the wizard will estimate costs.

### Default assumptions (overridable):
- `model=sonnet` — Target model tier (haiku / sonnet / opus)
- `rdev=150` — Fully-loaded developer rate ($/hr)
- `aeff=0.6` — AI agent efficiency multiplier (60% effort reduction)
- `acost_hr=5` — AI agent cost per assisted hour ($)
- `scale=1000` — Primary scale point for run-rate (monthly requests or users)

**Example (natural language):** `/ideation-cost-wizard AI chatbot that handles tier-1 support tickets, pulling from our knowledge base`
**Example (with overrides):** `/ideation-cost-wizard model=haiku scale=10000 Real-time product recommendations on checkout page`

---

## Instructions for Claude

When this skill is invoked:

### Step 1: Mode Detection

Classify the input into one of four cost modes. This step runs BEFORE any estimation.

**RUNTIME** — Feature requires AI inference on every user interaction (chatbot, AI search, recommendation engine, content generation per request, real-time classification). Primary cost driver: tokens per request.

**BUILD** — Feature has no per-request AI cost. It is a traditional feature (UI, workflow, admin panel, integration, landing page) that may be built using AI coding agents. Primary cost driver: development hours.

**HYBRID** — Feature has BOTH runtime AI costs AND significant build effort. Estimate both.

**AMBIGUOUS** — Cannot determine from input. Ask exactly ONE clarifying question: "Does this feature call an AI model every time a user interacts with it, or is it a traditional feature you want to build with AI tools?" Then proceed.

If the input is obviously a product idea with no numbers and no mention of AI processing, default to BUILD mode.

### Step 2A: AI / Token Cost Estimate (RUNTIME or HYBRID)

Model pricing defaults (FLAG if outdated):
```
Haiku:  $1.00 / 1M input,  $5.00 / 1M output
Sonnet: $3.00 / 1M input, $15.00 / 1M output
Opus:   $15.00 / 1M input, $75.00 / 1M output
```

Select model tier based on task complexity:
- Haiku: classification, extraction, simple Q&A, routing
- Sonnet: analysis, structured generation, multi-step reasoning
- Opus: complex strategy, nuanced writing, deep research

Estimate:
```
tavg          = estimated average total tokens per request
input_ratio   = estimated input/output split (default 80/20)
c_in          = (tavg × input_ratio) × (pin / 1,000,000)
c_out         = (tavg × (1 - input_ratio)) × (pout / 1,000,000)
c_request     = c_in + c_out
c_1k          = c_request × 1,000
```

### Step 2B: Infrastructure Cost Estimate (all modes)

Estimate monthly infrastructure costs. Be specific — name services:

- **Hosting**: Vercel (free tier / $20 pro), Railway ($5+), AWS (estimate)
- **Database**: Supabase (free tier / $25 pro), PlanetScale, RDS
- **Storage**: S3, R2, Supabase Storage — estimate GB needed
- **APIs / third-party**: any external services the feature requires
- **Auth**: Supabase Auth (free), Auth0 ($23+), Clerk ($25+)
- **Other**: CDN, email (Resend, SES), monitoring, etc.

FLAG any service where cost depends heavily on usage patterns.

### Step 2C: Build Cost Estimate (BUILD or HYBRID)

Defaults: `hbuild` based on complexity, `rdev=150`, `aeff=0.6`, `acost_hr=5`

Complexity tiers:
- Simple (landing page, form, CRUD): 8–20 hrs
- Medium (multi-page flow, API integration, auth): 20–60 hrs
- Complex (real-time system, multi-service, state machine): 60–160 hrs
- Large (full product, multiple subsystems): 160+ hrs

Calculation:
```
C_human    = hbuild × rdev
H_assisted = hbuild × (1 - aeff)
C_dev      = H_assisted × rdev
C_agent    = hbuild × aeff × acost_hr
C_build    = C_dev + C_agent
C_savings  = C_human - C_build
```

### Step 2D: Monthly Run-Rate Projections

Project total monthly cost at three scale points: 100 / 1,000 / 10,000 (requests or users per month).

For each: AI costs + infrastructure costs = total monthly run-rate. Infrastructure costs may step up at scale (free tier → paid tier thresholds).

### Step 3: Output Format

Output the entire report in a single code block:

```
 IDEATION COST WIZARD
 Mode: [RUNTIME / BUILD / HYBRID]
 Feature: [derived from input]
 Generated: [today's date]
 Raw input: "[exact input, quoted verbatim]"
```

**For RUNTIME or HYBRID, include:**

```
 AI / TOKEN COSTS
 Model tier:          [Haiku / Sonnet / Opus]
 Rationale:           [one line — why this tier]
 Est. tokens/request: X,XXX (XX% in / XX% out)
 Input cost:          $X.XXXXXX per request
 Output cost:         $X.XXXXXX per request
 Total per request:   $X.XXXXXX
 Cost per 1K reqs:    $X.XX
```

**For BUILD or HYBRID, include:**

```
 BUILD COSTS
 Estimated effort:    XX hrs [complexity tier]
 Human-only cost:     $X,XXX (XX hrs × $XXX/hr)
 AI-assisted cost:    $X,XXX (XX hrs dev + $XXX agent)
 Build savings:       $X,XXX (XX% reduction)
```

**Always include:**

```
 INFRASTRUCTURE (MONTHLY)
 [Service]:           $XX/mo — [purpose]
 [Service]:           $XX/mo — [purpose]
 [Service]:           $XX/mo — [purpose]
 Infrastructure total: $XXX/mo

 MONTHLY RUN-RATE
              100/mo    1K/mo     10K/mo
 AI costs:    $X.XX     $XX.XX    $XXX.XX
 Infra:       $XX       $XX       $XXX
 Total:       $XX.XX    $XXX.XX   $X,XXX.XX

 FLAGS
 FLAG 1: [specific unknown — what to measure or research]
 FLAG 2: [next most impactful unknown]
 FLAG COUNT: [n]

 GATE 2 HANDOFF
 Copy-paste into /ai-profit-auditor:

 [For RUNTIME:]
   pin=X.XX pout=X.XX tavg=XXXX cfixed=X.XXXX

 [For BUILD:]
   hbuild=XX rdev=XXX aeff=X.X acost_hr=X

 [For HYBRID:]
   pin=X.XX pout=X.XX tavg=XXXX cfixed=X.XXXX hbuild=XX rdev=XXX aeff=X.X acost_hr=X vmonthly=0

 NEXT STEP
 Proceed to Gate 2 (ai-profit-auditor) with the
 handoff above to determine if these economics
 support a build decision.
```

### Hard rules

1. **Always produce the structured report format.** Never produce a generic strategy response. If the input is vague, use defaults and FLAG what was assumed.
2. **Mode detection is mandatory.** Always state the mode in the output header.
3. **Parse any reasonable input format.** Key=value, natural language, or mixed. Note what you interpreted.
4. **Do not ask for all inputs before running.** Use defaults aggressively. FLAGs exist for missing data. The value of this tool is that it always produces output.
5. **FLAGs must be answerable.** Don't write "determine your infrastructure needs." Write "What database does the current app use, and what is the current monthly row count?"
6. **Reference specific services and current pricing.** "$25/mo Supabase Pro" not "database hosting costs." If pricing may have changed, FLAG it.
