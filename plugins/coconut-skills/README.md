# coconut-skills

The umbrella plugin for skills that work with [Coconut](https://docs.coconut.dev) — a platform for provisioning AI agent VM instances. Each instance ships with the `nut` CLI and a `.nut/` directory; skills in this plugin help you author and run automation on top of that surface.

## Skills included

- **`coconut-skills-creator`** — a meta-skill that turns a plain-English goal or rough step list into a well-formed `SKILL.md` file you can install on a Coconut instance. It handles frontmatter, references, and the right `nut` subcommand patterns so the resulting skill is executable as-is.

## How it works

Once installed, the skill auto-triggers when you describe Coconut automation work in a Claude Code session. See [`skills/coconut-skills-creator/SKILL.md`](./skills/coconut-skills-creator/SKILL.md) for the full skill definition and trigger conditions.

## Install

See the [repo root README](../../README.md) for installation instructions.
