# The default vocabulary

> Models write what they have seen most. Learn that first.

This is a design principle for the whole book, and the answer to "which tools should I learn first?"

## The principle

An AI model doesn't pick the best tool. It picks the most likely one. Its habits come from the text it was trained on: documentation, tutorials, Stack Overflow answers, shell history in blog posts, CI configs, READMEs, and the public code of millions of repositories. Whatever shows up most in that text is what a model reaches for first, and so what an agent types into your terminal by default.

That has a blunt consequence for what you learn:

**What a person prefers doesn't matter. What is objectively best for the job often doesn't matter either. Adoption and usage matter more, because models are trained on what exists.**

Perl is a good example. For regex-heavy text work, `perl -lane` and `perl -pi -e` are often the best tool available, and many experienced hackers will say so. But when an agent needs to rewrite a file or pull a column out of a log, it overwhelmingly reaches for `sed`, `awk`, `grep`, `jq`, or a few lines of Python. A reader who has learned Perl but not those tools can't audit what the agent just did.

## Why this is the first list to learn

Agentic literacy is the ability to **read, predict, verify, and correct** what an agent runs on your behalf. That's a reading skill before it's a writing skill. The agent's commands are the text you will see over and over, so they're the vocabulary you need first.

Seen that way, the question changes from "what is the best text-processing tool?" to "what will I be looking at when I'm asked to approve a command?"

## The list

| Tool | What the agent uses it for |
|---|---|
| **Shell basics** (`cd`, `ls`, `cat`, `head`, `tail`, `mkdir`, `cp`, `mv`, `rm`, pipes, redirects, `&&`, `$()`, heredocs) | Everything. This is the glue. |
| **`grep`** | Searching code and logs |
| **`find` / `xargs`** | Locating files, then acting on each one |
| **`sed`** | Targeted substitutions and in-place edits (`sed -i`) |
| **`awk`** | Pulling fields out of columns, simple aggregation |
| **`sort` / `uniq` / `cut` / `tr` / `wc`** | The small plumbing between stages |
| **`jq`** (and `yq`) | JSON and YAML: APIs, configs, structured tool output |
| **`git`** | Everything about change history |
| **Short Python** (`python3 -c`, heredoc scripts) | Anything with real logic: loops, parsing, multi-step transforms |
| **`curl`** | Talking to the network |

This isn't a ranking of quality. It's a ranking of frequency in what agents produce, and each entry should be taught well enough that you can look at a line and say what it does, what it changes, and what could go wrong.

**Every command in this list, when you see it in an agent's pipeline, is exactly what would run if you started it as your own user from a shell that is not interactive and not a login shell.** That includes `grep` and `rg`. See [Commands run as you, without your interactive shell](#commands-run-as-you-without-your-interactive-shell).

### Python's role

Python belongs on the list because agents write it when the job outgrows a pipeline, usually as a throwaway script. The goal here is **reading** short scripts: variables, loops, conditionals, file I/O, JSON, `re`, `subprocess`. It isn't "learn Python as a language."

### What about `rg`?

`rg` (ripgrep) is deliberately **not** on the list. Like `grep`, when you see it in a pipeline it is what runs as your user without an interactive login shell, so it is the `rg` that shell finds on its `PATH`, which is not necessarily the one your terminal finds. You will see it in agent transcripts, because many agent harnesses bundle it or tell the model to prefer it. That's the harness steering behavior, not the model's training data, and it's the kind of confound the caveats below warn about. `grep` has decades more tutorials, scripts and answers behind it, and everything you learn about `grep` (patterns, `-r`, `-n`, `-i`, `-v`, `-E`) carries over to `rg` almost unchanged. Learn `grep` first and treat `rg` as a footnote you pick up in a minute when you meet it. The same logic applies to other newer tools such as `fd`, `bat`, `eza` and `fzf`.

### Where Perl fits

Perl, `ed`, and other excellent tools belong in the book as a **second tier** or a sidebar, taught for their own merit and for hacker culture, not as part of the core vocabulary. Their value doesn't depend on what an agent types.

## Caveats

This claim is plausible, widely observed, and **not yet measured** for this book. State it that way until it is.

