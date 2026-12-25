# OpenCode

OpenCode is the AI agent this course uses as its example. This page is a
reference for people: what OpenCode shows while it works, and how it is
extended. It is a tool page in the style of a command reference, and the
cookbook entries in `problems/` point here for the facts they rely on.

It is a summary of the OpenCode V2 documentation (<https://opencode.ai/docs/>),
which is the source of truth and changes often. Check the documentation before
relying on a detail, and do not use V1 behavior.

## In a nutshell

- **Use it to:** work with an AI agent in the terminal that can run commands and edit files.
- **Changes things:** Yes, whatever it is allowed to run or edit. By default most actions are allowed without asking, so the permission rules decide what you are asked about.
- **Differs on macOS and Linux:** Little. Permissions and the shell it uses are configured per machine.

## What OpenCode shows while it works

OpenCode runs as a terminal interface (the TUI) connected to a background
service that owns sessions, config, plugins, permissions and tool execution. A
session is one conversation with its own history and directory. Everything the
agent does appears in the session transcript, in the order it happens.

| What you see | What it is | Where it comes from |
| --- | --- | --- |
| Your prompt | The text you sent, with any attached files (`@path`) or `!` shell lines | The composer |
| Assistant text | What the model says to you | The model |
| Reasoning ("thinking") | The model's reasoning, shown or hidden | `session.thinking` in `cli.json`, `show` or `hide` |
| Tool calls | One entry per tool the agent used, with its input and result | Built-in tools, MCP tools and plugin tools (below) |
| Shell commands and their output | Each `shell` tool call. Large output is shortened and the full output is kept in a file | The `shell` tool |
| Edits | `edit`, `write` and `patch` calls that change files. A formatter may rewrite the file afterward | The file tools |
| Diffs | A review view of what changed (`/diff`), by scope: all branch changes, committed, working or last turn | `diffs.*` settings |
| Permission prompts | A request to allow an action. Choices: allow once, allow always (saves a project-scoped rule), reject | The `ask` effect in permissions |
| Questions | A form the agent shows to get your choice, with a free-form answer always available | The `question` tool |
| Skill loads | The agent loading a skill's instructions into the conversation | The `skill` tool |
| Subagent sessions | A child session the agent started for a task. It runs in the background and reports back when idle | The `subagent` tool |
| Background work | Shell commands, image generation and commands that finish later and notify the session | `background` and background tools |
| Compaction | Older conversation replaced by a summary near the context limit | `compaction` settings |
| Instruction updates | A notice that `AGENTS.md` changed during the session | Instructions |
| MCP input requests | A form or link asked for by a connected server | MCP elicitation |
| Token speed and usage | Output tokens per second in assistant footers, per-turn tokens when debug is on | `session.tps`, `debug.turn_tokens` |
| Attention alerts | System notifications and sounds for questions, permissions, errors and done | `attention.*` settings |
| Session chrome | Sidebar, tabs, scrollbar, grouped transcript items | `session.*`, `tabs.*` |

Display preferences live in the terminal-only file `~/.config/opencode/cli.json`
(not in `opencode.json`). The minimal interface, `opencode mini`, has its own
toggles for showing thinking, tools, raw shell output, turn summaries and the
footer. Hiding something changes only what you see, never what the agent did.

### Reading each item

- **Shell commands.** The `shell` tool runs a command as the host user, in the
  session's directory (or a `workdir`), with a default two-minute foreground
  timeout. `background: true` returns immediately and notifies the session
  later. Permission is checked per command: OpenCode's scanner splits compound
  commands into parts and checks each one. Commands it cannot analyze (such as
  `eval` or malformed syntax) need approval for the whole command, and fail if
  a deny rule applies. This is why the agent's command is the thing to read.
- **Edits and writes.** `edit` replaces text that must match exactly once.
  `write` creates or replaces a whole file. `patch` (offered for some models)
  changes several files at once. All use the `edit` permission with the path as
  the resource. A formatter, if enabled, can change the file after the write, so
  what is on disk may differ from what the agent wrote.
- **Search and read tools.** `read`, `glob` and `grep` look without changing
  anything. `grep` uses regular expressions unless it is told to match literal
  text, and its permission resource is the pattern, not the path.
- **Web tools.** `webfetch` retrieves one URL as text. `websearch` queries the
  chosen search integration. Both send a request outside your machine.
- **Skills.** Skills add instructions, not new executable tools. The model sees
  a list of skill IDs, names and descriptions, and loads one by ID with the
  `skill` tool. You can load one yourself with `@skill-id`.
- **Subagents and Code Mode.** `subagent` starts a child session with its own
  context and its own permissions. `execute` runs JavaScript that calls and
  combines other tools. The nested tools still enforce their own permissions,
  so reading an `execute` call means reading the tools it calls.
- **Undo.** `/undo` stages a rollback of the last message and the files its
  steps changed, and `/redo` cancels it. This covers files in the session's Git
  worktree directory only. It does not reverse commits, databases, services or
  anything a shell command did elsewhere.

### Permissions in practice

Permissions are an ordered list of rules (`action`, `resource`, `effect`) where
the last matching rule wins and no match means ask. Defaults allow most things
and ask before reading `.env` files. Reading from outside the project is allowed
by default unless an `external_directory` rule says otherwise. A saved "allow
always" is a durable project rule and can be too broad, so review them. A policy
can hard-deny an action after all of this, and a project cannot override it.

## Extending OpenCode and understanding how the parts interact

OpenCode is extended by adding files and config at several layers. They combine,
and none overrides the permission system.

| Layer | What it adds | Where it lives |
| --- | --- | --- |
| Instructions | Standing guidance for every session | `AGENTS.md` (global in `~/.config/opencode/`, plus every directory from the workspace upward), the `instructions` config array. Falls back to `CLAUDE.md` where there is no `AGENTS.md` |
| Commands | Reusable prompts invoked as `/name` with `$ARGUMENTS` and `$1`, `$2` | `commands/*.md` in `.opencode/` or the global config, or `commands` in config |
| Agents | Named profiles: system prompt, model, permissions, step limit, mode | `agents/*.md` or `agents` in config. Modes: `primary`, `subagent`, `all` |
| Skills | On-demand task instructions with supporting files | `skills/<id>/SKILL.md` in `.opencode/`, global config, `.claude/` and `.agents/`, or HTTP catalogs |
| MCP servers | Tools, prompts, resources and instructions from other programs | `mcp.servers` in config. Local (stdio command) or remote (HTTP, with OAuth) |
| Plugins | New tools, hooks, integrations, commands, agents, TUI and desktop parts | `plugins` in config, or `.opencode/plugins/` |
| References | Named access to directories or Git repositories outside the project | `references` in config |
| Formatters | Run after file writes. Off unless `formatter` is set | `formatter` in config |
| Permissions and policies | Which actions are allowed, asked or denied | `permissions`, `agents.<id>.permissions`, `policies` |
| Service, API, client, SDK | Programmatic control from other software | `opencode api`, `@opencode/client`, the SDKs |

### How they combine

- **Prompt assembly.** The selected agent's or provider's system prompt comes
  first. Then Code Mode guidance, then guidance from MCP servers, references and
  skills, then `AGENTS.md` files and configured instructions, then date and
  environment context. Sources add to each other and do not resolve conflicts
  between them.
- **Config precedence.** Config is JSON or JSONC found from the global config
  directory down to the current directory. A `.opencode` config overrides a
  direct `opencode.json` in the same place, and both override the global one.
  Arrays such as `plugins`, `skills` and `instructions` are combined, while
  some objects (an MCP server of the same name) are replaced whole. Changes
  apply live, and `/reload` forces a full reload.
- **Permissions apply everywhere.** Skills, MCP tools, subagents and plugins
  do not bypass them. Each MCP tool has its own action named `<server>_<tool>`,
  a subagent uses its own permissions and not its parent's, and a skill is
  checked as the `skill` action with its ID. Agent rules are appended after
  global ones. Policies sit above all of it.
- **One exception worth knowing.** A shell block inside a command template
  (`` !`git diff` ``) runs when the command expands, outside the agent's tool
  permission flow. Only use commands from sources you trust.
- **Names matter.** A skill's ID comes from its path, and the frontmatter name
  is only a label. An MCP tool becomes `<server>_<tool>` with unsafe characters
  replaced by `_`. An agent's ID comes from its path under `agents/`. Later
  sources win when two share an ID.
- **MCP trade-offs.** MCP tools use model context, so add only what you need.
  By default tools are reached through Code Mode under the server's name. A
  server can send instructions that are added to the system prompt, ask you for
  input mid-call, and receive the OpenCode session ID as request metadata.
- **Plugins have four parts.** A server part (tools, hooks), a TUI part
  (commands, routes), a GUI part for the desktop app, and an RPC contract that
  the others call. One configured entry loads all parts.
- **Compaction and snapshots are side effects of long work.** Compaction is
  lossy, so exact details can be lost. Snapshots are a convenience, not a
  backup, so commit important work first.

### Finding out what happened

- The session transcript and `/diff` for changes.
- `git status` and `git diff` after any agent edit.
- `opencode service status` and `opencode api get /api/info` for the service.
- `~/.local/share/opencode/log/opencode.log` for service logs, with
  `OPENCODE_LOG_LEVEL=DEBUG` when needed. Redact secrets before sharing logs.
- Running a command the way the agent ran it: `bash -c '<command>'` from the
  transcript, so aliases and rc files do not change the result.

## Problems worth a cookbook entry

These are goals a person has with OpenCode. None are written yet.

- Read an AI agent session transcript
- Review a shell command before approving it
- Review a file edit and its diff
- Respond to an agent permission request
- Write a permission rule
- Write an AGENTS.md file
- Write a custom command
- Configure a custom agent
- Create a skill
- Connect an MCP server
- Explain how OpenCode combines instructions, skills and tools
- Undo an agent's changes with Git and snapshots

## Sources

All from <https://opencode.ai/docs/>: `cli/tui`, `cli/config`, `tools`,
`permissions`, `agents`, `skills`, `commands`, `instructions`, `mcp-servers`,
`plugins`, `build/plugins`, `references`, `formatters`, `snapshots` and
`compaction`.
