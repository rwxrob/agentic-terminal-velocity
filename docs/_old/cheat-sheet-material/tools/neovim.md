# Neovim

Neovim (`nvim`) is a modern fork of Vim. It keeps Vim's modal editing and most
of its commands, and it is configured in Lua. It serves the same role as Vim for
this learning system: reading and changing what an agent produced, and acting as
the editor other programs open through `$EDITOR` and `$VISUAL`.

## In a nutshell

- **Use it to:** edit text like Vim, with a configuration written in Lua.
- **Changes things:** Yes, the files you save.
- **Differs on macOS and Linux:** Little. Its configuration lives in `~/.config/nvim`.

## What you see in an agent session

- `nvim file`, or `EDITOR=nvim` in an environment or a dotfile
- OpenCode's `/editor` command, which opens the current prompt in the editor
  named by `$VISUAL` or `$EDITOR`

## What decides what happens

- **Same core as Vim.** Modes, `i`, `Esc`, `:w`, `:q`, `:wq` and `:q!` work the
  same way. See the Vim page.
- **Configuration.** `~/.config/nvim/init.lua` (or `init.vim`) is the entry point.
  A setup with many plugins can change editing behavior a lot, so a friend's
  Neovim may not look like yours.
- **Built-in help and checks.** `:help` opens the documentation, and
  `:checkhealth` reports problems with the installation and its providers.
- **Built-in extras.** Neovim includes a client for language servers (LSP) and
  is scripted with Lua. Vim has its own scripting language and does not include
  an LSP client.
- **Defaults differ.** Neovim ships with different defaults than Vim, so the same
  keys can behave slightly differently out of the box.

## Sources

- <https://neovim.io/doc/>, or `:help` inside Neovim
- `man nvim`
