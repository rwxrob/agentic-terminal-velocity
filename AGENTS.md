# Repo rules

These apply to this repo, on top of the global rules.

## What this is

This repo does one thing: it takes apart the pipelines AI agents run and says
what each stage does. The essence of the course is moving at terminal velocity
with agents, and the way to do that is to read what an agent runs.

The series is **Agentic Terminal Velocity Boost**, the playlist on the channel, and
this repo keeps the name `agentic-terminal-velocity`. It teaches how to read the
Unix pipelines an agent runs, using OpenCode with a Claude Pro login (Sonnet), and
how to have the agent teach while it works. It is a separate series from two
others: the Linux Command Line Field Guide, which builds the command reference
live, and the live Capture the Flag streams, which play CTF games Rob builds. They
overlap, and each stays on its own subject. (Source: `SERIES.md` and the
2027 plans Short in the videos repo, and the December 24 and 26 streams.)

The call to action is: "Boost your tech learning with AI agents that teach you the
Linux terminal command line, the core tech underneath what you are using to do
cool, employable stuff." Use it as written wherever the course asks someone to
start.

The plan for a learning mode (OpenCode over a Claude Pro login, narrating every
command, edit and read for a learner) is saved in `learning-mode/plan.md`. Read it
before building any part of that mode.

The command-by-command reference is not here. It lives in the Linux Command Line
Field Guide (the `linux-command-line-field-guide` repo, which is also a Linux
command line cheat sheet), where each command is an entry that opens with the
examples most people need. An entry here refers to the field guide's entry for
each command instead of repeating it. There are no roles, levels, skills or
credentials, and nothing here depends on OCMS. `docs/_old` holds archived
material, including the tool pages, the tour, the catalog and the cookbook and
workshop drafts that were meant for the field guide, and is only source
material.

### Pipeline entries

An entry is one real pipeline, in `pipelines/`, named for what it does. Its
sections, in this order:

- **The pipeline:** the exact text an agent would run, in a code block.
- **In one sentence:** what it does.
- **Stages:** a table with one row per stage: the command, what it does, what it
  takes in, what it passes on, whether it changes anything, and a reference to
  the field guide entry for each command (written as `field guide: name`, with
  the name linked to the entry on GitHub when the entry exists, such as
  `https://github.com/rwxrob/linux-command-line-field-guide#xargs`, and left as
  plain code until then).
- **Trace:** a small made-up input run through every stage, so the data can be
  seen moving. Run it before writing it down.
- **What it changes:** which files or systems are affected, and the exit status.
- **Before you approve:** the questions a careful reader asks.
- **Preview it first:** for any pipeline that changes things, a version that
  changes nothing.
- **Variants:** other forms agents write for the same job.

Choose pipelines agents actually run, and say what the agent is trying to do.
Never write behavior from memory when it can be run and checked. Test every
pipeline in a throwaway directory first, and keep an entry's claims to what the
test showed or the documentation says.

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
in every entry: define each term the first time it appears, never assume a
tool is installed, and never use "just" or "simply".

**Tone:** direct, calm and competent, like a patient guide. No childish framing,
no hype and no fear. The reader is not warned about danger, they are given the
ability to see what is happening. The fun comes from curiosity and small
puzzles solved, not from silly framing. Humor is fine when it is light and
does not replace the explanation.

**Safety:** the first lessons use a practice folder and read-only commands.
Explain what a command does before showing any that changes or deletes files.

**Memory:** make things stick with repeated practice (the same command seen in
new pipelines), real agent transcripts and later entries that reuse earlier
commands. Use a short plain mnemonic only where it helps, with no story around it.
