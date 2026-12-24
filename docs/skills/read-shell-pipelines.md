---
skill: Read shell pipelines
parent: review-agent-commands
sub-skills:
  - read-grep-and-find-commands
parameters:
  - pipeline: a command made of stages joined by `|`
returns: what each stage takes in, does and passes on
effects: none
artifacts: [a written explanation of each stage]
resume: Read and explain multi-stage Unix shell pipelines
keywords: [shell, bash, Unix, pipelines, command line]
---

# Read shell pipelines

A pipeline is a chain of small programs where the output of each becomes the
input of the next. Read it left to right, one stage at a time, and write down
what is flowing between the stages.

## Sub-skills

- [Read `grep` and `find` commands](read-grep-and-find-commands.md)

Not written yet: `sed`, `awk`, the small tools (`sort`, `uniq`, `cut`, `tr`,
`wc`) and `jq`.

## Can you

- [ ] Split a pipeline at each `|` and name each stage's program
- [ ] Say what each stage receives and what it passes on
- [ ] Say where the final output goes (screen, file or another command)

## Mentor sign-off

Give the learner a pipeline of four or more stages. Pass if they explain
every stage and the data between stages without running it.
