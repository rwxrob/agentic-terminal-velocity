# OCMS v2 trial: problems found

This records what happened when the OCMS v2 specification (`spec/v2.md` in the
`ocms` repo) was applied to this repo. The spec is not yet approved. Each item
says what happened, why it matters and the options. Nothing here changes the
spec. It is for the author to decide.

## What worked

- The one-repo staging was enough to try all four kinds. `scripts/coverage` is
  about 100 lines of bash and checks reference resolution, role gaps, task gaps
  and resume lines.
- The bootstrap graph (a browser assistant unlocks the terminal, which unlocks
  the rest) fits inside one skills repo with no cycle, because a prerequisite
  names a level and not a whole skill.
- Composition worked. `review-agent-command` is a composite of
  `explain-shell-command`, which is also exercised by tasks directly, so it
  passes the "used in more than one place" test.
- The gap report found a real gap: `chat-with-an-assistant/1` is covered by no
  methods repo.

## Problems

### Required tools have no home

The role must require Vim, Neovim, nano, tmux, bash, sed, awk, grep and
OpenCode. A role links only to skills and never to a methods repo, and a skill
never names a tool, so no file can say it. The earlier `tools` list of the role
was dropped.

Options: (a) state them as abilities, which employers do write ("proficient with
Vim") but abilities are never earned or validated, so the requirement could not
be checked; (b) add a role-level concept of required methods or tools; (c) leave
it to the edition, which chooses methods repos but does not require anything.

### A claim cannot carry tool keywords

A claim names a role and a level only. A job posting asks for "Vim" and "tmux" by
name, and nothing in a claim, a role or a skill can contain those words. They
exist only in methods repos and the edition.

### The line between a subject and a method

This course's subject is tool-shaped: Unix commands and pipelines. The slug rule
forced `explain-shell-command` and `search-text-in-files`. The word "shell" stays
in a slug. It is the thing being explained and not the way of explaining it, but
the spec does not draw that line, and `scripts/coverage` has to guess with a list
of tool names.

### Tasks must contain commands

The tasks "Read an agent cleanup command" and "Read an agent search command" have
a command line as their argument, such as `find . ... | xargs -0 rm -f`. It
names tools, because it is the data under review. The spec says tasks never name
tools or techniques. Arguments need an explicit exemption.

### Problem-first content has no home in a skill

The cookbook and troubleshooting structure (a problem in the person's words,
symptoms, the vocabulary bridges, keywords) has no section in a skill. The only
searchable text in a skill is its resume line. I moved a `Symptoms` section into a
methods file, where a learner will rarely look first. Symptoms are not tied to a
tool, so an optional `Symptoms` section in a skill would fit.

### Mentors lose their guide

A claim is validated per role and never per skill, so the skill rubrics ("Bring
to your mentor" and "Mentor sign-off") went away. A mentor now has seven skills'
postconditions and nothing that says what to ask. Evidence for a claim (notes,
transcripts) is no longer described anywhere. An optional "For the mentor"
section in a role level would restore it.

### Titles are title case, and the house linter wants sentence case

The spec says a skill title is in title case. The global `rumdl` configuration of
the author enables MD063 in sentence case. I added a `.rumdl.toml` with
`[MD063] style = "title-case"` in each directory where the spec mandates it (the
skills repo, the role repo and the edition), and left the methods repos in
sentence case because the spec is silent about them. The spec should either say
that titles of other kinds follow the house style or specify them.

### Reference tags make every pin an edit

Every reference carries its tag, so a role or methods repo that moves its pin must
rewrite every reference. Here that is 40 or more lines for a patch. The plan calls
a pin "like a dependency pinned in a lock file", but a lock file is in one
place. Also, nothing is tagged during development. I pinned an intended `v0.1.0`.
Options: pin once per repo in a manifest and write short references, or define a
convention for unreleased work.

### The edition's name and the course's name

The repo is named `agentic-terminal-velocity`, the name of the course. An
edition must be named with its role's slug as the prefix, so it becomes
`agentic-terminal-user-opencode`, with the title "OpenCode-Centric Agentic
Terminal User". The role name already contains the approach, so the adjective-first
title is clumsy. The course name has no home because courses are outside the spec.

### Methods repos cannot build on each other

The OpenCode method for reviewing a command needs the Unix method for explaining
one. A methods repo depends on a skills repo only, so I had to refer to the skill
instead of the method. Methods of one repo may compose into submethods, but there
is no way to compose across repos except by the edition's load order.

### Tool pages belong to tools, not skills

The nine tool pages (bash, grep, sed, awk, tmux, Vim, Neovim, nano, OpenCode) are
reference material about a tool. A methods repo is organized around the skills it
fulfills, so these pages fulfill no skill in particular. The spec calls them
"manuals", but nothing says how a manual is listed or found.

### A skill that needs no method is a permanent gap

`chat-with-an-assistant/1` needs only a browser, so no methods repo has anything
to add. The coverage check reports it as a gap in every edition. Gaps are allowed,
but this one is noise that hides real ones.

### No index for a skills repo

A skill is a directory of level files, so a skills repo shows a long list of
directories. The spec defines the README of a role and an edition but not of a
skills or methods repo, so I wrote them freehand.

### Level files named with digits

The spec's `1.md` to `4.md` and the global rule against number prefixes on
Markdown files look alike. They are not the same thing (a level name versus an
ordering prefix), but a reader or a tool applying the global rule would flag
them. The rule should say so.

### Learning prerequisites have no home

The old prerequisites (a computer, a keyboard, an internet connection) are not
abilities of a job and not a skill. I put them in the preconditions of the first
skill and one ability in the role README. A role cannot say what a learner needs
before starting.
