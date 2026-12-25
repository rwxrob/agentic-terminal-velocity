# `vim`

Vim is a modal text editor that runs in the terminal. A person needs it, or an
editor like it, to read and change what an agent produced, and because many
programs open the editor named in `$EDITOR` or `$VISUAL` (Git does for commit
messages, and OpenCode does for `/editor`).

## In a nutshell

- **Use it to:** edit text with a modal editor, where keys are commands until you enter Insert mode.
- **Changes things:** Yes, the files you save.
- **Differs on macOS and Linux:** Little. `:q!` quits without saving.

## What you see in an agent session

- A command that opens Vim, such as `vim file`, or Git opening it for a commit
  message or an interactive rebase
- `$EDITOR=vim` in an environment or a dotfile
- Edits by an agent that you then open in Vim to review

## What decides what happens

- **Modes.** Vim starts in Normal mode, where keys are commands and not text.
  `i` enters Insert mode, and `Esc` returns to Normal mode. Typing text in
  Normal mode runs commands, which is the usual surprise.
- **Leaving.** `:q` quits, `:w` saves, `:wq` or `ZZ` saves and quits, and `:q!`
  quits and discards changes.
- **Help.** `:help` opens the built-in documentation, and `:help topic` jumps to
  a topic. `vimtutor` is an interactive tutorial installed with Vim.
- **Configuration.** `~/.vimrc` changes behavior, so a different setup can
  behave differently.
- **Vi compatibility.** `vi` on many systems is Vim or a small compatible
  editor, and the core keys work in both.

## Sources

- <https://vimhelp.org/>, or `:help` inside Vim
- `man vim`, and `vimtutor`
