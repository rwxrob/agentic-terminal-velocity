# `sed`

`sed` is a stream editor: it reads lines, applies editing commands to each one
and prints the result. Agents use it for targeted substitutions and for editing
files in place.

## In a nutshell

- **Use it to:** edit a stream of text, most often by substituting one pattern for another.
- **Changes things:** Not unless you use `-i`, which rewrites the file. Otherwise it prints the result.
- **Differs on macOS and Linux:** `-i` needs an argument on macOS, so a Linux command with `-i` can fail there.

## What you see in an agent session

- `sed 's/old/new/g' file` to substitute text and print the result
- `sed -i 's/old/new/g' file` to change the file itself
- `sed -n '10,20p' file` to print only lines 10 through 20
- `sed '/pattern/d'` to delete matching lines
- `sed -E` to use extended regular expressions

## What decides what a command does

- **Standard output versus in place.** Without `-i`, `sed` writes the edited text
  to standard output and leaves the file alone. With `-i`, it rewrites the file.
  This one option is the difference between previewing and changing.
- **Commands.** `s` substitutes, `d` deletes, `p` prints, `y` transliterates.
  `-n` turns off automatic printing, so only `p` produces output.
- **Addresses.** A line number, a range (`1,5`), a pattern (`/foo/`) or `$` (the
  last line) limits which lines a command applies to.
- **Substitution flags.** `g` replaces every match on a line instead of the first,
  and `i` ignores case in GNU `sed`. The delimiter can be any character, so
  `s|a/b|c|` is valid.
- **Commands that reach beyond the stream.** `w` writes lines to a file, and the
  GNU extension `e` runs a command. They are rare in agent output and worth a
  closer look when they appear.

## macOS and Linux differences

- **In-place editing.** GNU `sed` (Linux) accepts `-i` alone or with a suffix
  (`-i.bak`). BSD `sed` (macOS) requires an argument after `-i`, so a command
  written for Linux, `sed -i 's/a/b/' file`, fails or misbehaves on macOS, where
  the equivalent is `sed -i '' 's/a/b/' file`.
- **Regular expressions.** `-E` works on both for extended syntax. `-r` is a GNU
  alias, and some escapes (such as `\+` and `\|` in basic syntax) are GNU
  extensions.

## Sources

- <https://www.gnu.org/software/sed/manual/sed.html>
- POSIX: <https://pubs.opengroup.org/onlinepubs/9699919799/utilities/sed.html>
- `man sed`
