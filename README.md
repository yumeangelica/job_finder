# Job Finder

## Overview

A Python application that scrapes job listings from [Duunitori](https://duunitori.fi), organizes the data, and saves results as CSV files. Currently targets the Finnish job market but can be adapted for other sites by modifying the config files.

## Features

- Config-driven scraping — selectors, parameters, and settings live in JSON files, not in code
- Fallback selectors — if the site changes its HTML structure, the scraper tries alternative selectors automatically
- Page validation — detects captchas, cookie walls, and structural changes instead of silently failing
- Automatic retry with backoff on 429/5xx responses
- Rotating user agents from a plain text file
- Results saved as timestamped CSV files

## Project Structure

```
job_finder/
├── main.py                          # Entry point
├── pyproject.toml                   # Python version and dependencies
├── uv.lock                          # Locked dependency versions
├── config/
│   ├── agents.example.txt           # Default user agent strings (one per line)
│   ├── agents.txt                   # Optional local list, gitignored
│   ├── job_program_config.json      # Scraper selectors, URLs, request settings
│   └── main_program_config.json     # Output settings, filename template, defaults
└── src/
    ├── __init__.py
    ├── main_program.py              # CLI input loop
    ├── job_program.py               # Scraper logic
    ├── file_program.py              # CSV read/write
    └── agent_program.py             # User agent rotation
```

## Prerequisites

- Python 3.14+ (the project selects 3.14)
- [uv](https://docs.astral.sh/uv/)

## Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd job_finder
```

2. Sync the locked dependencies:
```bash
uv sync --locked
```

## Configuration

### User Agents (`config/agents.txt`)

A default set ships as `config/agents.example.txt` and is used when `config/agents.txt` does not exist. To use your own list, copy the example to `config/agents.txt` (it is gitignored) and add strings from a site like [whatismybrowser.com](https://www.whatismybrowser.com/), one per line.

### Scraper Settings (`config/job_program_config.json`)

Controls selectors, request timeouts, retry logic, and page validation. If Duunitori changes its HTML structure, update the selectors here — no code changes needed. Each selector has a `primary` and a list of `fallbacks` that are tried in order. An entry with `"attr"` reads that attribute instead of the element text; the company name comes from the listing link's `data-company` attribute.

### App Settings (`config/main_program_config.json`)

Controls the output directory, filename template, default search values, and CSV headers.

## Usage

```bash
uv run python main.py
```

You will be prompted for:

- **Search term** — e.g. `python`, `react`, `data engineer`. Leave blank to search all jobs.
- **Area** — e.g. `helsinki`, `pääkaupunkiseutu`. Leave blank to use the default from config.
- **Type of work** — `1` for full-time, `2` for part-time.

Results are saved to `src/csv_files/` with the format `2026-03-23_helsinki_full_time_python_jobs.csv`.

> **Note:** Leaving both search term and area blank will scrape all available listings. This can mean thousands of pages — use with caution. The config has a `max_pages` safety cap (default: 50).

## Disclaimer

Use this application at your own risk. Ensure you understand the legal implications of web scraping in your jurisdiction. The developer is not responsible for any bans or consequences arising from the use of this application.

## License

This project is licensed under the Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License.

Copyright (c) 2024 – present, [yumeangelica](https://github.com/yumeangelica)

## Development setup

Use the locked environment from Installation for development too. `pyproject.toml` and
`uv.lock` are the dependency sources of truth; run project commands through `uv run`.

Check that the lock can be used without changing the environment:

```bash
uv sync --locked --dry-run --offline --no-python-downloads
```
