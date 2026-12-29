# `tmux`

`tmux` is a terminal multiplexer. It runs one or more terminal sessions inside a
single window, keeps them running when you close or lose the window, and lets
you reconnect to them later. It runs on macOS and Linux, and on Windows through
WSL2.

## In a nutshell

- **Use it to:** keep terminal sessions running, and split a window into several panes.
- **Changes things:** It manages terminals. What matters is what runs inside them.
- **Differs on macOS and Linux:** Works the same on both. On Windows it needs WSL2.

## What you see in an agent session

- An agent session or a long-running command inside a `tmux` pane, left running
  while you watch or do something else
- Commands such as `tmux new -s name`, `tmux ls`, `tmux attach -t name` and
  `tmux kill-session -t name`
- Agents that use `tmux send-keys` or `tmux capture-pane` to type into another
  pane or read its text, which makes `tmux` an integration point between
  programs

## What decides what happens

- **Sessions, windows and panes.** A session holds windows, and a window holds
  panes. Detaching leaves the session running.
- **The prefix key.** Keyboard commands start with a prefix, `Ctrl+b` by default,
  then another key. For example, `Ctrl+b` then `d` detaches.
- **Configuration.** `~/.tmux.conf` (or `~/.config/tmux/tmux.conf` in newer
  versions) changes the prefix and bindings, so a friend's `tmux` may behave
  differently from yours.
- **Effects.** `tmux` itself only manages terminals. What matters is what runs
  inside them. With `send-keys`, the text to type is an argument to `tmux`, so
  an agent's permission check sees a `tmux` command and does not read the typed
  text as a command of its own.

## Sources

- <https://github.com/tmux/tmux/wiki>
- `man tmux`
