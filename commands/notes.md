---
description: Search your coding dictionary by tags/keywords, e.g. /coding-buddy:notes go string
argument-hint: [lang] [task or keywords...]
---

Search the coding dictionary for notes matching: $ARGUMENTS

1. Get the folder with `cat ~/.config/coding-buddy/dictionary`. If missing,
   tell the user to ask a lookup question first (it sets the folder up).
2. Treat arguments as filters: a word matching a language folder is the
   language; other words match `kind/` or `task/` tags or the note
   title/body (case-insensitive). With no arguments, list tag counts
   (languages, `task/` and `kind/` values).
3. Output a compact list, one line per note:
   `[[<lang>/<slug>|<Lang>: <Title>]] (kind · task): one-line summary`.
   Max 20 results. Do not rewrite or explain the notes. If nothing matches,
   say so in one line.
