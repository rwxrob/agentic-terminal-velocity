---
skill: Read `grep` and `find` commands
parent: read-shell-pipelines
sub-skills: []
parameters:
  - command: a command that uses `grep`, `find`, `xargs` or a mix
returns: what it searches, where, what it matches, and what happens to each match
effects: none
artifacts: [a written explanation, and a preview command when the original changes files]
resume: Read and explain `grep`, `find` and `xargs` commands used to search and act on files
keywords: [grep, find, xargs, shell, Unix, search, command line]
---

# Read `grep` and `find` commands

Agents use `grep` to search inside files and `find` to locate files. They often
join them with `xargs`, which runs a command on each result. Three questions
cover almost every case:

1. **Where** does it look? The path argument (`.`, `src`, `/var/log`).
2. **What** does it match? The pattern, name test or other filter.
3. **What happens** to each match? Printed, counted, or acted on.

## Example

```sh
find . -name '*.log' -mtime +30 -print0 | xargs -0 rm -f
```

- **Where:** `.`, the current directory and everything under it.
- **What:** files named `*.log` last modified more than 30 days ago.
- **What happens:** `rm -f` deletes each one, with no prompt.
- **Why `-print0` and `-0`:** they separate names with a null byte, so names
  with spaces survive.

Changing `rm -f` to `ls -l` turns this into a safe preview of what would be
deleted.

## Can you

- [ ] Say where the command looks, what it matches and what happens to matches
- [ ] Tell a read-only command from one that changes or deletes files
- [ ] Say what `-r`, `-i`, `-n`, `-name`, `-mtime`, `-print0` and `xargs -0` do
- [ ] Rewrite a destructive command as a preview

## Mentor sign-off

Give three commands, one read-only, one that deletes and one that rewrites
files. Pass if the learner gets where, what and what-happens right for each,
and flags the two that change files.
