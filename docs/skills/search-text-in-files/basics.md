---
skill: Search text in files
level: basics
prereqs:
  - skill: open-a-terminal
    level: basics
  - skill: verify-an-answer
    level: basics
parent: null
sub-skills: []
symptoms:
  - find which file contains a word
  - search a log file for an error
  - list every line that mentions something
  - grep prints nothing
tools: [grep, find, xargs, rg, awk, sed]
parameters:
  - text: the word, phrase or pattern to find
  - where: the file or directory to look in
returns: each matching file or line
effects: none
artifacts: [the list of matches, and your notes on the method you used]
resume: Search text in files and logs
keywords: [search, grep, find, logs, cookbook, recipe, troubleshooting, command line]
time: 1
weight: 8
---

# Search text in files (basics)

## Problem

You need to find where some text appears: which file mentions a name, which
lines of a log contain an error, or why a search you ran printed nothing.

## Before you start (preconditions)

- You know which file or directory to look in.
- The files are readable text, and you may read them.
- You know whether you are matching the text exactly or with a pattern.

## Done when (postconditions)

- You can name every file or line that matches, or you know that none do.
- Nothing was changed: no file was edited, moved or deleted.

## Recommended method (solution)

Tools you will use: `grep`, and `find` with `xargs` when the files must be picked
by name first.

1. Decide where to look.
2. Decide whether the text is exact or a pattern.
3. Run a read-only search.
4. Read the matches, and the exit status when nothing matches.
5. Confirm nothing changed.

## Alternatives (other methods)

`rg`, `awk` and `sed -n` with a pattern can meet the same conditions.

## Tasks (worked examples)

None yet.

## Requirements

- [ ] Search one file and one directory for text, and say what each result means.
- [ ] Say whether your command could change anything, and why not.
- [ ] Find what each option you used does in a source you checked, and record it
      in your manual.
- [ ] Explain why a search that finds nothing is or is not an error.

## Bring to your mentor

- Your notes entry, in your own words, with the sources you checked
- The command you used and its output

## Mentor sign-off

Give the learner a directory and three things to find, one of which is absent.
Pass if they find the two that exist, correctly report the absent one and show
that nothing changed.
