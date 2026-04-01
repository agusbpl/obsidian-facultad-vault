---
subject: "[[Cátedras]]"
---

```dataview
TABLE title as "Título", date as "Fecha", type as "Tipo", status as "Estado"
WHERE contains(subject, this.file.link)
SORT date DESC
```

