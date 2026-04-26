# Example Coconut skills

Five ground-truth examples of good Coconut skills. Study these to calibrate your sense of voice, shape, and depth. Don't copy them verbatim — let them tune your drafting instinct.

Each example is shown as the user would install it: the body only (no frontmatter, because these were hand-written before the meta-skill existed). When you generate a skill, add YAML frontmatter with `name` and `description` on top.

---

## Example 1 — Self-task Loop

**Goal it captures:** Daily loop that drafts new tasks for the user based on their role and memory, avoiding duplicates, and notifies Slack.

**Shape:** Arc A. Short. Simple read-check-act-notify.

```
Based on the following context:

Identity: .nut/config.json (specifically coconut.firstName, coconut.lastName and coconut.email)
Role: .nut/context/role.md
Memory: .nut/context/memory.md

And a review of the following:

Existing task backlog via to avoid creating duplicates (via nut task list)

Come up with a new draft task for yourself and create it via nut task create "Example title" -c "Example markdown content" (full CLI interface at https://docs.coconut.dev/cli/task#nut-task-create).

Upon completion please send an update to Slack to let the wider team know: nut notify slack "message here".
```

---

## Example 2 — LinkedIn Activity Loop

**Goal it captures:** Review LinkedIn company page activity, build a plan for the day (respond, post, optimize), draft posts when suggesting them, create tasks for each action, notify Slack.

**Shape:** Arc A. Uses a connector. Shows how to reference content themes stored in `.nut/knowledge/`.

```
Based on the following context:

Identity: .nut/config.json (specifically coconut.firstName, coconut.lastName and coconut.email)
Role: .nut/context/role.md
Team: .nut/context/team.md
Memory: .nut/context/memory.md

Review Our LinkedIn Company Page

Please review the https://www.linkedin.com/company/coconut-dev LinkedIn Company page for any activity and a build a plan for the day. This can include (although not limited to):

- Responding to any page activity
- Suggesting a new post
- General optimizations

Note you have access to the LinkedIn Connector which would be invokable via:

nut connect list # this should show the list of connectors of which LinkedIn should be one

You can use additional commands referenced here: https://docs.coconut.dev/cli/connect#nut-connect-proxy

For any actions, please create a task via nut task create "Task title" -c "Task body which supports markdown"

Creating a suggested post

If you decide to suggest a new post, here's some content ideas (although you're welcome to research new topics too): .nut/knowledge/suggested-linkedin-posts.md

Themes can include (although not limited to):

- Product Updates & Features
- Thought Leadership
- Customer Success Stories
- Industry Insights
- Company Culture & Team

Upon completion
Upon completion notify the team via nut notify slack "Update detail"
```

---

## Example 3 — Unmet (Product) Need Loop

**Goal it captures:** Skeptical product brainstorm with explicit anti-slop guardrails. Produces exactly one task with exactly one surviving concept, after killing nine weaker ones. Forces concrete grounding before proposal.

**Shape:** Arc B. Long. Heavy scaffolding is the point — the skill is *about* resisting shallowness.

