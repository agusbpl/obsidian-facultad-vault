---
aliases:
  - materias
  - cursadas
  - cursos
  - facultad
---

```dataview
TABLE
WHERE contains(subject, this.file.link)
SORT date DESC
```