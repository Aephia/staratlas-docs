

## Required Front Matter

At minimum:

```yaml
---
id: doc-name-2026-02-13   # stable unique id (slug)
publication_date: 2026-02-13     # ISO date (or full ISO datetime)
source: atlasbase_weekly
title: "AtlasBase Weekly #143"
topics:
  - economy
  - sage_labs
  - c4
---
```

Strongly recommended additions (helps later):

- `canonical_url` (if published online)
- `summary` (1–2 lines you write once; great for retrieval)
- `entities` (optional: curated tags like `["ATMTA","POLIS","SAGE"]`)

**Rule:** `publication_date` must be parseable ISO (`YYYY-MM-DD` or full `YYYY-MM-DDTHH:mm:ssZ`).