- **Agent harnesses steer behavior.** Many agents have dedicated tools for reading files, searching, and editing, and prefer those over `cat`, `grep` and `sed`. The shell is what's left over, and it still gets heavy use for glue, git, tests and builds.
- **Models change.** Training data shifts, and next year's models may prefer different defaults. Teach the **method** (check the list against real agent logs) as well as the list.
- **Training frequency is an inference.** What I can observe is what agents output. Why they output it is partly their training data and partly the harness prompt, and those are hard to separate.
- **Observed isn't best.** The argument is about what to learn **first**. It says nothing against learning the best tool second.

## One command line, not two

Learning the default vocabulary only pays off if what you read is what runs. So the book holds to one rule:

**An agent must never do something different from what you would do at the command line.** A command in a transcript has to behave exactly the same when you type it in your own terminal: same program, same arguments, same result. Then the command line is the whole story. You can read it, predict it, and check it, with nothing hidden behind it.

### Commands run as you, without your interactive shell

When you see a command in an agent's pipeline, it is the same as if you ran that command as your own user in a shell that is **not interactive and not a login shell**. On the author's machine, OpenCode starts every shell command as `/bin/bash -c '<command>'`, as the same user, from a background service. That has exact consequences:

- **No rc files.** `.bashrc`, `.bash_profile` and `.profile` aren't read, so nothing in them runs.
- **No aliases.** An alias is only expanded by an interactive shell. The author's terminal still aliases `ls` to `ls -h --color=auto` and `df` to `df -h`, which only change how output looks, so they're harmless. `grep` and `sed` are deliberately never aliased. The author once had `alias grep='grep -F'`, so a typed `grep 'x.y'` matched only the literal text `x.y` while the same `grep 'x.y'` in an agent's pipeline is the regular `/usr/bin/grep`, where `.` matches any character and it matches `xay`. The same words meant different things, and the alias was removed for that reason. Skip an alias with `command NAME` or `\NAME`.
- **No prompt, no terminal.** Standard input isn't a terminal, and there's no job control.
- **An inherited environment, not a rebuilt one.** Variables and `PATH` come from the process that started the OpenCode service, not from your rc files. Shell functions you `export -f` do come through (the author's `pathprepend` shows up in the agent's shell for that reason); aliases never do.

To see what the agent saw, run the command the way it was run:

```sh
bash -c '<the command from the transcript>'
```

That is a non-interactive, non-login shell with your current environment, so it already ignores your aliases. For the strictest test, `env -i bash -c '…'` also throws away your environment and leaves only the system default `PATH`; there the author's `rg` isn't found at all, which shows how much of a transcript depends on the inherited environment.

### How it breaks

Agents and people end up in different environments in quiet ways:

- **A different `PATH`.** The harness can add directories your terminal doesn't have. OpenCode, for example, extracts its own ripgrep and puts it on the `PATH` of its shell tool only, so `rg` works in a transcript and is "command not found" in your terminal.
- **Hidden defaults.** Config files, environment variables, aliases and shell functions change what a command does without appearing in it. `RIPGREP_CONFIG_PATH` is the classic: the agent runs `rg` with `--no-config` and you don't. Aliases are the sneakiest: a `grep` alias you forgot about quietly changes every line you type, and none of the agent's.
- **Different versions.** The agent's `rg` can be a different release from yours, with different behavior at the edges.
- **Tools that aren't command lines at all.** An agent's `grep` and `glob` tools are API calls with a pattern and a few options. They have limits a terminal doesn't (OpenCode stops at 100 matching lines and 30 seconds), and a transcript shows the call, not a command you can paste.

### The fix belongs in your dotfiles

When the two environments differ, change the **terminal**, not the agent. The author's dotfiles do it like this:

