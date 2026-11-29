# literature-archive

A personal, version-controlled archive for academic literature: reading notes, BibTeX records, and a searchable index of every paper I have read (or plan to read).

> **All documentation, notes, and commit messages in this repository are written in English.**

## Repository Layout

```
literature-archive/
├── README.md               # This file — repo guide and conventions
├── INDEX.md                # Master table of all archived papers
├── bib/
│   └── references.bib      # Single source of truth for citations (BibTeX)
├── notes/                  # One Markdown note per paper (use the template)
│   └── YYYY-firstauthor-keyword.md
├── papers/                 # Local PDF copies — NOT tracked by git (see .gitignore)
│   └── YYYY/
│       └── YYYY-firstauthor-keyword.pdf
└── templates/
    └── paper-note.md       # Template for new reading notes
```

## Why PDFs are not tracked

This repository is **public**. Most published PDFs are copyrighted material, so
`papers/` is listed in `.gitignore`. The repository tracks **metadata, citations,
and notes only**; the PDF files live locally under `papers/YYYY/` and follow the
same naming convention so they stay easy to match with their notes.

## Naming Conventions

Every paper gets a unique **citekey**, used consistently everywhere:

```
YYYY-firstauthor-keyword
```

- `YYYY` — publication year (4 digits)
- `firstauthor` — family name of the first author, lowercase, ASCII only
- `keyword` — one short, memorable word from the title/topic, lowercase

Examples: `2023-wang-cycling-svi`, `2019-gehl-public-life`

| Artifact      | Location  | Filename                     |
| ------------- | --------- | ---------------------------- |
| Note          | `notes/`  | `<citekey>.md`               |
| PDF (local)   | `papers/YYYY/` | `<citekey>.pdf`         |
| BibTeX entry  | `bib/references.bib` | `@article{<citekey>, ...}` |

## Workflow: Archiving a New Paper

1. **Save the PDF** to `papers/YYYY/<citekey>.pdf` (local only).
2. **Add a BibTeX entry** to `bib/references.bib` with the citekey as the entry key.
3. **Create a note** by copying `templates/paper-note.md` to `notes/<citekey>.md` and filling it in.
4. **Register it** in `INDEX.md` (one row: citekey, title, year, topic, status, rating).
5. **Commit** with a message like: `Add 2023-wang-cycling-svi (SVI-based cycling environment)`.

## Reading Status Values

Used in `INDEX.md` and in note front matter:

- `to-read` — saved, not started
- `reading` — in progress
- `read` — finished, note completed
- `reference` — not read cover-to-cover, kept for citation/lookup

## Topic Tags

Keep the tag set small and stable. Suggested starter tags (extend deliberately):

`cycling` `svi` `built-environment` `machine-learning` `gis` `urban-morphology` `review` `methods`

## Commit Conventions

- `Add <citekey> (<short title>)` — new paper
- `Update <citekey>: <what changed>` — revised note or metadata
- `Reorganize: <description>` — structural changes
- English only, imperative mood.
