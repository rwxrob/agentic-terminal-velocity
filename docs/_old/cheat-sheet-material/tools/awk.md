# `awk`

`awk` is a small language for processing text one line (record) at a time,
split into fields. Agents use it to pull columns out of output and to do simple
counting and totals.

## In a nutshell

- **Use it to:** split each line into fields and act on them, such as pulling out a column or adding up numbers.
- **Changes things:** Not unless the program writes files or runs commands.
- **Differs on macOS and Linux:** The macOS `awk` lacks the GNU extensions found in `gawk`.

## What you see in an agent session

- `awk '{print $1}'` to print the first field of every line
- `awk -F: '{print $1}' /etc/passwd` to split on a different separator
- `awk '$3 > 100'` to print lines where a condition is true
- `awk '{sum += $2} END {print sum}'` to add up a column
- `awk 'NR > 1'` to skip a header line

## What decides what a command does

- **Program shape.** A program is a series of `pattern { action }` pairs. A
  missing pattern matches every line, and a missing action prints the line.
  `BEGIN` runs before the first line and `END` after the last.
- **Fields and variables.** `$0` is the whole line, `$1`, `$2` and so on are
  fields, `NF` is the number of fields, `NR` is the line number and `FS` is the
  input field separator, which `-F` sets.
- **Output.** `print` and `printf` write to standard output. Redirects inside the
  program (`print > "file"`) write files, and `system()` runs shell commands, so
  `awk` is read-only only when its program uses neither.
- **Arrays and functions.** Associative arrays and user-defined functions are
  part of the language, so a long `awk` program is real code to read.

## macOS and Linux differences

- Linux often has `gawk` or `mawk`, and macOS has BSD `awk` (the "one true awk").
  They agree on the POSIX core above. GNU extensions such as `gensub`,
  `asort`, `-i inplace`, `PROCINFO` and `\y` word boundaries are not available
  in the macOS `awk`.

## Sources

- <https://www.gnu.org/software/gawk/manual/>
- POSIX: <https://pubs.opengroup.org/onlinepubs/9699919799/utilities/awk.html>
- `man awk`
