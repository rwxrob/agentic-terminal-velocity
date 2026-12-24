# OpenCode

Reference material for working with the OpenCode agent while using this book.

| File | What it is |
| - | - |
| [global-agents.md](global-agents.md) | A copy of the author's global rules for every OpenCode session |

## About the global rules copy

[`global-agents.md`](global-agents.md) is a snapshot, not the real file. The real one is `config/opencode/AGENTS.md` in the author's [dot](https://github.com/rwxrob/dot) repo, which `config/opencode/setup` symlinks to `~/.config/opencode/AGENTS.md`, where OpenCode reads it. Edit it there, never here. A rule in that file tells the agent to refresh this copy whenever it adds, changes or removes a rule, but it can't if the file isn't active (see below), so you can also refresh it yourself:

```sh
cp "$DOTFILES/config/opencode/AGENTS.md" "$GHREPOS/terminal-velocity/docs/opencode/global-agents.md"
```

The rule only works while the global file is linked into place. If `~/.config/opencode/AGENTS.md` is missing, run `config/opencode/setup` in the dot repo.

It is named `global-agents.md` and not `AGENTS.md` on purpose. OpenCode loads any `AGENTS.md` it finds from the current directory up toward home, so a file with that name here would quietly become a rule for anyone who runs OpenCode in this directory.

The rules it carries are the ones the book teaches:

- **Command-line parity.** Nothing an agent runs may behave differently from the same command typed in your terminal. See [One command line, not two](../agent-vocabulary.md#one-command-line-not-two).
- **Formatters.** Dotfiles and tools match OpenCode's defaults for `"formatter": true`. See [Read it formatted](../agent-vocabulary.md#read-it-formatted).
