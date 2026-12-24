# Pipelines are AI literacy

Here's the premise of this entire book: **learning to create and understand highly complex Unix pipelines is fundamental to AI literacy now and for the foreseeable future.** Not _nice to have_. Fundamental.

A pipeline is a chain of small programs where the output of each becomes the input of the next. You will build them from `bash`, `sed`, `awk`, `jq`, `yq`, and the occasional bit of `python` when the problem outgrows a one-liner. Each tool does one thing. Together they can do almost anything with data.

```bash
curl -s https://example.com/data.json |
  jq -r '.items[] | select(.active) | .name' |
  sort | uniq -c | sort -rn | head
```

Read that line again. If you can read it, you can check it. If you can check it, you can trust it, fix it, or throw it out. That is the skill.

## Why now?

Large language models live in text. They take text in, they put text out, and they are billed, limited, and slowed by how many tokens that text takes up. Everything else is plumbing around that fact.

Now look at where AI work actually happens. The most capable coding assistants and agents run _in a terminal_. They read files with `cat` and `grep`. They change code with `sed` and diffs. They query structured data with `jq`. They run your tests, read the failures, and try again. They ask for a shell because the shell is the one place where every tool already speaks the same language: plain text.

When an AI hands you a pipeline, or runs one on your behalf, one of two things is true. You can read it and know what it will do before it runs, or you are taking it on faith. Giving a machine the keys to your files, your repos, and your servers on faith is not literacy. It is hope.

## A philosophy that was ahead of its time

This didn't start with AI. In the early 1970s at Bell Labs, Doug McIlroy pushed for connecting programs like garden hoses, and Ken Thompson built pipes into Unix in what legend says was a single night. McIlroy later summed up the philosophy that grew from it: write programs that do one thing well, write programs to work together, and "write programs to handle text streams, because that is a universal interface."

Half a century later, that universal interface turns out to be the one our newest machines understand best. Plain text is dense. It is cheap to tokenize. It is easy to inspect, diff, log, replay, and version. A terse `awk` one-liner carries far more intent per token than a screenful of clicking ever could. Small composable tools are exactly what a model can chain together, one verifiable step at a time. Nobody designed Unix for language models. It fits them anyway.

That is not an accident. It is what happens when you design for composition and honesty instead of for demos.

> [!NOTE]
> Be a skeptic about this, too. Pipelines aren't magic, and plenty of tools output far more text than they should. Part of the skill is knowing when a task needs a pipeline, when it needs a real program, and when you need to stop and read the manual. Don't trust me. Run the pipeline and see.

## What this means for you

You don't need to memorize every flag. You need to be able to:

- Read a pipeline left to right and say what each stage receives and returns
- Build one a stage at a time, checking the output at every `|`
- Spot the stage that is wrong, dangerous, or just wasteful
- Choose the right tool for the shape of the data: lines (`sed`, `awk`), JSON (`jq`), YAML (`yq`), or something bigger (`python`)
- Shape output so it is small, precise, and useful to a human _or_ a model

Everything in this book—the terminal, the editor, the lab repo, the scripts—is practice for that. The pipeline is where it all comes together. And it's the best argument I know for learning this the hacker's way: an AI can write the pipeline for you, but only you can decide whether to run it.
