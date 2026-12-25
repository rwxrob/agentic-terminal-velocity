# Workshop

Making new tools, and writing software. The Unix idea is that new software is
made by putting existing commands together, so the line between using the
terminal and making something is thin. Each project climbs it one step at a time:

1. **A one-liner:** a single command that does a job.
2. **A pipeline:** several commands joined, which is the language of agents.
3. **A script:** the pipeline saved in a file, with arguments, a usage message
   and exit codes.
4. **A tool:** a script that behaves like a Unix command. It reads standard
   input, writes standard output, has `--help` and works inside other pipelines.
5. **A program:** the same behavior written in a real programming language,
   once a job outgrows a pipeline.
6. **An app:** something interactive.

Every project has a goal, the tools it composes and a deliverable that runs. It
can be done by hand, or by asking an AI agent to write it and then reading what
it wrote and checking that it does what it claims.

## Scope

Writing software is in scope when the result behaves like a command: it takes
arguments and input, prints output, returns an exit status and can be used in a
pipeline, so a person can run it from a terminal and an agent can call it. The
tools for writing software that run in a terminal, such as version control, a
build tool, a language's own command and a test runner, are covered in
[tools](../tools/README.md), and goals such as keeping a history of changes or
checking that a program still works belong in [problems](../problems/README.md).

Large-scale engineering is out of scope: architecture, frameworks, web
applications, graphical programs and team practice.

Which language or languages the programs use is not decided yet.

## Projects

None yet.
