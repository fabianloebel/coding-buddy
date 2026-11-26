---
tags:
  - lang/go
  - kind/how-to
  - task/string-manipulation
created: 2026-11-26
---
# Prepend a string

**Use:** `+` concatenation (strings are immutable, this builds a new one).

```go
s = "abc" + s
```

**Python equivalent:** `s = "abc" + s`

**Gotcha:** in loops use `strings.Builder`; repeated `+` is O(n²).

Related: [[rust/prepend-string|Rust: Prepend a string]]
