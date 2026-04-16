# Expert Debate

A Claude Code skill for structured adversarial brainstorming using conflicting expert role personas.

Part of the [Liangyi](https://github.com/wenboxia/liangyi) skill family.

## What it does

Instead of asking AI for generic feedback, this skill forces two AI models to debate your idea from **opposing professional standpoints** — like having a security architect argue with a growth hacker about your product direction.

```
You describe idea → Pick two conflicting expert roles
→ Claude generates proposal as Role A (with deliberate bias)
→ Model B prompt auto-generated for Role B (independent, no context leak)
→ You compare, decide, and log your reasoning
```

## Install

```bash
npx skills add wenboxia/expert-debate
```

## Usage

```
/expert-debate "Build a real-time collaboration feature for our editor"
```

## Why not just ask for "pros and cons"?

Because "pros and cons" produces balanced, non-committal analysis. Expert roles produce **opinionated, biased proposals** that reveal real trade-offs. A security architect doesn't hedge — they say "this will get breached in 6 months." A growth hacker doesn't hedge — they say "ship it broken, fix it with data." The tension between these positions is where good product decisions live.

## No API required

Model B prompts are generated as copyable text. No API keys needed.
Gemini recommended; GPT, Qwen, Doubao, DeepSeek also work.

## Part of a family

| Skill | Purpose |
|-------|---------|
| **expert-debate** (this) | Adversarial brainstorm with role personas |
| [blind-review](https://github.com/wenboxia/blind-review) | Single-blind document audit |
| [doc-generator](https://github.com/wenboxia/doc-generator) | PRD + tech spec generation |
| [decision-log](https://github.com/wenboxia/decision-log) | Human decision tracking |
| [liangyi](https://github.com/wenboxia/liangyi) | Full orchestrator (all 4 combined) |

## License

MIT
