# Repo rules

These apply to this repo, on top of the global rules.

## Name skills like a job posting

Name every skill, module and learning objective for a human the way a job
posting lists it: a short verb phrase that starts with a plain base-form verb
and names something a person can do and show.

- Write `Read shell pipelines`, not `Reading shell pipelines`.
- Write `Review agent commands before approving them`, not `Command review` or
  `Understanding approvals`.
- Write `Prompt for readable pipelines`, not `Prompt engineering`.

Gerunds (`-ing` forms) and bare topic nouns describe a subject, not a skill, so
a learner cannot tell what they will be able to do. A verb phrase can be
checked: either the learner can do it or they cannot. This applies to titles,
headings, link text in indexes and the goal line of each module. File names
still follow the global rule (named for what they hold, no number prefixes).

## Skills, tasks and projects

Content is organized as three kinds of Markdown file. They map onto
programming, and the mapping is the design.

- A **skill** is the ability to carry out a **procedure**, as in Pascal: a
  procedure is called for what it does, not only for what it returns, so it
  can change things and leave artifacts. A skill is named with a verb phrase
  and declares its parameters, what it returns (which can be nothing), its
  effects and its artifacts. It breaks down into sub-skills the way a
  procedure calls smaller procedures, and it is done when its sub-skills are
  done. Skills are what go on a resume and match a job posting. The procedure
  itself is the checklist inside the skill file.
- A **task** is like a call with arguments. It applies one or more skills
  toward one specific goal, supplies concrete arguments for the skills'
  parameters, and has success criteria that either pass or fail. Success
  covers the expected artifacts existing and the unexpected effects not
  happening.
- A **project** is a collection of tasks that must all succeed.

Layout, with the order kept in indexes and never in file names:

- `docs/skills/` holds skills, one per file, with front matter (`skill`,
  `parent`, `sub-skills`, `parameters`, `returns`, `effects`, `artifacts`,
  `resume`, `keywords`). A skill with no side effects sets `effects: none`.
- `docs/tasks/` holds tasks, with front matter (`task`, `skills`,
  `arguments`, `goal`, `success`).
- `docs/projects/` holds projects, with front matter (`project`, `tasks`,
  `goal`).
- `docs/README.md` indexes all three. Streams, videos and courses order the
  same files differently by using their own lists.

Every skill has a checklist the learner can self-check and a rubric a mentor
can use for sign-off. Write the `resume` line in the wording a job posting
would use, so a person or an agent can match it.

## Thesis, audience and tone

**Thesis:** AI agents act through the terminal. The people who can read the
commands stay in control. This book is about power, not speed. Do not sell
speed.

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
