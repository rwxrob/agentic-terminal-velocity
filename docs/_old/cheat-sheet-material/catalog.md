# Catalog

Every command the course covers, with its category, what kind it is and where it
appears. The goal is a list with no gaps, built from the POSIX utilities, GNU
coreutils and the tools agents use most. It is seeded with what has a page. A
command goes in the catalog before any other page mentions it. The
[tour](tour/README.md) follows the categories, and once the honeypot project is
drafted each row will record the first stage that uses it.

| Command | Category | Kind | Effect | Page |
| --- | --- | --- | --- | --- |
| `bash` | Shell | app | Runs the commands it reads | [bash](tools/bash.md) |
| `grep` | Searching | tool | Reads only | [grep](tools/grep.md) |
| `sed` | Transforming text | tool | Reads only, or changes files with `-i` | [sed](tools/sed.md) |
| `awk` | Transforming text | tool | Reads only, unless the program writes files or runs commands | [awk](tools/awk.md) |
| `vim` | Editors | app | Edits files | [vim](tools/vim.md) |
| `nvim` | Editors | app | Edits files | [Neovim](tools/neovim.md) |
| `nano` | Editors | app | Edits files | [nano](tools/nano.md) |
| `tmux` | Terminal apps | app | Manages terminals | [tmux](tools/tmux.md) |
| `opencode` | AI agents | app | Runs an AI agent that can run commands and edit files | [OpenCode](tools/opencode.md) |
