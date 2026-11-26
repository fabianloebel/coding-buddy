# Coding dictionary overview

Optional. Requires the **Dataview** community plugin. Put this anywhere
outside the language folders if you want an overview page.

```dataview
TABLE length(rows) AS Notes
FROM ""
WHERE tags
FLATTEN tags AS tag
WHERE startswith(tag, "task/")
GROUP BY tag
```

```dataview
TABLE file.folder AS Lang, tags
FROM #kind/gotcha
SORT file.folder ASC
```
