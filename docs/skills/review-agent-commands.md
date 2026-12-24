---
skill: Review agent commands before approving them
parent: null
sub-skills:
  - read-shell-pipelines
parameters:
  - command: a shell command or pipeline an AI agent asks to run
  - context: the directory and files it will act on
returns: approve, change or reject, with a reason
effects: none
artifacts: [a written decision with its reason]
resume: Review AI-agent-generated shell commands for correctness and risk before execution
keywords: [AI agents, code review, shell, Unix, command line, security, OpenCode]
---

# Review agent commands before approving them

An agent asks to run a command. You decide whether it runs. This skill is
making that decision from the text of the command, not from trust.

## Sub-skills

- [Read shell pipelines](read-shell-pipelines.md)

Not written yet: predict what a command changes, and verify a command the way
the agent ran it.

## Can you

- [ ] Say what the command does, in one sentence, before it runs
- [ ] Name every file or system it changes
- [ ] Spot what could go wrong
- [ ] Decide to approve, change or reject, and say why

## Mentor sign-off

Give the learner three real agent commands they have not seen. Pass if they
get a correct prediction, the list of changes and a sound decision for each.
