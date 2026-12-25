# Find the most common values in JSON

An agent runs this to summarize data from an API or a file: which names occur
most often among the active items.

## The pipeline

```sh
jq -r '.items[] | select(.active) | .name' data.json | sort | uniq -c | sort -rn | head
```

## In one sentence

It reads `data.json`, takes the `name` of every active item and prints the
names ranked by how many times each appears, most common first, up to ten.

## Stages

| # | Command | What it does | Takes in | Passes on | Changes things? | Reference |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | `jq -r '.items[] \| select(.active) \| .name' data.json` | Reads the file. Takes each element of `items`, keeps those where `active` is true and outputs its `name`. `-r` prints raw text without quotes. The `\|` inside the quotes are `jq`'s own pipes. | `data.json` | One name per line | No, it only reads | cheat sheet: `jq` |
| 2 | `sort` | Puts the lines in alphabetical order, so equal names sit next to each other. | Standard input | The same lines, sorted | No | cheat sheet: `sort` |
| 3 | `uniq -c` | Collapses runs of equal lines into one and puts a count in front. It only sees neighbors, which is why `sort` came first. | Sorted lines | `count name` lines | No | cheat sheet: `uniq` |
| 4 | `sort -rn` | Sorts by the leading number (`-n`), largest first (`-r`). | `count name` lines | The same lines, ranked | No | cheat sheet: `sort` |
| 5 | `head` | Keeps the first 10 lines. | Ranked lines | At most 10 lines | No | cheat sheet: `head` |

## Trace

With this `data.json`:

```json
{"items":[
  {"name":"a","active":true},
  {"name":"b","active":false},
  {"name":"a","active":true},
  {"name":"c","active":true}
]}
```

After stage 1:

```text
a
a
c
```

(`b` is dropped because it is not active.) After `sort`, the same three lines.
After `uniq -c`:

```text
      2 a
      1 c
```

`sort -rn` and `head` leave that unchanged, and it is what prints.

## What it changes

Nothing, unless the output is redirected to a file. If `sort` were left out,
`uniq -c` would only join equal names that sit next to each other, so equal names
that are apart would be counted separately.

## Before you approve

- Where does the data come from? A file here. Often it comes from `curl`, in
  which case the pipeline also makes a network request.
- What does it count? Only items where `active` is true, and by `name`.
- Does it write anything? No.
- What if a key is missing? `jq` prints `null` for it, and that would be counted
  as a name.

## Variants

- `curl -s https://api.example.com/items | jq -r ...` takes the data from a web
  request, with the same later stages.
- `sort | uniq -c | sort -rn` is a common idiom for "count and rank", on any list
  of lines.
