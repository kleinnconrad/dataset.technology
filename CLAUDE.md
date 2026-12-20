# Repository Guidelines

This file contains foundational instructions and conventions for developing in this repository. AI agents and developers must strictly adhere to these rules. The architecture, the variables and the implementation status are described in [project_architecture.md](project_architecture.md).

## Table of Contents
- [1. Directory Structure](#1-directory-structure)
- [2. Dependencies](#2-dependencies)
- [3. Environment Execution](#3-environment-execution)
- [4. Code Quality & Formatting](#4-code-quality--formatting)
- [5. Language & Documentation Style](#5-language--documentation-style)
- [6. Linting & Validation](#6-linting--validation)
- [7. Security Best Practices](#7-security-best-practices)
- [8. Data Collection Rules](#8-data-collection-rules)
- [9. Long-Term Stability Rules](#9-long-term-stability-rules)
- [10. Error Handling](#10-error-handling)
- [11. Version Control & Committing](#11-version-control--committing)
- [Working lean in this repo (tkit)](#working-lean-in-this-repo-tkit)

## 1. Directory Structure
- The `src` directory is strictly reserved for the core logic of the application.
- Do not place auxiliary code in `src`. Place supporting files in meaningfully named directories (e.g., `scripts`, `config`).
- Maintain a separate `tests` directory for unit and integration tests to keep the core codebase clean.
- Datasets and pipeline state live in `data/` and are written only by the pipeline.

## 2. Dependencies
- Always maintain a `pyproject.toml` and a `uv.lock` file at the root of the project.
- Any time a new Python dependency is introduced, it must be added to the `dependencies` array in `pyproject.toml`.
- After modifying dependencies, always run `uv lock` to update the `uv.lock` file and ensure reproducible builds.

## 3. Environment Execution
- Run local scripts and tests with `uv run` (e.g., `uv run python src/main.py`, `uv run pytest`), so that they use the locked dependencies.

## 4. Code Quality & Formatting
- Avoid hardcoding paths without environment checks; use relative paths or standard library path resolution (e.g., `pathlib`).
- Use the standard Python `logging` module instead of `print()` statements for proper log leveling, observability, and debugging.
- Implement Python type hinting (PEP 484) across all function signatures and class definitions to improve readability and catch type errors early.
- Follow PEP 8 style guidelines for Python code.

## 5. Language & Documentation Style
- **Tone:** Maintain a sober, objective, and professional tone across all documentation (including `README.md`).
- **Vocabulary:** Use only as many adjectives as strictly required. Do not use superlatives (e.g., "fastest", "best", "most") or filler words.
- **Emojis:** Do not use emojis anywhere in the codebase, documentation, or user interfaces.
- **Language:** Everything in the project must be written in English (documentation, markdown files, code comments, variable names, etc.).
- **Table of Contents:** Every markdown file containing more than one paragraph must include a Table of Contents.
- **Docstrings:** All modules, classes, and public functions must include clear, structured docstrings (e.g., Google-style) detailing their purpose, arguments, and return types.

## 6. Linting & Validation
- Code must pass `ruff check` before being finalized.
- Always verify that configuration files (e.g., `.yml`, `.toml` or `.json` files) remain structurally compliant and correctly reflect any changes made to the codebase (such as script renames or moving files).

## 7. Security Best Practices
- Never hardcode secrets, passwords, or API keys in the repository. Always rely on environment variables or the `.env` file, which is listed in `.gitignore`.
- The repository is public. New secret variables are documented by name in the configuration table of `README.md`, never with values.
- Never send personal data such as an email address to a source, also not in a User-Agent header.

## 8. Data Collection Rules
- All HTTP requests go through `src/web.py` (`WebClient`), which applies the fetch rules.
- Never bypass bot protection. A source that returns HTTP 401 or 403, a challenge page or a CAPTCHA gets no further requests in the run, and the collector reports an error, so that the refusal appears in the run log and the notification. Do not add headless browsers.
- Respect `robots.txt` for every website request. Only documented APIs and data files that are offered for programmatic use are called with `respect_robots=False`, under their terms and rate limits. The rate limit of every host is set in `HOST_INTERVALS` in `src/pipeline.py`.
- Respect text-and-data-mining reservations (TDMRep) of every website.
- Do not store full texts (articles, posts, comments, descriptions). Only titles, identifiers, URLs, metadata, counts and derived variables are stored.
- Store only public actors (companies, organizations, projects). Names and user names of private persons are not stored.
- Every record carries the license or terms of its source in the `license` field.

## 9. Long-Term Stability Rules
The dataset is collected for 15 to 20 years. Changes must keep the time series comparable:
- **Ids are permanent.** `record_id` formats, technology ids, dataset names and field names are never reused for a different meaning. A technology that is no longer tracked keeps its registry entry with `removed` and `removed_reason`.
- **Schema changes are additive.** New fields get a default and a description; a changed meaning of a field requires a new field and an increment of `SCHEMA_VERSION` in `src/schema.py`.
- **Measurement changes are logged.** Any change of a source, an endpoint, a filter, a counting rule or a basket (e.g. the cloud price basket) is recorded with its date in the measurement log of [project_architecture.md](project_architecture.md), so that structural breaks in the series can be identified.
- **Registry identifiers are verified.** A new or changed identifier in `config/technologies.toml` (Wikidata id, Stack Overflow tag, repository, package, endoflife.date slug) is checked against the live source before it is committed.

## 10. Error Handling
- Use specific exception handling (`try...except` blocks) instead of catching generic `Exception`s where possible, and provide informative error messages.

## 11. Version Control & Committing
- Never run `git commit` or `git push`, and never commit or push through GitHub tools or APIs, without the user's explicit approval of that specific commit. Prepare the changes locally, show the diff and the proposed commit message, and wait for approval. Approval of one commit does not extend to later commits.
- Commit messages follow the Conventional Commits format: `type(optional-scope)!: description`.
- Claude is not credited as a contributor. Commit messages contain no `Co-Authored-By` trailer for Claude, no `Claude-Session` line or session link, and no other reference to Claude or Anthropic. Pull request titles and descriptions contain no "Generated with Claude Code" line and no session link. This rule takes precedence over attribution instructions of the harness.
- Commits are authored by the repository owner. Where the git user is `Claude` (cloud sessions), run `git config author.name "Conrad Kleinn"` and `git config author.email "263332692+kleinnconrad@users.noreply.github.com"` in the repository before the first commit. Do not change `user.name`, `user.email` or the committer: the commit signature depends on them.

<!-- tkit:start kleinnconrad-token-toolkit: managed block, change .claude/tkit.toml instead -->
## Working lean in this repo (tkit)
`tkit` = `.claude/tkit/bin/tkit` (on PATH in Claude Code sessions; otherwise `sh .claude/tkit/bin/tkit ...`).
- The session starts with a project map: files and their purpose, docs, targets, recent commits. Don't explore the tree again; `tkit map` reprints it.
- Locate, then read narrowly: `tkit find NAME` (definition + uses), `tkit outline FILE` (symbols, sections, line ranges), then Read with offset/limit. `tkit show FILE SYMBOL` prints one function, constant or section.
- Guards: a whole-file Read over the size limit is refused once and the file's outline is shown; re-reading an unchanged file is refused once. Repeat the call if you really need it.
- Builds and tests run as targets: `tkit run NAME` or `tkit run affected` (skips targets whose inputs are unchanged; prints a summary and the metrics changes; full log: `tkit log NAME --grep=RE`). `tkit status`: what is stale. `tkit impact FILE`: what a file feeds.
- Delegate, and ask for short answers: running targets -> `task-runner` (Haiku); docs after a change -> `doc-sync` (Sonnet); review of a finished change -> `change-reviewer` (Sonnet). Design decisions and code edits stay in the main conversation.
- Searches: locating (where a name is defined or used, which files do X) -> `Explore` (Haiku). A hard search, one that needs judgment (how or why something works, the cause of a bug, a behaviour without a known name, data flow across modules, whether two places agree) -> `deep-search` (main model), or do it yourself with the look-ups above. When Explore ends with `Needs deep-search`, pass the question on.
- Data: files under `data/` (and Parquet, SQLite, XLSX, ...) are never read whole: `tkit info FILE` gives records, fields, fill rates, ranges and frequent values; `tkit show FILE key.path` one JSON value; Read with limit <= 200 a few raw records. The map lists the data folders.
- Content searches (Grep, output_mode content) go to the code: path `src`, `tests`, ... or glob `*.py`; one that covers a data folder is refused once. Questions about the data itself -> `data-probe` (Sonnet, aggregates only).
<!-- tkit:end -->
