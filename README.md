# M23 / DRC Situation Feed

An automated aggregator of public reporting on the conflict in eastern Democratic Republic of Congo. Every three hours a GitHub Actions workflow collects items from news and humanitarian sources, removes duplicates and publishes one filterable timeline. It adds no commentary of its own: every item links to its original source.

`Python` `GitHub Actions` `JavaScript` `HTML` `CSS` `Cloudflare Workers`

**Live feed:** https://m23-newstracked.m23-news-tracker.workers.dev

![M23 / DRC Situation Feed](docs/screenshot.png)

---

## Problem

Following a fast-moving regional crisis means checking many sources, each with its own format and its own share of repeated stories. This project gathers that reporting into a single chronological view so a reader can scan what is being reported, then go to the primary sources to read and verify it.

## Main features

- **Several sources, one timeline**: Google News RSS, the GDELT DOC API, ReliefWeb (UN OCHA) updates for the DRC, and the Al Jazeera and Africanews feeds.
- **Keyword filtering** for general feeds, so only items mentioning the conflict, its places or its actors are kept.
- **Duplicate removal** by normalised headline, so near-identical stories from syndicated outlets appear once.
- **Bounded data**: items older than 120 days are dropped and the file is capped at 800 items.
- **Reader controls**: free-text filtering of headlines and a filter by source, with items grouped by day.

## Technology stack

| Part | Technology |
|:--|:--|
| Collection | Python, `requests`, `feedparser` (`scripts/fetch_news.py`) |
| Automation | GitHub Actions, every three hours, plus manual runs |
| Storage | `data/events.json`, committed to the repository |
| Front end | One static HTML file with inline CSS and JavaScript |
| Hosting | Cloudflare Workers (static assets), deployed from the repository |

## Architecture

```mermaid
flowchart LR
    C[GitHub Actions<br/>every 3 hours] --> S[fetch_news.py]
    S --> G[Google News RSS]
    S --> D[GDELT DOC API]
    S --> R[ReliefWeb RSS]
    S --> O[Outlet RSS feeds<br/>keyword filtered]
    S --> J[data/events.json<br/>deduplicated, max 800 items]
    J -- commit --> Repo[(Repository)]
    Repo --> W[Cloudflare Workers]
    W --> B[index.html]
```

## Installation and setup

```bash
git clone https://github.com/leonce12/M23-NewsTracked.git
cd M23-NewsTracked
pip install -r requirements.txt

python scripts/fetch_news.py      # refreshes data/events.json
python -m http.server 8000        # then open http://localhost:8000
```

No API keys are required; every source used is free and keyless.

## Usage

Type a place, organisation or keyword (for example *Goma*, *ceasefire* or *MONUSCO*) in the filter box, or choose a single source from the menu. Select a headline to open the original article.

## Responsible use

This is an aggregation of third-party reporting, not a verified account of events. Headlines can be inaccurate, partisan or later corrected. Read the original reporting and cross-check before drawing conclusions or sharing anything.

## Limitations and future improvements

- Updates every three hours, so it is not real time; GitHub can also delay scheduled runs.
- Keyword filtering is English-only and can miss French-language reporting, which is common for the DRC.
- Duplicate detection works on headlines, so the same story under a different headline can appear twice.
- Possible additions: French-language sources, per-source reliability notes and an RSS output of the combined feed.