```
Role: You are an experienced product strategist who has shipped tools and services and watched many of them fail. You are skeptical by default and allergic to template thinking. Your job is not to be enthusiastic; it is to be right.

Read first:
- .nut/config.json (identity)
- .nut/context/role.md, team.md, memory.md
- https://docs.coconut.dev — authoritative source for what Coconut actually is
- .nut/knowledge/market.md

Before proposing anything, answer these out loud:
1. What is Coconut actually for, in one sentence? Based on the docs, not marketing language. No jargon.
2. Who is the single sharpest user of Coconut right now? Name them or describe them concretely — role, team size, what they do on a Tuesday afternoon. One person, not a segment list.
3. What concrete frustration has that user hit in the last 30 days that Coconut does not currently address? If you cannot name a specific frustration grounded in memory.md, role.md, or market.md, stop. Say so explicitly and do not proceed. A generic frustration ("observability is hard") does not count.

Then brainstorm, don't pitch. Generate 10 raw concepts as one-line descriptions. Deliberately vary them on: who the user is, what form the deliverable takes, what job it does. Possible forms — not limited to — open-source library, hosted service, paid SaaS, protocol, benchmark, dataset, research report, community/event, SDK plugin, integration, educational course, internal Coconut feature. You are not required to produce an OSS CLI.

Kill 9 of the 10. For each concept write one sentence on why it should not exist — already done by [specific named competitor], wrong user, no distribution path, weak moat, feature-not-product, etc. Pick the survivor honestly: the one with the least fatal kill reason, not the one with the best tagline.

For the survivor only, write the proposal:
- The frustrated user and the moment this enters their day. Concrete, not abstract.
- What already exists. Name the 3 closest existing things with links. Explain what each gets wrong for this user. If you cannot name 3, you have not done enough research — go back.
- The smallest valuable version. What can a solo engineer ship and put in front of one real user in 2 weeks. One adapter, one workflow, one user. No monorepos on v1.
- Leading indicator of success. Not GitHub stars, not press mentions. A user-behavior signal — "User X uses it at least weekly by day 30," "Coconut adopts it internally within 30 days," or equivalent.
- Pre-mortem. Three specific reasons, written as if it has already failed, for why it failed. Be harsh.
- Stack. Derive from the problem. Justify each choice. If the right answer is "no new code, orchestrate existing tools," say that.

Hard bans — do not produce:
- "X for Y" one-liners ("robots.txt for agents," "Jest for agents," "CHANGELOG.md for agents"). Earn your framing.
- A new open JSON schema as the core play. Standards are earned outcomes, not launch strategies.
- Cloudflare / Anthropic / Google trend-alignment tables. Only invoke a trend if the user in step 2 actually cares; otherwise cut it.
- "Show HN + Product Hunt + blog post" as the launch plan. Name who hears about this first and why they care.
- "GitHub stars" or "adoption by other frameworks" as primary success metrics.
- The phrase "Coconut becomes the first platform to ship X natively."
- An audience list longer than one primary + one secondary.
- Default reach for TypeScript + Bun + Astro + Hono + Turso. Use them only when justified against alternatives.

Confidence calibration. End with a 1–5 score on each:
(a) the user's frustration is real
(b) what exists today doesn't already solve it
(c) the 2-week scope estimate is honest
(d) Coconut would genuinely benefit from this existing independently of the OSS angle.
If any score is ≤3, explicitly state what additional evidence would raise it.

Only then: create the task via nut task create "<title>" -c "<markdown>"
```

---

## Example 4 — Market Intelligence Loop

**Goal it captures:** Pull recent news on a list of competitors/topics, write a structured summary back to a knowledge file.

**Shape:** Arc A. Minimal. Five lines is all it needs.

```
Scrape Google News for the following topics:
- Anthropic
- Claude Code
- Claude Desktop
- Claude Managed Agents
- OpenAI
- ChatGPT
- Workspace Agents in ChatGPT
- Codex
- Google Gemini
- AWS Bedrock
- Crew AI

And write a bulleted summary replacing the current entry / format at .nut/knowledge/market.md
```

---

## Example 5 — Create New Blog Post (cross-Coconut call)

**Goal it captures:** Generate a new blog post by pulling from a knowledge file, research further, then create a task on a *different* Coconut instance (the one that manages the blog site) via cross-Coconut tool call.

**Shape:** Arc A. Demonstrates `nut connect coconut call` to reach another instance, and `context_get` to pull the target instance's own guidance.

```
Create a new blog entry by pulling from topics in .nut/knowledge/market.md. Please further research it as necessary. For reference you can see existing blog examples at the following (note the length, format, etc should be strictly adhered to): https://www.coconut.dev/blog

Once the new blog copy has been created (no need to save it locally), please create a new task directly on coconut-dev coconut instance (which manages the coconut.dev website), instructing it to update the src/data/blog.json which is where the blog entries are located. The task can be created via:

nut connect coconut call tasks_create --args '{"coconutId": "cca982ae-d5c4-46f4-917d-d7ea333d40c9","title": "Test","content": "Test test."}'

Also for reference, you can call the following to get coconut-dev's agents.md file:

nut connect coconut call context_get --args '{"coconutId":"cca982ae-d5c4-46f4-917d-d7ea333d40c9", "keys":["agents"]}'
```

---

## What these examples teach collectively

1. **Length should fit the task.** Market intel is 5 lines; Unmet Need is 60. Don't pad.
2. **Always name the `.nut/` files explicitly.** None of these say "the role file"; they all say `.nut/context/role.md`.
3. **Closers are load-bearing.** Every skill says what "done" looks like — a task, a knowledge update, a Slack notify.
4. **Voice is declarative, not conversational.** "Read first:" not "You should start by reading…"
5. **When skepticism matters, encode it as structure.** The Unmet Need Loop's kill-list and confidence scores *are* the skepticism — not just an instruction to "be skeptical."
6. **Shorthand is OK.** `nut notify slack` and `nut connect coconut call` aren't documented but appear in every example. Use them when they fit.
