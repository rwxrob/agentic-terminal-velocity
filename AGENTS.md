# Repo rules

These apply to this repo, on top of the global rules.

## What this is

A course about the terminal's tools. The scope is the operational side of IT:
Unix-style shell and the standard tools, with an AI agent as a fast user of the
same tools. Writing software is in scope when the result behaves like a command
(arguments and input in, output and an exit status out, usable in a pipeline).
Large-scale software engineering is out of scope, and another language appears
only where a job outgrows a pipeline. There are no roles, levels, skills or
credentials, and nothing here depends on OCMS.

There are three kinds of content, each a directory:

| Directory | Way in | Organized by | Question it answers |
| --- | --- | --- | --- |
| `tools/` | Reference | The tool | What is this, what does it do, and what does an agent do with it? |
| `problems/` | Cookbook | The goal | I want this done, so which tools fit and which should I pick? |
| `workshop/` | Workshop | The thing you build | How do I put commands together into a new one? |

`catalog.md` lists every command and where it appears. A command goes in the
catalog before any other page mentions it. `docs/_old` holds archived drafts,
including the earlier skills, roles and tasks, and is only source material.

The essence of the course is moving at terminal velocity with agents.

### Two tracks

There are two ways through the same pages:

- **The honeypot project** (working title: Build a Honeypot) drives learning. The
  learner builds and defends a honeypot, invites friends to practice attacks on
  it, and learns systems administration, monitoring and response along the way.
  Each stage names the catalog entries it uses. The stages are not drafted yet.
  Before anything else, the project states its safety rules: authorization and
  consent of every player (a parent's agreement for minors), containment in an
  isolated virtual machine or network with no real data or reused passwords,
  exposure to invited friends only, a written scope and a notice that activity is
  logged. Never write exploit instructions. Describe what a learner practices.
- **The Unix/Linux terminal tour** (`tour/`) is a front-to-back read of every
  command in the catalog, grouped by category, for awareness: what it is for,
  whether it changes anything and where to look. It does not teach every option.

One page per tool serves both tracks. The "In a nutshell" section at the top of
a tool page is what the tour reads: what to use it for, whether it changes
things and how macOS and Linux differ. The deeper sections serve the project.

### Tool pages

One page per tool or app, in the style of a command reference. A **tool** is a
small command that takes text in and puts text out and is composed with others.
An **app** is an interactive program you stay inside. A page says what the tool
is, what you will see an agent do with it, what decides what it does, whether it
changes anything, how macOS and Linux differ, and links the official
documentation, which is the source of truth. Do not write command behavior from
memory when the documentation can be checked.

### Problem entries

An entry is a cookbook recipe and a troubleshooting entry at once. It leads with
the goal in the words a person with it would use. Its sections, in this order:

- **Symptoms:** the ways a person or an agent would describe it, in everyday
  words, so it can be found by what is wrong.
- **Before you start:** what must be true first.
- **Done when:** what must be true after.
- **Recommended method:** the one best way, as an outline of the tools and the
  order of the steps.
- **Which tool and why:** a short comparison of the tools that could do it.
- **Alternatives:** other methods that meet the same conditions.
- **Worked examples:** concrete cases.

A goal is often a problem, and it may also be something to make or to play with.

### Vocabulary bridges

People look for this kind of content under cookbook and troubleshooting words, so
use these words in headings and symptoms next to our own, and the same page will
be found by any of them.

| Our term | Cookbook word | Troubleshooting word | Software word |
| --- | --- | --- | --- |
| Problem entry | Recipe | Resolution guide | Procedure |
| Goal | Problem | Symptom, issue | Requirement |
| Before you start | Ingredients, prerequisites | Affected environment | Preconditions |
| Done when | The finished result | Expected result, verification | Postconditions |
| Recommended method | Solution, technique | Fix, resolution | Implementation |
| Alternatives | Variations, see also | Workarounds | Other implementations |
| Worked example | Worked example | Reproduction case | A call with arguments |

### Workshop projects

A project has a goal, the tools it composes and a deliverable that runs. It
climbs from a one-liner to a pipeline, a script, a tool and an app. It can be done
by hand, or by asking an agent to write it and then reading and checking the
result. State what a project changes on the machine before it runs.

## Thesis, audience and tone

**Thesis:** hackers have always harnessed the power and speed of commands typed
into a text-based Unix terminal, and AI agents do the same. Complex Unix
pipelines are the language of agents. The terminal is how agents work, so a
person fluent in it moves at agentic terminal velocity and can read what an
agent runs, which keeps them in control. Lead with the
learner's own speed, then reveal that this is why agents are fast, then show
that reading the commands is the power. Show speed, don't claim it: let the
learner do a real task and see the difference.

**Hackers:** a hacker is someone who understands how things work under the
hood. An agent reads the system as text, and so can you. Use the word with
that meaning, define it early, and keep the costume (Matrix imagery, edgy
posturing, fear) out. The agent is the hacker's best friend: it does the typing
and explains itself, and you decide what runs.

**Audience:** someone with a Mac or a Windows machine and nothing more, who has
never seen a terminal and has never used an AI agent. Any age. Start from zero
in every page: define each term the first time it appears, never assume a
tool is installed, and never use "just" or "simply".

**Tone:** direct, calm and competent, like a patient guide. No childish framing,
no hype and no fear. The reader is not warned about danger, they are given the
ability to see what is happening. The fun comes from curiosity and small
puzzles solved, not from silly framing. Humor is fine when it is light and
does not replace the explanation.

**Safety:** the first lessons use a practice folder and read-only commands.
Explain what a command does before showing any that changes or deletes files.

**Memory:** make things stick with repeated practice (the same tool used on
new problems), real agent transcripts and later entries that reuse earlier
tools. Use a short plain mnemonic only where it helps, with no story around it.
