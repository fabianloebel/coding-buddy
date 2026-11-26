# coding-buddy

**Modern coding help without cheating the learning curve.**

A [Claude Code](https://claude.com/claude-code) plugin that acts as a *smart
manual*, not a problem solver. Ask it how to do one small thing in a language
you're still learning, and it answers like a good reference page: the right
function, a tiny snippet, and the one gotcha that would bite you. Then it files
the answer in your Obsidian notes so you build your own dictionary as you go.

## Why

When you learn a new language (say, Go for Advent of Code), you usually already
know *how to think*: loops, graphs, search, parsing. What you lack is the
vocabulary: "how do I prepend to a string?", "what's the Rust equivalent of
`dict.get(k, default)`?". Web docs are slow to read; a full AI solution robs you
of the actual learning.

coding-buddy sits in the middle:

| It does | It refuses |
|---|---|
| Name the stdlib function and show a ~10 line snippet | Write your algorithm or whole program |
| Translate one statement from Python to Go/Rust/... | Debug or restructure your approach |
| Warn about language-specific traps | Hand you the solution to the puzzle |
| Remember what you already asked | Answer the same question twice |

Ask it to solve an A\* search and it will politely decline, and offer the
building blocks instead (e.g. "here's the priority-queue API").

## Example

> **you:** go: prepend a string to another string
>
> **buddy:**
> Use `+` concatenation (strings are immutable, this builds a new one).
> ```go
> s = "abc" + s
> ```
> Python equivalent: `s = "abc" + s`
> Gotcha: in loops use `strings.Builder`; repeated `+` is O(n²).
> Saved: [[Prepend a string]]

## Your notes, your Obsidian

On first use it asks which folder your dictionary should live in and remembers
it. The structure is deliberately minimal:

    <dictionary>/
      go/prepend-string.md
      rust/prepend-string.md
      python/...

- Only **language folders**; every note is a flat file.
- Organisation comes from nested Obsidian tags (`lang/go`, `kind/how-to`,
  `task/string-manipulation`) and `[[links]]`, so you get the tag pane,
  backlinks and graph view for free.
- Asked something before? It tells you ("you've asked this before: [[...]]")
  instead of answering again, so repetition turns into recall.

## Install

Inside Claude Code:

    /plugin marketplace add fabianloebel/coding-buddy
    /plugin install coding-buddy@coding-buddy

Or try it from a local checkout:

    claude --plugin-dir /path/to/coding-buddy

## Use

- Just ask a lookup question: `rust: read lines from a file`.
- `/notes go string` searches your dictionary by language, tag or keyword.
- The dictionary path is stored in `~/.config/coding-buddy/dictionary`
  (delete the file to pick another folder).
- Optional: copy `templates/Index.md` into your dictionary for a Dataview
  overview page (needs the Dataview Obsidian plugin).

Notes are plain markdown, so sync them however you like (Obsidian Sync, git,
Syncthing).

## How it works

Just prompts, no code and no servers: a skill (`skills/manual/SKILL.md`) with
the manual's rules, a `/notes` slash command, and a note template. Tweak the
skill to be stricter, friendlier, or to track a different set of tags.

## Status

Early and small. It's a prompt, so Claude may occasionally drift; tighten
`SKILL.md` if it does. Issues and ideas welcome.

## License

MIT
