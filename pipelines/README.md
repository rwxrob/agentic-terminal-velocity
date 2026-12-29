# Pipelines

Real pipelines of the kind AI agents run, taken apart one stage at a time. Each
entry says what the whole pipeline does, what every stage does and what flows
between the stages, whether it changes anything, and what to check before you
approve it. The command-by-command reference lives in the
[Linux Command Line Field Guide](https://github.com/rwxrob/linux-command-line-field-guide).
An entry points to the field guide for each command instead of repeating it.

## How to read an entry

1. **The pipeline.** The text an agent would run.
2. **In one sentence.** What it does, for a reader who only wants the answer.
3. **Stages.** A table with one row per stage: the command, what it does, what
   it takes in, what it passes on and whether it changes anything.
4. **Trace.** A small made-up input run through the stages, so the data can be
   seen moving.
5. **What it changes.** Which files or systems are affected, and how the
   pipeline ends (its exit status).
6. **Before you approve.** The questions a careful reader asks.
7. **Variants.** Other forms agents write for the same job.

## Entries

- [Count the TODO comments in `.go` files](count-todo-comments.md): a read-only
  search that ends in a number.
- [Delete log files older than 30 days](delete-old-log-files.md): a pipeline
  that changes things, with a safe preview.
- [Find the most common values in JSON](top-values-from-json.md): a data
  pipeline that ends in a ranked list.
