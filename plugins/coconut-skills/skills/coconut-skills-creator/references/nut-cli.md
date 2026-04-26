# `nut` CLI reference

Canonical syntax for the `nut` commands generated skills will most often use. Pulled from https://docs.coconut.dev/cli/*. Refer to the live docs if syntax seems off.

This reference covers `task`, `knowledge`, `context`, `resource`, `connect`, and `skill`. It also covers the ergonomic `nut notify` / `nut connect coconut call` forms that appear in user-authored skills but aren't (yet) documented.

## `nut task` — create/manage tasks

Tasks are the core unit of work on a Coconut. Most generated skills end with `nut task create` to capture their output.

```
nut task create "<title>" [options]
```

**Options most skills need:**

- `-c, --content <text>` — detailed markdown body for the task. This is where the meat goes.
- `-f, --file <path>` — read content from a file (alternative to `-c`).
- `-p, --priority <low|medium|high|critical>` — set priority.
- `-t, --tags <comma,separated>` — tag the task.
- `-s, --status <draft|backlog|ready|queued|active|blocked|review|done|canceled|duplicate>` — initial status (default: draft).
- `-y, --yes` — skip confirmation prompt (useful for automated skills).
- `--json` — output as JSON.

**Typical usage in a skill:**

```
nut task create "Draft new LinkedIn post about Claude Code" -c "## Suggested content\n\n..." -p medium -t "linkedin,content" -y
```

**Other `nut task` subcommands you may need:**

- `nut task list [--status <s>] [--search <query>] [--json]` — list tasks. Use this for deduplication ("don't propose a task that already exists").
- `nut task get <id> [--json]` — fetch a specific task by ID.
- `nut task update <id> [--status <s>] [--content <t>] [--file <p>] ...` — update a task.
- `nut task step <id> "<description>" [--command <cmd>]` — add a plan step to a task.
- `nut task comment <id> "<content>"` — add a comment.
- `nut task delete <id>` — delete.

Task IDs have the format `cp-XXXXXXXXXX`.

---

## `nut knowledge` — manage the knowledge base

Knowledge documents are topic-focused markdown files agents read for reference. On disk, they live under `.nut/knowledge/`.

```
nut knowledge list [--search <query>] [--json]
nut knowledge get <filename> [--json]
nut knowledge create "<title>" [--file <path> | --content <text>]
nut knowledge update <filename> [--file <path> | --content <text> | --title <title>]
nut knowledge delete <filename>
```

**Typical usage:**

```
nut knowledge get market.md                    # read a known doc
nut knowledge list --search "linkedin"         # find docs on a topic
nut knowledge update market.md --file ./new-market.md   # replace contents
```

Note: the docs' filename conventions use kebab-case with `.md` (e.g., `api-design.md`, `market.md`). Follow that.

---

## `nut context` — read/update project context

Context documents shape agent behavior. The docs define three canonical types: `project`, `architecture`, and `role`. In practice, Coconut skills also routinely reference other files in `.nut/context/` (notably `memory.md` and `team.md`) — treat those as plain markdown files readable by path, not as arguments to `nut context get`.

```
nut context get <project|architecture|role> [--json]
nut context update <type> [--file <path> | --content <text>]
nut context append <type> [content] [--file <path>]
nut context replace <type> --old "<text>" --new "<text>"
```

**In a generated skill, prefer file paths over `nut context get` for files not in the {project, architecture, role} set.** For example:

- ✅ `Memory: .nut/context/memory.md`
- ✅ `Role: .nut/context/role.md` (also fetchable via `nut context get role`)
- ❌ `nut context get memory` — not a documented context type; may not work.

---

## `nut resource` — manage and generate media

Resources are media files (images, audio, video) stored under `.nut/resources/`. Coconut skills that produce visual output use `nut resource generate-image/audio/video`.

```
nut resource list [--search <q>] [--type <image|audio|video>] [--json]
nut resource get <id> [-o <local-path>] [--json]
nut resource add <file...> [-t <tags>] [-d <description>]
nut resource generate-image "<prompt>" [-m <model>] [--save] [-o <path>]
nut resource generate-audio "<text>" [-v <voice>] [--save] [-o <path>]
nut resource generate-video "<prompt>" [-d <seconds>] [-r <resolution>] [--save] [-o <path>]
```

`--save` stores in `.nut/resources/`. `-o <path>` downloads to a local path instead.

Image models: `nano-banana-pro` (default), `flux-2-dev`, `flux-2-pro`, `gpt-image-1.5`.

---

## `nut connect` — third-party integrations

`nut connect` proxies through the Coconut control plane to services the user has authorized on the dashboard.

```
nut connect list                                          # which services are connected
nut connect proxy <app> <method> <path> [--body '<json>'] # make a call
```

**Examples (docs-accurate form):**

```
# Slack: send a message
nut connect proxy slack POST /api/chat.postMessage \
  --body '{"channel":"C0123ABC","text":"Deploy done"}'

# Google Drive: list files
nut connect proxy google_drive GET /drive/v3/files?pageSize=5

# Stripe: fetch a customer
nut connect proxy stripe GET /v1/customers/cus_abc123
```

App slugs from `nut connect list`: typically `slack`, `google_drive`, `hubspot`, `figma`, `stripe`, `linear`, `notion`, etc.

### Ergonomic shorthand forms (seen in user-authored skills)

These forms appear in hand-written Coconut skills. Use them freely in generated skills — the runtime (Claude Code on a Coconut) handles unknown subcommands gracefully and will translate to `nut connect proxy` if the shorthand isn't recognized. No need to scaffold fallback comments.

```
# Post a Slack message
nut notify slack "Message here"

# Call a tool on another Coconut instance
nut connect coconut call <tool_name> --args '<json>'
# Example:
nut connect coconut call tasks_create --args '{"coconutId":"cca982ae-d5c4-46f4-917d-d7ea333d40c9","title":"Title","content":"Body"}'
```

Cross-Coconut tool names mirror the API: `tasks_create`, `context_get`, `context_set`, `knowledge_create`, etc. The `coconutId` identifies which Coconut to target.

### Authentication note

`nut connect` requires `COCONUT_CALLBACK_TOKEN` to be set in the environment (or passed via `--token`). Generated skills don't need to mention this — it's assumed to be configured on the instance.

---

## `nut skill` — manage skills themselves

Generated skills usually don't invoke `nut skill` (that would be a skill that manages skills). Documented for completeness:

```
nut skill list
nut skill show <id>
nut skill create "<name>" "<description>"
nut skill update <id>      # opens interactive editor
nut skill delete <id>
nut skill registry         # browse the skill registry
```

---

## Commands generated skills may reach for, less commonly

- `nut events` — view activity log (useful for "what happened on this Coconut in the last hour" skills).
- `nut config` — manage configuration (rarely used from within a skill).
- `nut schema` — manage schema reference files.

Check the live docs if a user's goal doesn't map cleanly to any of the above: https://docs.coconut.dev/cli/overview.
