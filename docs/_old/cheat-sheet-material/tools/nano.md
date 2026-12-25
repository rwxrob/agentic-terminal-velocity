# `nano`

`nano` is a small terminal text editor. It is not modal: typing inserts text,
and the available commands are listed at the bottom of the screen. It is often
the editor a system offers first, so it is the one a person is most likely to
land in without having chosen it.

## In a nutshell

- **Use it to:** edit text in a simple editor with no modes, with the shortcuts listed at the bottom.
- **Changes things:** Yes, the files you save.
- **Differs on macOS and Linux:** Little.

## What you see in an agent session

- `nano file`, or Git or another program opening it as the default editor
- `EDITOR=nano` in an environment or a dotfile

## What decides what happens

- **Shortcuts.** The footer shows the commands. A caret means the Ctrl key, so
  `^O` is `Ctrl+O` (write out, which saves) and `^X` is `Ctrl+X` (exit). `^G`
  opens the help.
- **Saving when exiting.** Exiting with unsaved changes asks whether to save. A
  reply of no discards them.
- **Configuration.** `~/.nanorc` changes behavior.
- **Not a Vim replacement.** It has no modes and far fewer commands, which makes
  it simple to use and limited for larger edits.

## Sources

- <https://www.nano-editor.org/docs.php>
- `man nano`, and `^G` inside nano
