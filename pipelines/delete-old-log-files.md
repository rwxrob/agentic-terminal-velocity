# Delete log files older than 30 days

An agent runs this to free up space. Unlike the entry before it, this pipeline
changes things.

## The pipeline

```sh
find logs -name '*.log' -mtime +30 -print0 | xargs -0 rm -f
```

## In one sentence

It finds every file ending in `.log` under `logs` that was last modified more
than 30 days ago, and deletes each one without asking.

## Stages

| # | Command | What it does | Takes in | Passes on | Changes things? | Reference |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `find logs -name '*.log' -mtime +30 -print0` | Walks `logs` and everything under it. Keeps names that match `*.log` and files last modified more than 30 days ago. `-print0` ends each name with a null byte instead of a newline. | The files on disk | A list of file names, each ending in a null byte | No, it only reads | field guide: `find` |
| 2 | `xargs -0 rm -f` | Reads the names, splits them on null bytes (`-0`) and runs `rm -f` with them as arguments. | Standard input from stage 1 | Nothing | **Yes. It deletes the files.** `-f` never asks, and ignores files that do not exist. | field guide: [`xargs`](https://github.com/rwxrob/linux-command-line-field-guide#xargs), `rm` |

## Why `-print0` and `-0`

File names can contain spaces. Without them, a file named `old 2.log` would be
split into `old` and `2.log` and `rm` would act on the wrong names. A null byte
cannot appear in a file name, so it is a safe separator.

## Trace

With these files:

```text
logs/old1.log     modified 40 days ago
logs/old 2.log    modified 40 days ago     (a space in the name)
logs/new.log      modified today
```

Stage 1 passes on the two old names, each ending in a null byte. Stage 2 runs
`rm -f` on `logs/old1.log` and `logs/old 2.log` together. `logs/new.log` is not
touched.

## What it changes

It deletes files, and deleted files do not go to a trash. The pipeline ends with
the exit status of `xargs`, which is `0` when every `rm` succeeded.

## Before you approve

- What is the starting point? `logs`, relative to where it is run. In another
  directory it would delete different files.
- What does it match? Names ending in `.log` and a modification time over 30 days
  ago. Anything else is safe.
- Can it be undone? Not by the pipeline. Ask what a backup or a version history
  holds.
- Does it ask? No. `-f` suppresses prompts.

## Preview it first

Replace the destructive stage with one that only lists, and look at the result:

```sh
find logs -name '*.log' -mtime +30 -print0 | xargs -0 ls -l
```

This names exactly the files the real pipeline would delete and changes
nothing. Run it, check the list and only then approve the real one.

## Variants

- `find logs -name '*.log' -mtime +30 -delete` does the same job in one command.
  Its position matters, because `-delete` before the tests deletes everything.
- `find logs -name '*.log' -mtime +30 -exec rm -f {} +` uses `-exec` where this
  one uses `xargs`.
