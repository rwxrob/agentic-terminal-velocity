---
skill: Review agent commands
level: basics
prereqs:
  - skill: keep-a-manual
    level: basics
parent: null
sub-skills:
  - read-shell-pipelines
parameters:
  - command: a shell command or pipeline an AI agent asks to run
  - context: the directory and files it will act on
returns: approve, change or reject, with a reason
effects: none
artifacts: [a written decision with its reason]
resume: Review AI agent commands before running them
keywords: [AI agents, code review, shell, Unix, command line, security]
time: 2
weight: 10
---

# Review agent commands (basics)

An agent asks to run a command. You decide whether it runs. This skill is
making that decision from the text of the command, not from trust.

Not written yet: predicting what a command changes, and verifying a command the
way the agent ran it.

## Requirements

- [ ] Say what the command does, in one sentence, before it runs.
- [ ] Name every file or system it changes.
- [ ] Say what could go wrong.
- [ ] Decide to approve, change or reject, and say why.

## Bring to your mentor

- Your written decisions for three commands

## Mentor sign-off

Give the learner three real agent commands they have not seen. Pass if they
make a correct prediction, list the changes and reach a sound decision for
each.
