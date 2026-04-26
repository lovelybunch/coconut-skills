# `.nut/` directory reference

When `nut init` runs on a repo, it creates a `.nut/` directory. Generated skills reference files in this directory by path — know where things live.

```
.nut/
├── .gitignore         # controls what in .nut/ gets version-controlled
├── config.json        # instance config: identity, linked org, model prefs, flags
├── skills/            # skill definitions (SKILL.md files live here)
├── mcp/               # MCP server configs
├── jobs/              # scheduled job definitions
├── knowledge/         # knowledge base (topic-focused markdown)
├── tasks/             # local task data and metadata
├── resources/         # generated/uploaded media (images, audio, video)
├── context/           # context documents (project, architecture, role, ...)
└── chats/             # chat session history (usually gitignored)
```

## What generated skills typically reference

### `.nut/config.json`

The instance's identity file. Generated skills frequently pull the user's identity for signing off on tasks, tailoring notifications, etc. The fields most skills reference:

- `coconut.firstName`
- `coconut.lastName`
- `coconut.email`

Skills should read this file directly as JSON when identity matters, rather than hard-coding a name.

### `.nut/context/role.md`

Defined role for the Coconut's agent. Most skills read this first. Also fetchable via `nut context get role`, but the file path form is equally valid.

### `.nut/context/memory.md`

Persistent memory — what the agent "knows" about ongoing work, recent context, preferences. Not a documented `nut context get` type (as of docs fetch), so reference it as a file path: `.nut/context/memory.md`. Many skills read this early.

### `.nut/context/team.md`

Team composition and responsibilities. Like `memory.md`, reference as a file path.

### `.nut/context/project.md` and `.nut/context/architecture.md`

Documented context types. Either reference as a file path or use `nut context get project` / `nut context get architecture`. File path is fine and more uniform if the skill reads multiple context files.

### `.nut/knowledge/*.md`

Topic-focused reference docs. Skills reference them by filename (e.g., `.nut/knowledge/market.md`, `.nut/knowledge/suggested-linkedin-posts.md`). Also accessible via `nut knowledge get <filename>`.

## How generated skills cite paths

Prefer full `.nut/` paths when referencing files in the body of a generated skill:

- ✅ `Role: .nut/context/role.md`
- ✅ `Memory: .nut/context/memory.md`
- ✅ `Market intel: .nut/knowledge/market.md`

Not:

- ❌ `the role document`
- ❌ `your memory`
- ❌ `the market knowledge file`

Named paths remove ambiguity for the runtime agent and make the skill more robust if directory layouts shift.

## On skill file location

Coconut skills (the output of this meta-skill) will eventually live in `.nut/skills/<skill-name>/SKILL.md` on an instance, but for now they're created elsewhere (in Claude) and installed via the Coconut Connector's `skill_create` / `skill_update` tools. The deliverable from this meta-skill is a single `SKILL.md` file — don't create surrounding directories or bundled resources.
