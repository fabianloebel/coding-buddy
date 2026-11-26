<div align="center">

# 📖 coding-buddy

### Modern coding help without cheating the learning curve.

A Claude Code plugin that knows every standard library and still won't do your homework.

[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757?logo=anthropic&logoColor=white)](https://claude.com/claude-code)
[![Obsidian](https://img.shields.io/badge/notes-Obsidian-7C3AED?logo=obsidian&logoColor=white)](https://obsidian.md)
[![Language agnostic](https://img.shields.io/badge/languages-any-2ea44f)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Quick start](#-quick-start) · [How it works](#-how-it-works) · [Your dictionary](#-your-dictionary) · [Customize](#-customize)

</div>

---

## 🤔 The problem

You can already *think* in code. You can design a graph search or a parser in your sleep. But in a new language you're stuck on the small stuff:

- *How do I read a file line by line in Go?*
- *What's Rust's version of `dict.get(key, default)`?*
- *Why won't this compile? Oh, an unused import.*

Documentation sites make you dig. AI assistants go the other way and hand you the whole solution, so you learn nothing. **coding-buddy sits in between:** it answers the small question and leaves the thinking to you.

## ✨ What it does

| ✅ Answers | 🚫 Declines |
|---|---|
| The right stdlib function and a snippet under 10 lines | Writing your algorithm or program |
| One-line translations between languages | Debugging your whole approach |
| The one gotcha that will bite you | Solving the puzzle for you |
| *"You've asked this before"* with a link to the note | Repeating answers you already have |

Ask it for an A\* implementation and it will decline. It offers the building blocks instead, such as the priority-queue API.

## 💬 Example

```text
❯ go: prepend a string to another string

  Use + concatenation (strings are immutable, so this builds a new one).

      s = "abc" + s

  Python equivalent: s = "abc" + s
  Gotcha: in loops, use strings.Builder. Repeated + is O(n²).

  Saved: [[go/prepend-string|Go: Prepend a string]]
```

## 🚀 Quick start

**You need:**
- [Claude Code](https://claude.com/claude-code)
- [Obsidian](https://obsidian.md). The dictionary is designed as an Obsidian vault (or a folder inside one). Nested tags, `[[links]]`, backlinks and the graph view are how you browse it, so in a plain editor it's just a pile of files.
- Optional: the [Dataview](https://github.com/blacksmithgu/obsidian-dataview) community plugin, for the overview page

Then run inside Claude Code:

```text
/plugin marketplace add fabianloebel/coding-buddy
/plugin install coding-buddy@coding-buddy
```

Then ask your first question, starting with the language: `go: read a file line by line`. On the first run, coding-buddy asks where your notes should live. Point it at your Obsidian vault, or a folder inside it, and it remembers the answer.

<details>
<summary>Run from a local checkout instead</summary>

```bash
git clone https://github.com/fabianloebel/coding-buddy
claude --plugin-dir ./coding-buddy
```

</details>

## 🧠 How it works

```text
 question ──▶ search your notes ──▶ found? ──yes──▶ "you've asked this before" + link
                                       │
                                       no
                                       ▼
                              short answer ──▶ saved as a tagged note
```

Each answer you look up becomes a note in your own reference. When the same question comes back, you get a link to that note instead of a new answer, so you start remembering it.

## 🗂 Your dictionary

The dictionary is built for Obsidian. Folders are only used for languages:

```text
coding-dictionary/
├── go/
│   ├── prepend-string.md
│   └── read-file-lines.md
├── rust/
│   └── prepend-string.md
└── python/
```

Everything else is organised with Obsidian's own features, nested tags and `[[wiki-links]]`, not folders:

```yaml
tags:
  - lang/go
  - kind/how-to          # how-to · translate · gotcha · concept
  - task/string-manipulation
```

In Obsidian, the tag pane lets you browse by topic (`task/string-manipulation` across all languages), backlinks show related notes, and the graph view shows how notes for the same thing in different languages connect.

| Command | What it does |
|---|---|
| `go: <question>` | Answers a lookup and saves a note. The language prefix (`rust:`, `zig:`, ...) reliably switches on the manual. |
| `/coding-buddy:notes go string` | Searches notes by language, tag or keyword |
| `/coding-buddy:notes` | Shows how many notes each tag has |

> [!TIP]
> Copy [`templates/Index.md`](templates/Index.md) into your dictionary for a [Dataview](https://github.com/blacksmithgu/obsidian-dataview) overview of all notes, grouped by topic, with a separate list of gotchas.

## 🛠 Customize

The plugin is only prompts. There is no code, server or API key.

| File | Purpose |
|---|---|
| [`skills/manual/SKILL.md`](skills/manual/SKILL.md) | The rules: answer format, what to decline, the tag vocabulary |
| [`commands/notes.md`](commands/notes.md) | The `/coding-buddy:notes` search command |
| [`templates/note.md`](templates/note.md) | What a saved note looks like |

Edit `SKILL.md` to make it stricter or friendlier, change your home language from Python, or add your own tags. To change the dictionary folder, delete `~/.config/coding-buddy/dictionary`.

Sync the vault between machines with Obsidian Sync, git, Syncthing or anything else.

## 🗺 Status

This is an early version. coding-buddy is a prompt, so it occasionally drifts or ignores a rule. If that happens, tighten `SKILL.md`, and please [open an issue](https://github.com/fabianloebel/coding-buddy/issues).

## 📄 License

[MIT](LICENSE)
