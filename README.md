# The Intent Stack — Skills Package

Seven gates between a raw idea and the first line of AI-generated code. Each gate is a Claude Code skill that pressure-tests your work before an AI agent touches it.

## The Gates

| Gate | Skill | Question |
|------|-------|----------|
| 01 | `ideation-cost-wizard` | What will this cost? |
| 02 | `ai-profit-auditor` | Should we build this? |
| 03 | `spec-drafter` | What exactly are we building? |
| 04 | `spec-auditor` | Should we build all of this now? |
| 05 | `architect-of-intent` | Is this spec AI-ready? |
| 06 | `build-auditor` | Did the agent build the right thing? |
| 07 | `signal-reader` | Is it working? Are we learning? |

## Installation

1. Copy all `.md` files from the `skills/` folder into your Claude Code commands directory:

   ```bash
   cp skills/*.md ~/.claude/commands/
   ```

2. Restart Claude Code or open a new conversation.

3. Run any gate with a slash command:

   ```
   /ideation-cost-wizard Your feature idea goes here
   /ai-profit-auditor
   /spec-drafter Your raw idea goes here
   /architect-of-intent Paste your spec here
   ```

## How to Use

**Start with Gate 01.** Paste your feature idea and let the cost wizard estimate AI, infrastructure, and build costs.

**Then Gate 02.** Feed the cost profile into the profit auditor to determine if the economics clear the 3x Value Rule.

**Then Gate 03.** Feed your idea into the spec builder. It produces a structured spec designed to maximize scores when fed into the downstream gates.

**Run the remaining gates in order.** Each gate reads the output of the previous one. The system is designed to be sequential — skip a gate and you lose the compounding precision.

**Gate 07 feeds back to Gate 01.** After launch, run signal-reader against your original spec's metrics. The verdict tells you whether to scale, hold, investigate, or pause — and generates a new Gate 01 input for the next iteration.

## Requirements

- Claude Code (CLI or IDE extension)
- An active Anthropic API subscription or Claude Pro/Max plan

## License

MIT — free to use, modify, and distribute. See LICENSE file.

## Hosted App

Want the fully managed experience? The Intent Stack App runs all seven gates in your browser with run history, analytics, and team collaboration. No local setup required.

Visit isocreature.com/intent-stack for details.

---

Built by Iso Creature. isocreature.com
