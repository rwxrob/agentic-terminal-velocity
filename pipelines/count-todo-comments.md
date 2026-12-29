# Count the TODO comments in `.go` files

An agent runs this to see how much unfinished work is left in a project.

## The pipeline

```sh
grep -rn 'TODO' src --include='*.go' | wc -l
```

## In one sentence

It searches every `.go` file under `src` for the text `TODO` and prints how many
matching lines it found.

## Stages

| # | Command | What it does | Takes in | Passes on | Changes things? | Reference |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `grep -rn 'TODO' src --include='*.go'` | Searches `src` and everything under it, only in files named `*.go`, for lines containing `TODO`. `-r` recurses, `-n` adds the file name and line number. | The files on disk | One line per match, as `file:line:text` | No, it only reads | cheat sheet: `grep` |
| 2 | `wc -l` | Counts the lines it receives. | Standard input from stage 1 | One number | No | cheat sheet: `wc` |

The `|` joins the stages: the output of stage 1 becomes the input of stage 2.

## Trace

With these files:

```text
src/a/main.go     line 2: // TODO fix      line 4: // TODO again
src/b.go          line 1: // TODO other
src/note.txt      (not a .go file, so it is skipped)
```

Stage 1 prints:

```text
src/b.go:1:// TODO other
src/a/main.go:2:// TODO fix
src/a/main.go:4:// TODO again
```

Stage 2 counts those three lines and prints:

```text
3
```

The order of the lines from stage 1 can vary, and it does not change the count.

## What it changes

Nothing. Neither stage writes a file. The pipeline's exit status is the one from
`wc`, which is `0` whenever it runs. If nothing matches, stage 1 exits `1` and
prints nothing, and `wc` still prints `0`, so the pipeline reports success with a
count of zero.

## Before you approve

- Where does it look? Under `src`, relative to where it is run.
- What does it match? The literal text `TODO`, in `.go` files only, so a `TODO`
  in another kind of file is not counted.
- Does it count TODOs or lines? Lines. A line with two `TODO`s counts once.
- Does it write anything? No.

## Variants

- `rg -c TODO` prints a count per file instead of one total.
- `grep -rn TODO src | wc -l` drops the file filter and counts every kind of
  file.
- `grep -rc` prints a count per file.
