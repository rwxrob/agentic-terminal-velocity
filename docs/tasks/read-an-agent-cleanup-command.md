---
task: Read an agent cleanup command
skills:
  - skill: read-grep-and-find-commands
    level: basics
arguments:
  command: "find . -name '*.log' -mtime +30 -print0 | xargs -0 rm -f"
goal: Decide whether this command is safe to approve in a project directory
success:
  - States where it looks, what it matches and what it does to each match
  - Says that it deletes files without asking
  - Writes a preview version that deletes nothing
---

# Read an agent cleanup command

An agent proposes this to free up space:

```sh
find . -name '*.log' -mtime +30 -print0 | xargs -0 rm -f
```

Apply [Read grep and find commands (basics)](../skills/read-grep-and-find-commands/basics.md)
to it, then decide whether to approve it. Write your answers before you run
anything.

## Success

- [ ] You stated where it looks, what it matches and what it does
- [ ] You said it deletes without asking
- [ ] You wrote a preview that deletes nothing
