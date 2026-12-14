# Ray Dalio Archive (1975–2025)

A structured Markdown index of Ray Dalio's public work: the Principles books (several free from Dalio's own sites), Bridgewater-era research, essays on economicprinciples.org, videos, testimony, interviews, and the stories he tells about his life, with the 1982 bust at the center.

## Browse the archive

- [Catalog](CATALOG.md) for every indexed talk, letter, interview and book.
- [Stories and personal accounts](09-stories-and-personal-accounts/README.md): 42 episodes with verification status and sources.

## Archive statistics

- **Indexed documents:** 28 Markdown files with YAML frontmatter
- **Stories:** 42 sourced episodes
- **Time span:** 1975–2025
- **Machine-readable index:** [`CATALOG.json`](CATALOG.json) and [`CATALOG.md`](CATALOG.md)

## Directory structure

| Directory | Description | Files |
| --- | --- | ---: |
| [`01-books/`](01-books/) | Books (2017–2025) | 5 |
| [`02-essays-and-research/`](02-essays-and-research/) | Essays and Research Papers | 7 |
| [`03-videos-and-talks/`](03-videos-and-talks/) | Videos and Talks | 5 |
| [`04-testimony-and-early-calls/`](04-testimony-and-early-calls/) | Testimony and Early Public Calls (1982) | 1 |
| [`05-interviews-and-podcasts/`](05-interviews-and-podcasts/) | Interviews and Podcasts | 6 |
| [`06-bridgewater/`](06-bridgewater/) | Bridgewater Milestones | 4 |
| [`09-stories-and-personal-accounts/`](09-stories-and-personal-accounts/) | Stories and Personal Accounts | 42 stories |

## Metadata schema (YAML frontmatter)

```yaml
---
title: "Document Title"
author: "Ray Dalio"
date: "YYYY-MM-DD"
year: YYYY
category: "speech | interview | letter | meeting | essay | testimony | book | profile"
source: "Publisher or archive"
source_url: "https://..."
full_text_in_repo: false
verification: "..."
---
```

## Coverage and copyright

Dalio gives away a lot: Big Debt Crises, How Countries Go Broke, the Economic Machine video and many essays are free on principles.com and economicprinciples.org, so most entries link straight to his own copy. Bridgewater's Daily Observations are private client research and are not indexed. Summaries are paraphrased; links located December 13, 2026.

## Quick usage

```bash
rg -i "inversion" .
```

```python
import json
c = json.load(open("CATALOG.json"))
print(c["total_documents"], c["total_stories"])
```

## Credits

Primary links to [principles.com](https://principles.com/), [economicprinciples.org](https://economicprinciples.org/) and [Bridgewater](https://www.bridgewater.com/our-founder).
