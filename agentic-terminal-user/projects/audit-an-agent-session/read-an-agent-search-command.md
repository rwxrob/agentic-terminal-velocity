# Read an Agent Search Command

Explain what this command reports and confirm that it changes nothing.

An agent proposes this to see how much unfinished work is left:

```sh
grep -rn 'TODO' src --include='*.go' | wc -l
```

## Skills

- `terminal-skills@v0.1.0/search-text-in-files/1`
- `terminal-skills@v0.1.0/explain-shell-command/1`
- `terminal-skills@v0.1.0/review-agent-command/1`

## Arguments

The command above, run in a project directory that has a `src` folder.

## Success

- You state where it looks, what it matches and what it does with each match.
- You say what the printed number means.
- You say that it changes no files, and why.
- Your decision is approve, change or reject, with a reason.
