# `bash`

Bash is a Unix shell: the program that reads the commands you type (or an agent
sends) and runs them. Almost every command line in an agent transcript is Bash
syntax, so reading Bash is the base for reading everything else.

## In a nutshell

- **Use it to:** read and run commands, join them with pipes and redirects, and script them.
- **Changes things:** Whatever the commands it runs do.
- **Differs on macOS and Linux:** macOS ships Bash 3.2 and uses Zsh by default. Linux usually has a current Bash.

## What you see in an agent session

- The agent's `shell` tool runs commands in the host user's shell. OpenCode's
  permission scanner understands Bash, Zsh, POSIX `sh` and PowerShell syntax.
- Syntax that appears constantly: pipes (`|`), redirects (`>`, `>>`, `<`, `2>&1`),
  command lists (`;`, `&&`, `||`), command substitution (`$(...)`), variables
  (`$NAME`, `${NAME}`), globs (`*`, `?`, `[...]`), quoting (`'...'`, `"..."`),
  and here documents (`<<EOF`).
- `bash -c '<command>'` runs one command string in a new Bash.

## What decides what a command does

- **Quoting.** Single quotes keep text literal. Double quotes allow `$` and
  backticks to expand. Unquoted text is split on spaces and expanded by globs.
- **Expansion happens first.** Bash expands variables, substitutions and globs
  before the program starts, so the program sees the result, not what was typed.
- **Exit status.** Every command ends with a number: `0` means success and
  anything else means failure. `&&` runs the next command only after success,
  and `||` only after failure. `$?` holds the last status.
- **Redirects change files.** `>` creates or truncates a file, `>>` appends.
  A command that only reads can still overwrite a file through a redirect.
- **Interactive versus not.** A shell started with `bash -c` is not interactive
  and not a login shell, so it reads no `.bashrc`, `.bash_profile` or
  `.profile`, and aliases are not expanded. A command can therefore behave
  differently when you type it at your own prompt.

## macOS and Linux differences

- macOS ships Bash 3.2 as `/bin/bash`, and its default login shell is Zsh.
  Linux distributions usually ship a current Bash 5.x. Features added after
  3.2 (such as associative arrays and `mapfile`) do not work in the macOS
  system Bash.
- Windows has no Bash of its own. Using one means WSL2 or a similar layer.

## Sources

- <https://www.gnu.org/software/bash/manual/>
- `man bash`, and `help <builtin>` inside Bash
