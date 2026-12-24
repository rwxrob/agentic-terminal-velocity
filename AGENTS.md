# Repo rules

These apply to this repo, on top of the global rules.

## This repo trials OCMS v2

This repo follows the OCMS v2 specification, which lives in the `ocms` repo at
`spec/v2.md` (reasons in `spec/v2-plan.md`). Read it first. It is the source of
truth, so its rules are not repeated here. The spec is not yet approved, and
this repo applies it to find problems before it is.

The spec says a repo has exactly one kind. While the work is staged in one repo,
each kind is a top-level directory named exactly as its future repo:

| Directory | Kind | Holds |
| --- | --- | --- |
| `terminal-skills` | skills | Abstract skills and their levels, with no tools or methods |
| `terminal-skills-unix` | methods | Methods and tool pages for a Unix-style terminal |
| `terminal-skills-opencode` | methods | Methods and the tool page for OpenCode |
| `agentic-terminal-user` | role | The role, its levels, abilities, projects, tasks and case |
| `agentic-terminal-user-opencode` | edition | The role at a tag plus the methods repos chosen |

`docs/_old` holds the archived drafts and is only source material.

### Staging rules

- A reference is written `repo@tag/path`, with no `.md`, as the spec says. While
  staged, it maps to `./repo/path.md` and the tag is ignored. Every reference
  pins `v0.1.0`, the intended first tag.
- A link between two files in the same directory tree is an ordinary Markdown
  link. Never link from one staged repo to another, because they will be
  separate repos.
- Run `scripts/coverage` before every commit. It checks that every reference
  resolves, and it reports gaps (role skills no methods repo covers or no task
  exercises). It exits nonzero on a problem.
- `ocms-v2-trial.md` records the problems found. Add to it as they come up.
- When the spec is approved, each directory becomes its own repo, tagged
  `v0.1.0`, and this one keeps the edition.

### Rules that apply here

- Skills are verb-phrase slugs that never name a tool, a method or a technique,
  and they never teach. Anything about a tool or a way of doing it goes in a
  methods repo.
- There is no front matter and no YAML. There is no `time` and no `weight`.
- A claim is made for a whole role and never for a skill. Do not write mentor
  rubrics or sign-off lists in skills.
- A role links only to skills. It may state abilities, projects and a case.
- Projects and tasks state goals, arguments and success criteria and never
  methods.
- A methods file has the same path as the skill level it fulfills. A method may
  carry a `Symptoms` section, written in everyday words, so a learner can find
  it by what is wrong.
- Never put slashes in branch names or number prefixes on file names, per the
  global rules. Skill level files are the spec's own `1.md` to `4.md`.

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
in every module: define each term the first time it appears, never assume a
tool is installed, and never use "just" or "simply".

**Tone:** direct, calm and competent, like a patient guide. No childish framing,
no hype and no fear. The reader is not warned about danger, they are given the
ability to see what is happening. The fun comes from curiosity and small
puzzles solved, not from silly framing. Humor is fine when it is light and
does not replace the explanation.

**Safety:** the first lessons use a practice folder and read-only commands.
Explain what a command does before showing any that changes or deletes files.

**Memory:** make skills stick with repeated tasks (the same skill called with
new arguments), real agent transcripts and later modules that reuse earlier
skills. Use a short plain mnemonic only where it helps, with no story around it.