- **One environment, built where both see it.** Nothing is set only for agent sessions. Agent commands never read `bashrc`, so anything the agent needs has to live in the environment (variables, `PATH`, exported functions) and not in aliases, and anything an alias changes must be treated as a difference from the agent.
- **A wrapper that matches.** `bin/rg` finds the ripgrep OpenCode extracts and runs it with the agent's grep-tool defaults (`--no-config --hidden --no-messages --glob='!**/.git/**'`) in front of your own flags. `RG_RAW=1 rg` is the stock behavior for scripts and plugins that need it.
- **`files` for the other tool.** It lists files exactly the way the agent's glob tool does, with the same globs and the same hidden-file rules.
- **Honest about what's left.** The 100-line cap and 30-second timeout can't be reproduced, so the scripts' headers say so. They don't pretend.

The wrapper only matches what the agent does, and that has a cost: `rg` now behaves slightly differently from stock ripgrep for everything on your `PATH`, so you need to know about `RG_RAW`. That is the right trade for a learner, because a transcript you can reproduce beats a terminal that is marginally more standard.

### The rule for your own setup

1. After any agent session, pick a command from the transcript and run it yourself. Does it behave the same?
2. When it doesn't, find the difference (`PATH`, config, version, environment) and remove it from your **terminal**.
3. Prefer plain, widely known commands with their flags visible over wrappers that hide behavior. When a job needs real logic, a short script you can read is fine.
4. When the agent has a tool that isn't a command line, ask for the shell equivalent whenever the exact search matters, so you have something to reproduce.

## Read it formatted

Reading what an agent wrote is half of being agentic literate, and it goes better when the code arrives formatted the same way every time. Keep formatters **always on** so that structure is what you see, not the agent's whitespace habits, and so that a diff shows only what really changed.

The rules follow from the parity principle above, and the direction matters:

- **The agent's defaults are the reference, and your editor follows.** Turn the harness's formatters on with no customization (for OpenCode that is `"formatter": true`), then set your editor to use the same ones. The author's editor first copied its own formatters into the agent's config, which is backwards: every override is one more difference to remember. With the defaults, a file looks the same whoever last saved it, and the agent never needs configuration you could have forgotten to copy.
- **Know what the defaults are.** OpenCode's built-ins include `shfmt -w` for shell, `gofmt -w` for Go and `ruff format` for Python (only in a project with a Ruff configuration). Its `prettier` for Markdown, JSON and YAML only runs in a project that depends on it, so a plain repository has no default there. Where there's no default (the author's Perl and Markdown formatters), the formatter is purely your editor's choice and the agent won't format those files.
- **Linting is yours to run.** OpenCode V2 runs no language servers and no linters (it accepts `lsp` settings and ignores them). The agent checks its work by running your project's own lint, test and check commands, so keep them in one script and read what they print.
- **Make a missing formatter loud.** OpenCode skips a formatter whose program isn't installed, without a word, so "always on" quietly becomes "off". Have a check that fails when a formatter is missing.
- **Watch what the formatter rewrites.** A formatter is not neutral. The author's Markdown formatter uses sentence-case headings, and on its first run it changed "Where Perl fits" to "Where perl fits" and "Terminal Velocity" to "Terminal velocity" until proper nouns were added to its `ignore-words` list. When a formatter changes a name or a meaning, fix the configuration, not the file.
- **Check that it runs.** Write a deliberately messy file through the agent and look at it afterward. A formatter that is configured and installed can still not run, so confirm it once per setup instead of assuming.

## Measure it

The book should show its own work. Your own agent sessions are logs, and logs are text, so a pipeline can count the commands your agents actually run. A sketch (the paths and JSON field names depend on your tool and version, so adjust them):

```sh
cat ~/.claude/projects/*/*.jsonl \
  | jq -r 'select(.type=="assistant") | .message.content[]? | select(.name=="Bash") | .input.command' \
  | awk '{print $1}' | sort | uniq -c | sort -rn | head -30
```

Check the top 30 against the list above and fix whichever is wrong. Repeat the exercise every year, and make it the capstone of the pipelines module: the reader builds the pipeline that tests the book's claim.

## What this changes in the curriculum

- **Order:** teach the default vocabulary (shell, `grep`, `sed`, `awk`, `jq`, short Python) before anything exotic.
- **Parity:** every lesson's audit exercise ends by running the agent's command in your own terminal and confirming it behaves the same (see [One command line, not two](#one-command-line-not-two)).
- **Method:** every lesson ends with an audit exercise. Here is a command an agent produced. Predict its output, then run it. What does it change? What would you check before approving it?
- **Perl, `ed`, `vim` internals, Go:** second-tier modules and bonus content.
- **Video and Udemy:** a short "read the agent's command" segment in every lesson, using real transcripts.
- **Preface:** the pipelines premise and this principle go together. Pipelines are the unit of work, and this list is the vocabulary for reading them.

## One-line version

**Learn what the models write, because that is what you will be asked to read.**
