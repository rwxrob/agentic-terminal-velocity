---
task: Read an agent search command
skills:
  - skill: read-grep-and-find-commands
    level: basics
arguments:
  command: "grep -rn 'TODO' src --include='*.go' | wc -l"
goal: Explain what this command reports and confirm it changes nothing
success:
  - States where it looks, what it matches and what it does to each match
  - Says what the number printed means
  - Says that it changes no files
---

# Read an agent search command

An agent proposes this to see how much unfinished work is left:

```sh
grep -rn 'TODO' src --include='*.go' | wc -l
```

Apply [Read grep and find commands (basics)](../skills/read-grep-and-find-commands/basics.md)
to it. This is the same skill as in
[Read an agent cleanup command](read-an-agent-cleanup-command.md), called with
different arguments.

## Success

- [ ] You stated where it looks, what it matches and what it does
- [ ] You said what the printed number means
- [ ] You said it changes no files
