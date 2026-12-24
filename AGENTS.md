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

## Skills, levels, tasks, projects and roles

This system borrows from the Boy Scouts merit badge and rank system and from
the Open Credential Merit System (OCMS, in the `ocms` repo). The learner is in
charge. They study on their own, decide when they are ready, and ask a mentor to
validate what they did. A mentor facilitates and never dictates. A requirement
can often be met more than one way, so the learner has free agency.

Content is organized as kinds of Markdown file. They map onto programming, and
the mapping is the design.

- A **skill** is the ability to carry out a **procedure**, as in Pascal: a
  procedure is called for what it does, not only for what it returns, so it
  can change things and leave artifacts. A skill is named with a verb phrase
  and declares its parameters, what it returns (which can be nothing), its
  effects and its artifacts. A skill is like a merit badge.
- A **level** is one stage of a skill, named `basics`, `essentials`,
  `proficiency`, `excellence` or `mastery`, as in OCMS. Basics means
  conversant. Essentials means working knowledge. Proficiency means employable.
  Excellence and mastery go beyond. Levels are like scout ranks inside one
  badge. Each level is its own file.
- A **task** is like a call with arguments. It applies one or more skill levels
  toward one specific goal, supplies concrete arguments for the skills'
  parameters, and has success criteria that either pass or fail. Success
  covers the expected artifacts existing and the unexpected effects not
  happening.
- A **project** is a collection of tasks that must all succeed.
- A **role** is a named bundle of skill levels, like a rank or an OCMS
  credential. It is the headline a learner puts on a resume.
- The **case** is the one story that ties projects together as rooms. It is the
  recommended path, never the only one.

A skill breaks down into sub-skills the way a procedure calls smaller
procedures. A level of a parent skill requires the same level of every one of
its sub-skills. Skills are what go on a resume and match a job posting.

### Layout

Order lives in indexes and never in file names. Level names are words, not
numbers.

- `docs/skills/<skill>/<level>.md` holds one level of one skill.
- `docs/tasks/` holds tasks, `docs/projects/` holds projects and `docs/roles/`
  holds roles. Each is one file per item.
- `docs/tools/` holds one reference page per tool a learner uses, such as
  OpenCode. A tool page describes what the tool shows and does, summarized from
  its official documentation with the source linked. It never teaches a skill,
  and skills link to it for facts.
- `docs/case.md` holds the story, one short entry per room. Skills and tasks
  never carry plot.
- `docs/README.md` indexes everything. Streams, videos and courses order the
  same files differently by using their own lists.

### Front matter

- Skill level: `skill`, `level`, `prereqs`, `parent`, `sub-skills`,
  `parameters`, `returns`, `effects`, `artifacts`, `resume`, `keywords`, `time`
  and `weight`.
- Task: `task`, `skills` (each with `skill` and `level`), `arguments`, `goal`
  and `success`.
- Project: `project`, `tasks`, `goal`.
- Role: `role`, `skills` (each with `skill` and `level`), `tools` (the IDs of
  the pages in `docs/tools/` the role requires), `resume`.

`prereqs` is a list of `skill` and `level` pairs from other skills. A higher
level of a skill implicitly requires the lower levels of the same skill, so
those are not listed. Prerequisites attach to a skill and level, not to a whole
skill, so skills may depend on each other without a cycle (Basics of one skill
unlocks Basics of the next, and so on). `time` is the estimated hours for the
average learner and `weight` is how much the requirement matters, both as in
OCMS. A skill with no side effects sets `effects: none`. Write `resume` as one
line of no more than 50 characters, beginning with a capitalized verb, in sentence
case, with no ending punctuation, in the wording a job posting would use.

### Body of a skill level

A skill file defines what a learner must be able to do. It never teaches how.
The learner builds their own manual, in their own words, with an agent as a
research partner. The body has:

- **Requirements:** a checklist the learner can self-check. A requirement may
  offer options ("do one of the following"). Any task that meets the
  requirement counts, and a learner may propose their own task for a mentor to
  approve.
- **Bring to your mentor:** the evidence to show (notes, artifacts, keys).
- **Mentor sign-off:** a short rubric the mentor uses to say pass, needs work
  or missing.

### Problem-first operation skills

A skill for an operation (a job to get done, such as searching text in files) is
written like a cookbook recipe and a troubleshooting entry at once. It leads
with the problem, in the words a person with that problem would use. Its body
has these sections, in this order, before Requirements, Bring to your mentor
and Mentor sign-off:

- **Problem:** the situation in plain words, from the person's side.
- **Before you start (preconditions):** what must be true first.
- **Done when (postconditions):** what must be true after. A mentor checks these.
- **Recommended method (solution):** the one best-practice way, as an outline of
  the tools and the order of the steps, with no explanations. The learner
  researches each tool and writes the how and why in their own manual. Any
  method that meets the conditions passes.
- **Alternatives (other methods):** other methods that meet the conditions, by
  name only.
- **Tasks (worked examples):** links to the task files, each a concrete case.

Front matter adds `symptoms`, a list of the ways a person or an agent would
describe the problem in everyday words, so the skill can be found by what is
wrong and not only by the operation's name. In a skill, `tools` is a
non-exhaustive list of candidate tools (what you may need). In a role, `tools`
is the list of required tools.

### Vocabulary bridges

People look for this kind of content under cookbook and troubleshooting words,
so use these words in headings, `keywords` and `symptoms` next to our own.
The same page should be found by any of them.

| Our term | Cookbook word | Troubleshooting word | Software word |
| --- | --- | --- | --- |
| Operation skill | Recipe | Resolution guide | Procedure |
| Problem | Problem | Symptom, issue | Requirement |
| Before you start | Ingredients, prerequisites | Affected environment, prerequisites | Preconditions |
| Done when | The finished result | Expected result, verification | Postconditions |
| Recommended method | Solution, technique | Fix, resolution | Implementation |
| Alternatives | Variations, see also | Workarounds | Other implementations |
| Tools (candidates) | Ingredients, equipment | Tools needed | Dependencies |
| Task | Worked example | Reproduction case | A call with arguments |
| Explanation the learner writes | Discussion | Cause, root cause | Rationale |

Include `cookbook`, `recipe` or `troubleshooting` among a skill's `keywords`
when they apply, along with the tool names.

### Bootstrap

A learner starts with only a browser, so the first levels depend only on
lower levels of other skills. `chat-with-an-assistant` at basics needs nothing
and uses a browser. Terminal and agent skills build up from there.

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
