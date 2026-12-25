# `grep`

`grep` prints the lines of its input that match a pattern. Agents use it to
search code and logs, and as a filter stage in a pipeline.

OpenCode also has its own `grep` tool that searches file contents. It is a
separate tool from the `grep` command, with its own permission action. A shell
command that starts with `grep` runs the system program.

## In a nutshell

- **Use it to:** print the lines that match a pattern.
- **Changes things:** No, it only reads.
- **Differs on macOS and Linux:** Linux usually has GNU grep, which supports `-P`. macOS has BSD grep, which does not.

## What you see in an agent session

- `grep -rn 'pattern' path` to search files under a directory, with line numbers
- `... | grep -v pattern` to drop lines, and `... | grep -c pattern` to count them
- `grep -l pattern files` to list files that match
- `grep -E`, `grep -F` and `grep -P` to choose the pattern language

## What decides what a command does

- **Pattern language.** By default, basic regular expressions. `-E` uses
  extended ones, `-F` treats the pattern as plain text, and `-P` uses
  Perl-compatible ones where supported.
- **Common options.** `-i` ignores case, `-v` inverts the match, `-r` recurses,
  `-n` prints line numbers, `-o` prints only the matched part, `-l` prints file
  names, `-c` counts, `-q` prints nothing and only sets the exit status.
- **Exit status.** `0` if a line matched, `1` if none did, `2` on an error. A
  pipeline stage that finds nothing therefore "fails", which matters under
  `set -e` and `pipefail`.
- **Effects.** `grep` only reads. It changes nothing unless its output is
  redirected to a file.

## macOS and Linux differences

- Linux usually has GNU grep, which supports `-P`. macOS ships a BSD `grep`,
  which does not support `-P` and differs in some options and in how it handles
  some patterns. A command from an agent that works on Linux may fail on macOS.

## Sources

- <https://www.gnu.org/software/grep/manual/grep.html>
- `man grep`
