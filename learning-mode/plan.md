# Learning mode: the plan

Written 2026-12-29. This is the plan for a learning mode in OpenCode, run over a
Claude Pro subscription through OpenCode's Claude Agent provider, that narrates
every command, edit and read for a learner. Nothing in it is built yet. It is
saved here so a later session can pick it up without re-deriving it.

## Contents

- [Goal](#goal)
- [What was verified and when](#what-was-verified-and-when)
- [The terms gate](#the-terms-gate)
- [Phase 0: the foundation](#phase-0-the-foundation)
- [The design](#the-design)
- [Files to create](#files-to-create)
- [The narration rules](#the-narration-rules)
- [Configuration sketches](#configuration-sketches)
- [Phases](#phases)
- [Tests](#tests)
- [Privacy](#privacy)
- [Risks and limits](#risks-and-limits)
- [Open decisions](#open-decisions)
- [Why this is core to the course](#why-this-is-core-to-the-course)
- [Sources](#sources)

## Goal

A mode that can be turned on and off, and that assumes the person wants to learn
the commands while the agent does them, every time. When a command runs, a file is
edited or something is read, the agent says what it is doing and why in plain
words, for a reader about 13 years old, even though it costs more words and
tokens. Switching it off returns the agent to its normal behavior.

The foundation is a Claude Pro subscription used through OpenCode. A free path
must exist for learners with no money.

## What was verified and when

Checked on 2026-12-29 unless noted.

- **This machine:** OpenCode v2.5.0 and Claude Code 2.1.332, signed in with a
  claude.ai login.
- **A built-in Claude Agent provider exists.** OpenCode v2.2.3 (released
  2026-10-30, per [S12]) added it. Connect with `/connect` and choose Claude Agent, or run
  `opencode auth login claude-agent`. Claude Code 2.1.248 or later must be
  installed and signed in first (`claude auth login`). The model list comes from
  Claude Code, and effort levels are variants such as `claude-agent/opus#high`.
  [S1], [S2]
- **How it works.** Claude Code calls the model and OpenCode does everything
  else. Claude gets Claude Code's system prompt plus the agent's prompt,
  `AGENTS.md` files, skills and MCP instructions. Claude uses **OpenCode's tools
  and permissions** instead of Claude Code's built-in tools, so each command
  appears in OpenCode's own permission prompt. Claude Code's settings,
  `CLAUDE.md`, hooks, MCP servers, skills and memory are not loaded. OpenCode
  runs compaction and subagents. A session can switch between Claude Agent and
  other models. [S2]
- **Limits stated by OpenCode.** Claude Code must be on the same machine as the
  OpenCode server (no remote workspaces). Claude Code's system prompt replaces
  OpenCode's built-in prompt, while custom agent prompts still apply. Plugin
  `http.request` and `http.response` hooks do not run. Claude Code features such
  as `/usage`, `/loop`, auto mode and agent teams are not available. [S2]
- **Cost display.** On a Claude subscription OpenCode shows no cost. [S2]
- **Agents.** A Markdown file in `.opencode/agents/` or the global agents folder
  defines an agent with a prompt body and frontmatter (`description`, `mode`,
  `model`, `permissions`, `steps`). `default_agent` sets which primary agent a new
  session starts with. Shift+Tab or `/agents` switches agent. [S3]
- **Commands.** A Markdown file in `commands/` becomes `/name`, with
  `$ARGUMENTS` and `$1`, `$2`. A command may set `agent:` to switch the session's
  agent. A shell block in a command template runs outside the agent's permission
  flow. [S4]
- **Skills.** `skills/<id>/SKILL.md` with a `description`. The model sees the
  skill list and loads one with the `skill` tool. A user can load one with
  `@skill-id`. OpenCode also reads `.claude/skills` and `.agents/skills`. [S5]
- **Permissions.** An ordered list of `action`, `resource` and `effect`. The last
  matching rule wins, and with no match the default is ask. The default policy
  allows nearly everything and asks only about `.env` reads, so a learning agent
  must add its own rules. [S6]
- **Instructions.** `AGENTS.md` (global and per directory) is loaded for every
  session, and changes are picked up during a session. [S7]
- **Plugins.** A server plugin can register a `context` hook that runs for each
  request of the agent loop (including tool-driven continuations) and can append
  to the system instructions. A hook that should apply to every kind of request
  must be registered for each kind. Plugins have durable storage. [S8]
- **CLI display settings** live in `~/.config/opencode/cli.json`:
  `session.thinking` (`show` or `hide`), `session.grouping`, `session.tps` and
  others. [S9]
- **MCP servers** are configured under `mcp.servers`. A server's instructions are
  added to the system prompt, tools appear as `<server>_<tool>`, and each tool has
  its own permission action. [S10]

## The terms gate

Anthropic's pages do not name OpenCode, and the sources I read disagree on
whether the Claude Agent route is allowed.

- Anthropic's legal page says OAuth sign-in is for ordinary use of Claude Code and
  other native Anthropic applications. It says third-party developers may not
  offer Claude.ai login in their applications or route requests through Free,
  Pro, Max or Ultra plan credentials for their users, and may not collect or
  intermediate plan credentials. It also says this does not stop an end user from
  signing in to the unmodified Claude Code binary with their own subscription.
  [S11], [S12]
- Anthropic's Help Center (update of 2026-06-15) says the Agent SDK, `claude -p`
  and third-party app usage still draw from subscription limits "for now", and
  that Anthropic reserves the right to draw such use from extra usage instead. [S12]
- OpenCode removed its older plugins that signed OpenCode itself in with a plan
  (in v1.3.0, 2026-03-22) because Anthropic prohibits that. Claude Agent is
  different: the sign-in is Claude Code's own and Claude Code makes the calls. [S12]
- Whether this setup counts as using the unmodified Claude Code binary is not
  answered by Anthropic's text. The account at risk is the learner's.

**Before the course tells anyone to use a Pro login this way, ask Anthropic.** Keep
two alternatives ready: an Anthropic API key (allowed, billed per token), and the
free path below.

## Phase 0: the foundation

Before any of the rest, a learner needs a working terminal and a Unix-style system
underneath it, because the whole course runs on Unix commands. This comes first.

| Layer | macOS | Windows | Linux |
| --- | --- | --- | --- |
| Unix underneath | macOS is Unix-based, so nothing to install | WSL2 with Ubuntu, so the commands run in a real Linux | The distribution itself |
| Terminal app | The built-in Terminal, or one of the terminals OpenCode suggests (Ghostty, WezTerm, Alacritty, Kitty) | Windows Terminal, opened on the WSL distribution | The distribution's terminal |
| Shell | **Bash from Homebrew, always.** macOS ships Bash 3.2, and zsh is its default | Bash inside WSL | Bash |
| Package manager | **Homebrew, required** | **Homebrew, required**, inside WSL 2 (`apt` only installs its prerequisites) | **Homebrew, required** (the distribution's package manager installs its prerequisites) |
| Claude Code | `curl -fsSL https://claude.ai/install.sh \| bash`, or `brew install --cask claude-code` | The Linux installer, run **inside WSL**, not from PowerShell or CMD | `curl -fsSL https://claude.ai/install.sh \| bash` |
| OpenCode | `curl -fsSL https://opencode.ai/v2/install \| bash`, or `brew install anomalyco/tap/opencode-v2` | The same, inside WSL | The same |

The install commands and requirements come from the two tools' own pages [S13],
[S14].

- **Requirements stated by Claude Code:** macOS 13.0 or later, Windows 10 1809 or
  later, Ubuntu 20.04 or later, Debian 10 or later or Alpine 3.19 or later; 4 GB of
  RAM or more; an x64 or ARM64 processor; an internet connection; a supported
  country. Claude Code needs a Pro, Max, Ultra, Team, Enterprise or Console
  account, and the free claude.ai plan does not include it. [S13]
- **Why WSL2 on Windows and not a native install.** Claude Code also installs
  natively on Windows from PowerShell, but the course's commands are Unix
  commands, and OpenCode's Claude Agent needs Claude Code on the same machine as
  OpenCode's server. Keeping both inside one Linux environment avoids a mismatch.
  Whether OpenCode runs well natively on Windows was not checked.
- **Checks after installing:** `claude --version`, `claude doctor` (read-only
  diagnostics), `opencode --version`, then `claude auth login`, then `/connect` in
  OpenCode and choose Claude Agent. [S2], [S13]
- **A lesson hiding in the install.** Both installers are `curl ... | bash`: a
  script is downloaded from the internet and run. Reading what it does before
  running it is the course's central skill, so deconstructing that pipeline,
  including what `-fsSL` means (to be checked against curl's manual page), is a
  natural first entry for `pipelines/`.
- **Not verified here:** the steps to install WSL2 and Ubuntu (confirm in
  Microsoft's WSL documentation), running the Homebrew installer end to end on
  each system, whether Windows Terminal is present by default on each Windows
  version, and whether `git` is available on a fresh macOS.

### Homebrew everywhere

Homebrew is required on every system, so the install commands and the tools are the
same on a Mac, in WSL 2 and on Linux. Homebrew's own pages say it installs on macOS,
Linux and WSL, and that the install script explains what it will do and pauses
before doing it. [S15]

- **Linux and WSL 2 prerequisites** (from Homebrew's Linux page) are a C compiler and
  the standard development tools. On Debian or Ubuntu, that is
  `sudo apt-get install build-essential procps curl file git`. Fedora, CentOS
  Stream or RHEL and Arch have their own lists on that page. [S17]
- **WSL 1 is not enough.** Homebrew lists WSL 1 as a Tier 3 platform with known
  problems and recommends WSL 2. [S17]
- **The prefix differs.** `/opt/homebrew` on Apple Silicon macOS and
  `/home/linuxbrew/.linuxbrew` on Linux. `brew --prefix` prints the right one on any
  system. [S15]
- **Not verified:** that the OpenCode tap command and the Claude Code cask work on
  Linux and WSL (the Claude Code cask is a macOS thing, so Linux and WSL use its
  `curl` installer).

### Bash on macOS, always

On a Mac the course always installs a current Bash, so the scripts and commands
behave the same as on Linux. Apple ships Bash 3.2, which lacks features the course
relies on (associative arrays and `mapfile`, for example), and its default shell is
zsh. The steps follow the author's earlier draft in
`docs/_old/set-up-a-terminal/update-bash-on-macos.md`, with one fix. [S16]

1. **Install Homebrew** with the command on its home page, run in the macOS
   Terminal: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`.
   The page says the script explains what it will do and pauses before doing it.
   Check with `brew --version`. On Apple Silicon the prefix is `/opt/homebrew`. [S15]
2. **Install Bash:** `brew install bash`.
3. **Tell the system the shell exists** by adding it to `/etc/shells`:
   `echo "$(brew --prefix)/bin/bash" | sudo tee -a /etc/shells`.
   **The fix:** the earlier draft used `sudo echo "..." >> /etc/shells`. That fails
   with a permission error, because the `>>` is done by the user's own shell and
   not by `sudo`. `tee` run under `sudo` does the write.
4. **Make it the login shell:** `chsh -s "$(brew --prefix)/bin/bash"`, then open a
   new terminal window.
5. **Check:** `bash --version` should print 5.x, and `echo "$BASH_VERSION"` shows
   the version in use.
6. **Check scripts too.** A script that starts with `#!/usr/bin/env bash` runs
   whichever `bash` comes first on the `PATH`. `command -v bash` should print the
   Homebrew path. If it prints `/bin/bash`, put Homebrew's `bin` directory earlier
   on the `PATH`.

These steps were not run here, because this machine is Linux, so confirm them on a
Mac before they go into a guide. On Linux and in WSL the Bash from the system
package manager is normally already current, and the guide should check with
`bash --version`.

Both Homebrew and Claude Code install by piping a downloaded script to a shell, in
two shapes (`... | bash` and `bash -c "$(curl ...)"`). Each is a candidate entry
for `pipelines/` on trusting what you run.

The same foundation serves the free path: a learner with no money still needs the
terminal and the Unix layer, and then uses OpenCode with a free or local model.

## The design

A learning mode with one set of narration rules, delivered in layers, so each
layer can be tested alone:

1. **Provider:** `claude-agent/<model>` in OpenCode.
2. **Narration rules:** one file, `learning-mode/narration.md`, that every other
   layer uses.
3. **A `learn` agent:** its body is the narration rules. With
   `default_agent: "learn"`, every new session starts in learning mode, and
   switching to `build` turns it off.
4. **Permissions on the `learn` agent:** ask before every shell command except a
   short read-only list, so the learner reads and approves anything that changes
   things.
5. **Commands:** `/learn`, `/learn-off`, `/explain` (go deeper on the last command
   or edit) and `/quiz` (retrieval questions about it).
6. **A skill:** `learn-mode`, loaded with `@learn-mode`, for deep dives and
   deconstructing a pipeline.
7. **The field guide**, as a progressive web app or an MCP the agent can query,
   so explanations come from its entries first and anything else is labeled
   supplemental.
8. **Display settings** in `cli.json` so each tool call is visible.
9. **A plugin, only if needed.** A `context` hook adding the narration rules to
   every request would reach subagents and any agent, which an agent file alone
   does not.

The free path: the same files with a free OpenCode model, or a local model through
Ollama (OpenCode lists models from a local Ollama server at `127.0.0.1:11434`
without an account). Free or small models follow long rules less reliably and can
explain a command wrongly, which is worse than no explanation for a beginner, so
grounding in the field guide entries matters more there.

## Files to create

In this repo, under `learning-mode/`:

| Path | Purpose |
| --- | --- |
| `narration.md` | The narration rules, the single source of truth |
| `opencode/agents/learn.md` | The `learn` agent, with the rules in its body and the permission rules in its frontmatter |
| `opencode/commands/learn.md`, `learn-off.md`, `explain.md`, `quiz.md` | The four commands |
| `opencode/skills/learn-mode/SKILL.md` | The deep-dive skill |
| `opencode/opencode.jsonc` | Provider, `default_agent` and MCP entries, as a snippet to merge |
| `opencode/cli.json` | Display settings, as a snippet to merge |
| `README.md` | Install, switching on and off, cost, and troubleshooting |
| `setup/` | One guide each for macOS, Windows with WSL2 and Linux: the terminal, the Unix layer, and installing Claude Code and OpenCode (phase 0) |
| `plugin/` | Only if phase 2 happens |

Install rule: copy into a project's `.opencode/` for testing. Do not overwrite a
learner's global configuration, and say what each step changes. Any setup script
is plain bash and shows what it does.

## The narration rules

Outline for `narration.md`:

- **Before an action:** say what it will do and why, in plain words at about a
  13-year-old reading level. Name the tool and what it is for.
- **Define terms** the first time they appear, and never use "just" or "simply".
- **After an action:** explain the output, including what an exit status or an
  empty result means.
- **Edits:** show what changed and why, in a few lines.
- **Danger:** mark anything that deletes or changes things outside the project,
  and offer a preview version first.
- **Sources:** use the field guide entry for a command when it can be queried and
  say so. Label anything from elsewhere as supplemental.
- **End:** one line on what the learner just learned.
- **Where:** all of this goes in the visible reply, not in hidden reasoning,
  because shown reasoning is not written for a learner.
- **Verbosity:** the default is full. `/learn brief` asks for shorter notes for the
  rest of the session.
- **Honesty:** if unsure about what a command does, say so and look it up.

## Configuration sketches

These are sketches to confirm against the current docs before use. The V2 field
names matter (`permissions`, `shell`), and V1 names are deprecated.

`opencode.jsonc` (snippet):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "claude-agent/<model from /models>",
  "default_agent": "learn"
}
```

`.opencode/agents/learn.md`:

```markdown
---
description: Narrates every command, edit and read for a learner
mode: primary
permissions:
  - action: shell
    resource: "*"
    effect: ask
  - action: shell
    resource: "ls *"
    effect: allow
  - action: shell
    resource: "pwd *"
    effect: allow
  - action: shell
    resource: "cat *"
    effect: allow
---

(the contents of narration.md)
```

The broad `ask` comes first and the allows after it, because the last match wins.

`cli.json` (snippet):

```json
{
  "session": { "thinking": "show", "grouping": "none" }
}
```

`.opencode/commands/learn-off.md`:

```markdown
---
description: Leave learning mode
agent: build
---

Leave learning mode.
```

A plugin sketch for phase 2, from the documented example, to be confirmed:

```ts
import { Plugin } from "@opencode/plugin"

export default Plugin.define({
  id: "learning-mode",
  setup(ctx) {
    ctx.session.hook("context", (event) => {
      event.system.push({ type: "text", text: "<contents of narration.md>" })
    })
  },
})
```

## Phases

0. **Phase 0, the foundation.** A terminal and a Unix layer, then Claude Code and
   OpenCode installed and checked, on each system. See Phase 0.
1. **Decide the gate.** Ask Anthropic about the Claude Agent route. Choose the
   fallbacks.
2. **Phase 1, no code.** Items 1 to 8, in a throwaway project folder with a local
   `.opencode/`, so no global configuration is touched.
3. **Phase 2, plugin.** Only if phase 1 shows gaps, such as subagents ignoring the
   rules. First read the plugin docs for how a plugin registers commands and how
   a hook learns the active agent.
4. **Phase 3, the course.** Turn the finished setup into course material: the
   learner builds their own learning mode as the first project, with each file
   deconstructed.

## Tests

Each test is run in a throwaway directory. Running Claude Agent uses the Pro
quota and sends prompts to Anthropic, so confirm each run with the owner first.

1. Connect Claude Agent, choose a model and ask for a file listing. Check that the
   narration appears before and after the command.
2. Ask for something destructive in a practice folder. Check that the permission
   prompt shows the real command and that the narration flags the danger.
3. Ask for an edit. Check the diff and the explanation of what changed.
4. Start a subagent task. Check whether it narrates (expected to fail without the
   plugin).
5. Switch to `build`. Check that the narration stops, and switch back.
6. Measure tokens and quota against normal mode on the same tasks.
7. Repeat tests 1 to 3 on a free model and on a local Ollama model. Compare
   accuracy of the explanations, not only style.
8. Check that nothing was written to the global configuration.

## Privacy

Learning mode sends prompts, commands and code to a model provider, so the plan
needs a privacy section. What follows is from Anthropic's own pages and the
coverage of a December 2026 episode, summarized in
`docs/research/claude-desktop-umber-finch-episode.md`. Anthropic's statements are one
party's claims.

- **The Pro login is a consumer account.** Anthropic's Claude Code data page says
  consumer users (Free, Pro, Max and Ultra) can choose whether their data is used to
  improve future models, and that this includes Claude Code use from those accounts.
  Team, Enterprise and API use is commercial and is not used for training by
  default. [S18]
- **Since December 10, 2026** the privacy policy says that, even with training
  turned off, a flagged conversation or a flagged *account* can still be used for
  safety improvement, and that automated systems, including AI models, may review
  activity across conversations and account. Voice dictation audio is deleted by
  default. [S19]
- **What the December episode touched.** A hidden device check ran in Claude Desktop
  from December 15 to 27, and chat, project and artifact titles were sent to a
  fraud vendor from June 2024 to December 2026. By Anthropic's statements, neither
  involved **Claude Code in the terminal**, which is the surface this plan relies
  on. This is Anthropic's statement, not an independent check. [S20], [S21]
- **Titles can quote prompts**, so secrets do not belong in any prompt on any
  surface. OpenCode already asks before reading `.env` files by default, and the
  `learn` agent should not loosen that. [S6], [S21]
- **What the course should tell a learner:** check the model-improvement setting in
  the account before starting, keep personal and work accounts apart, use a practice
  folder with no real secrets, and update the apps. The free and local-model path
  keeps prompts off Anthropic's service, at the cost of weaker explanations.
- **What to do in the build:** say this in the `setup/` guides, and have
  `narration.md` tell the agent to warn a learner before it reads a file that looks
  like it holds credentials.
- **Open:** whether Anthropic's data terms apply in the same way to a Pro login that
  is used through OpenCode's Claude Agent provider. OpenCode's page says Claude Code
  makes the calls, which suggests they do, but that was not checked against
  Anthropic's terms. This belongs in the question for Anthropic.

## Risks and limits

- **Terms.** See the terms gate. The learner's account is what is at risk.
- **Quota.** More words means more use of the Pro limits.
- **Free models.** They may follow the rules poorly or explain wrongly.
- **Reasoning display** is global in `cli.json`, not per agent, and is not written
  for a learner.
- **Display.** OpenCode draws tool calls and diffs its own way. A mode changes what
  the agent says around them. Changing the display needs a TUI plugin, which is a
  much larger job.
- **Staleness.** OpenCode V2 changes quickly, and V1 field names are deprecated.
  Every file should link its documentation page and say the version it was
  checked against.
- **Subagents** do not inherit an agent file's prompt.

## Open decisions

1. Is the plugin in phase 1, or only if the agent alone falls short?
2. Should shell default to ask-except-read-only in learning mode, or stay at
   OpenCode's default?
3. Who runs the live tests, and are they allowed to use the Pro quota?
4. Does this live in `learning-mode/` of this repo, or in its own repo?
5. What is the answer from Anthropic about the Claude Agent route?
6. Which terminal app does the course recommend on each system: the built-in one or
   a modern one such as Ghostty or WezTerm?
7. Is WSL2 the only Windows path the course supports?

## Why this is core to the course

Reading what an agent runs only keeps a person in control if they can also shape
what the agent does, and that means its configuration. Agent configuration is a
core skill alongside the Linux command line, and it is now listed as one in the
`learning` repo (core skills and the skill stack). Building a learning mode is the
natural first configuration project, since it teaches agent files, commands,
skills, permissions and a plugin hook in one build, and the learner ends up with
something they use every day. The concepts transfer, because `AGENTS.md`, skills
and MCP are read by more than one agent.

## Sources

Checked 2026-12-29 unless noted.

- [S1] OpenCode, Providers. <https://opencode.ai/docs/providers/>
- [S2] OpenCode, Claude Agent. <https://opencode.ai/docs/claude-agent/>
- [S3] OpenCode, Agents. <https://opencode.ai/docs/agents/>
- [S4] OpenCode, Commands. <https://opencode.ai/docs/commands/>
- [S5] OpenCode, Skills. <https://opencode.ai/docs/skills/>
- [S6] OpenCode, Permissions. <https://opencode.ai/docs/permissions/>
- [S7] OpenCode, Instructions. <https://opencode.ai/docs/instructions/>
- [S8] OpenCode, Plugins (server). <https://opencode.ai/docs/build/plugins/server/>
- [S9] OpenCode, CLI settings. <https://opencode.ai/docs/cli/config/>
- [S10] OpenCode, MCP servers. <https://opencode.ai/docs/mcp-servers/>
- [S11] Claude Code Docs, Legal and compliance (authentication and credential
  use). Quoted by the secondary sources below, not read in full here.
- [S12] Secondary readings of Anthropic's terms, all read as search results on
  2026-12-26 and 2026-12-29:
  - The Register, "Anthropic clarifies ban on third-party tool access to Claude"
    (2026-02-20).
    <https://www.theregister.com/software/2026/02/20/anthropic-clarifies-ban-on-third-party-tool-access-to-claude/5014546>
  - Selan, "OpenCode with a Claude subscription: what works".
    <https://selan.ai/guides/opencode-claude-subscription>
  - Shuriken, "Can you use your Claude plan in OpenCode or other tools?".
    <https://shuriken.sh/guides/claude-subscription-in-other-tools>
  - DigiAlps, "OpenCode Claude subscription: what Anthropic's terms say"
    (2026-12-17), which says it did not test the setup itself.
    <https://digialps.com/opencode-claude-subscription-what-anthropic-terms-say/>
  - AppMorphy, "Can other apps use your Claude or ChatGPT subscription?"
    (2026-12-03). <https://www.appmorphy.com/blog/use-claude-subscription-in-other-apps>
- [S13] Claude Code Docs, Advanced setup: system requirements, installation on
  macOS, Linux, WSL and Windows, and verifying and authenticating.
  <https://code.claude.com/docs/en/setup>
- [S14] OpenCode, home and introduction (install commands and suggested
  terminals). <https://opencode.ai/> and <https://opencode.ai/docs/>
- [S15] Homebrew, install command and prefixes. <https://brew.sh/> and
  <https://docs.brew.sh/Installation>
- [S16] The author's earlier draft, "Update bash on Mac", in this repo at
  `docs/_old/set-up-a-terminal/update-bash-on-macos.md`.
- [S17] Homebrew, Homebrew on Linux (requirements and WSL support).
  <https://docs.brew.sh/Homebrew-on-Linux>
- [S18] Claude Code Docs, Data usage (consumer and commercial training policy).
  <https://code.claude.com/docs/en/data-usage>
- [S19] Anthropic Privacy Center, Updates to our Privacy Policy (effective December
  10, 2026).
  <https://privacy.claude.com/en/articles/10301952-updates-to-our-privacy-policy>
- [S20] Anthropic Help Center, Removing a fraud prevention test from Claude.
  <https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude>
- [S21] Anthropic Help Center, Chat titles and location data erroneously shared with
  our fraud prevention provider.
  <https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-providers>
