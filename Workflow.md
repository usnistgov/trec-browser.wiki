# Old workflow
```mermaid
---
theme: forest
---

flowchart LR
    A@{ shape: lean-r, label: "trec/" } -->|create_db.py| B[(**SQLite database** <br> trec.sqlite)]
    B -->|build.ipynb| C@{ shape: docs, label: "**Markdown files**"}
    C -->|mkdocs| D@{ shape: docs, label: "**HTML files**"}
```

# New workflow
```mermaid
---
theme: forest
---

flowchart LR
    A@{ shape: lean-r, label: "trec/" } -->|parse_participants.py| B@{ shape: docs, label: "**JSON files**"}
	A -->|parse_tracks.py| B
	A -->|parse_publications.py| B
	A -->|parse_runs.py| B		
	A -->|parse_results.py| B	
	A -->|parse_datasets.py| B	
    B -->|json_to_md.py| C@{ shape: docs, label: "**Markdown files**"}
	B -->|create_db.py| D[(**SQLite database** <br> trec.sqlite)]
    C -->|mkdocs| E@{ shape: docs, label: "**HTML files**"}
```

- JSON files (`participants.json`, `tracks.json`, etc.) are created in separate directories for each TREC iteration
- `json_to_md.py` does not overwrite existing markdown files (unless `overwrite=True`)
- `create_db.py` is optional, the workflow does not depend on the SQLite database
