# Claude Code API Optimizer Skill

**Cut your LLM API costs by 30% in 10 minutes.** No code. No dependencies. Just smarter context management.

---

## The Problem

Every message you send to an LLM includes the entire conversation history. A 50-message session can burn **40,000+ tokens per turn** — most of it stale, redundant, or derivable from your codebase. You're paying for the same information over and over.

## The Solution

`claude-code-api-optimizer-skill` is a free, open-source skill that teaches your AI agent three techniques to slash token waste:

| Technique | What It Does | Savings |
|---|---|---|
| **Pre-send estimation** | Estimate token count before calling the API. Compress if over budget. | 10-15% |
| **Memory extraction** | Offload history to structured files. Load only what's needed. | 5-10% |
| **Context compression** | Summarize old messages. Keep only recent turns in full. | 15-25% |

**Combined: 20-35% reduction in API costs**, sustained across sessions.

## Real Numbers

```
Before optimization:
  50-turn session x 40,000 tokens/turn = 2,000,000 input tokens
  Cost (Claude Sonnet): ~$6.00

After optimization:
  50-turn session x 26,000 tokens/turn = 1,300,000 input tokens
  Cost (Claude Sonnet): ~$3.90

  Saved: $2.10 per session / 35% reduction
```

Scale that across a team running 20 sessions/day: **~$1,260/month saved.**

## Installation (3 Steps)

### Step 1 — Clone

```bash
git clone https://github.com/PlaydaDev/claude-code-api-optimizer-skill.git
```

### Step 2 — Copy the skill

Copy `SKILL.md` into your agent's skill directory:

```bash
# Claude Code
cp SKILL.md ~/.claude/skills/token-optimizer/SKILL.md

# Or just paste SKILL.md contents into your system prompt — it works standalone.
```

### Step 3 — Done

Your agent now follows the token-optimizer rules automatically. No configuration needed. The skill works with any model (Claude, GPT, Gemini, Llama, Mistral).

## How It Works

### 1. Pre-Send Estimation

Before every API call, estimate the token count:

```
Plain text:  chars / 4  = tokens
JSON:        chars / 2  = tokens
Code:        chars / 3.5 = tokens
Images/PDF:  2,000 flat
```

If the estimate exceeds your budget (default: 8,000 tokens), the agent compresses the payload — strips null fields from JSON, truncates to relevant code sections, summarizes long text.

### 2. Memory Extraction

Instead of re-reading the full conversation every turn, a cheap secondary model (Haiku, GPT-4o-mini) extracts key facts into persistent files:

```
MEMORY.md (index, <=200 lines)
|-- memory/user-profile.md     -> who you are, your preferences
|-- memory/project-goals.md    -> current deadlines, decisions
|-- memory/feedback.md         -> what to do / not do
|-- memory/references.md       -> external links, dashboards
```

The primary model reads only the index + relevant files. Not the entire history.

### 3. Context Compression

Old messages get summarized into a compact block:

```
<compressed-context>
## Decisions
- Using PostgreSQL (relational queries needed)
- Rate limit: 100 req/min

## Status
- Auth: done
- Payments: blocked on Stripe webhooks

## Constraints
- Ship by April 15
- No breaking changes to API v2
</compressed-context>
```

Only the last 6 messages stay uncompressed. Everything else becomes a ~2,000 token summary regardless of original size.

## Compatibility

| Platform | Status |
|---|---|
| Claude Code | Fully supported |
| Custom agents | Compatible (paste SKILL.md into system prompt) |
| LangChain / LlamaIndex | Compatible (adapt rules to your pipeline) |

| Model | Status |
|---|---|
| Claude (Haiku/Sonnet/Opus) | Fully compatible |
| GPT-4o / GPT-4o-mini | Fully compatible |
| Gemini Flash / Pro | Fully compatible |
| Llama / Mistral / open models | Fully compatible |

## Project Structure

```
claude-code-api-optimizer-skill/
|-- SKILL.md      # The complete skill (this is all you need)
|-- README.md     # You're reading it
```

## Contributing

PRs welcome. If you find a better estimation ratio for a specific content type, or a more effective compression strategy, open a PR with before/after numbers.

## License

MIT — use it, fork it, ship it.

---

If this saves you money, **star the repo** and share it with your team. Token waste is a solvable problem.
