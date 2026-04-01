---
subject: "[[Cátedras]]"
---

```dataview
TABLE date as "Date", type as "Type", status as "Status"
WHERE contains(subject, this.file.link)
SORT date DESC
```


