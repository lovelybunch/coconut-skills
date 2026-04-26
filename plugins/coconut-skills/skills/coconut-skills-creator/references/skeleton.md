# Coconut skill skeleton

This is the shape a generated Coconut skill should follow. It's a guideline, not a rigid template — let the user's goal dictate which sections belong.

## Frontmatter

```markdown
---
name: <kebab-case-name>
description: <1–2 sentences: what the skill does and when it should trigger. Be specific, not flowery.>
---
```

**Examples of good descriptions** (length, specificity):

- `Drafts a new self-task based on role and memory, skipping duplicates, and notifies Slack. Trigger on any recurring schedule that should surface fresh task ideas.`
- `Reviews LinkedIn company page activity and drafts response/post/optimization tasks. Use on the LinkedIn cadence, or when the user asks for a social check-in.`
- `Runs a skeptical product-strategist brainstorm for unmet user needs, killing 9 of 10 concepts and producing exactly one task. Use when the schedule wants rigorous product-opportunity thinking.`

Each description gives the runtime enough to route correctly without over-explaining.

## Body shape

Most Coconut skills follow one of two broad shapes — pick whichever fits the goal.

### Shape 1 — "Read context, then take action"

Good for: notification loops, simple scrapes, routine task creators.

```markdown
Based on the following context:

Identity: .nut/config.json (specifically coconut.firstName, coconut.lastName and coconut.email)
Role: .nut/context/role.md
Memory: .nut/context/memory.md
<other relevant files>

And a review of the following:

<what to check — existing tasks, knowledge files, external services>

<Main instruction in imperative voice. Be specific about what to produce.>

<If relevant: additional guardrails or content themes.>

Upon completion: <how to signal done — task create? Slack notify? Knowledge update?>
```

### Shape 2 — "Read context, reason hard, then take action"

Good for: strategic brainstorms, skeptical reviews, anything where you want the agent to *resist* producing a shallow output.

```markdown
Role: <Sharper role statement than just "you are an assistant". E.g., "You are an experienced X who has watched many Y fail. You are skeptical by default.">

Read first:
- .nut/config.json (identity)
- .nut/context/role.md, team.md, memory.md
- <relevant knowledge files>
- <relevant external URLs>

Before <proposing / drafting / recommending> anything, answer these out loud:
1. <First grounding question.>
2. <Second grounding question.>
3. <Third — "If you can't answer this concretely, stop.">

Then <main activity>:
<instructions for the actual work, including what to kill / filter / discard>

For the survivor only, write the proposal:
- <first required component>
- <second required component>
- ...

Hard bans — do not produce:
- <things the user has explicitly tired of>
- <common LLM failure modes>

<Optional: confidence calibration / pre-mortem / scoring.>

Only then: <nut task create or equivalent>
```

Shape 2 mirrors the Unmet Need Loop example. It's heavier; use it when shallowness would be a real failure.

## Closing moves

Every Coconut skill ends by taking an action. Common closers:

- **Create a task** (most common): `nut task create "<title>" -c "<markdown>"`
- **Update knowledge**: `nut knowledge update <filename>.md --file <path>` or `nut knowledge create "Title" --content "..."`
- **Notify Slack**: `nut notify slack "message"`
- **Cross-Coconut call** (rarer): `nut connect coconut call <tool_name> --args '<json>'`
- **Update a context file**: `nut context update <type> --file <path>` or `--content <text>`

Include the closer explicitly. A skill that does work but doesn't commit it to Coconut or announce it is half-finished.

Don't scaffold fallbacks for unknown shorthand commands — the runtime (Claude Code on the instance) handles unknown subcommands on its own. Just use the shorthand that fits.

## What to leave OUT

- **Setup instructions.** Skills assume `nut` is installed, `COCONUT_CALLBACK_TOKEN` is set, and connectors are authorized.
- **Error handling prose.** Trust the runtime agent to handle errors. Don't write "if the command fails, try X then Y then Z" — that's script thinking. A skill is a prompt.
- **Cadence / scheduling.** The scheduler decides when this skill runs, not the skill.
- **Cheerful preambles.** No "Hi! This skill will help you with…"
- **Meta-commentary on itself.** The skill doesn't describe what it is; it does what it does.
- **Fallback instructions for shorthand commands.** The runtime agent translates unknown shorthand to `nut connect proxy` on its own.

## Length

Most good Coconut skills are short — 10 to 30 lines of body. The Unmet Need Loop is longer because skeptical brainstorming genuinely needs more scaffolding. The Market Intelligence Loop is 5 lines because "scrape news, summarize, write to file" needs nothing more. Let the goal set the length.
