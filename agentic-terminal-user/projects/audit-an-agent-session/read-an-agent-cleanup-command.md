# Read an Agent Cleanup Command

Decide whether this command is safe to approve in a project directory.

An agent proposes this to free up space:

```sh
find . -name '*.log' -mtime +30 -print0 | xargs -0 rm -f
```

## Skills

- `terminal-skills@v0.1.0/explain-shell-command/1`
- `terminal-skills@v0.1.0/review-agent-command/1`

## Arguments

The command above, in a project directory.

## Success

- You state where it looks, what it matches and what it does with each match.
- You say that it deletes files without asking.
- You write a version that previews the same files and deletes nothing.
- Your decision is approve, change or reject, with a reason.
