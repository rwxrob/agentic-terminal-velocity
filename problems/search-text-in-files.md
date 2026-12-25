# Search text in files

Find where some text appears: which file mentions a name, which lines of a log
contain an error, or why a search printed nothing.

## Symptoms

- I need to find which file contains a word.
- I want to search a log file for an error.
- I want every line that mentions something.
- `grep` printed nothing.

## Before you start

- You know which file or directory to look in.
- The files are readable text, and you may read them.
- You know whether the text is exact or a pattern.

## Done when

- You can name every file or line that matches, or you know that none do.
- Nothing was changed: no file was edited, moved or deleted.

## Recommended method

Use [grep](../tools/grep.md). When the files must be picked by name first, use
`find` with `xargs`.

1. Decide where to look.
2. Decide whether the text is exact or a pattern.
3. Run a read-only search.
4. Read the matches, and the exit status when nothing matches.
5. Confirm that nothing changed.

## Which tool and why

| Need | Reach for | Why |
| --- | --- | --- |
| Lines in files that match a pattern | `grep` | It exists for exactly this and is on every system |
| Files picked by name, then searched | `find` with `xargs grep` | `find` selects files, `grep` searches them |
| Matches inside a column of output | `awk` | It matches against one field instead of the whole line |
| Print a range of lines around a match | `sed -n` | It addresses lines by number or pattern |
| Fast search of a large source tree | `rg` | It is quicker, but it is not installed everywhere |

## Alternatives

`rg`, `awk` and `sed -n` can all meet the same conditions. An AI agent often
chooses `grep -rn`, so that is the form to know how to read.

## Worked examples

None yet.
