# Project: <name>

<!-- One paragraph: what this project is, and whether it is an analysis
project or an R package. -->

## Repository layout

<!-- Describe where things live and where new files go. -->

## Project conventions

<!-- Overrides to CODING_STANDARDS.md. -->

## Coding standards

R code follows @CODING_STANDARDS.md. The project conventions above take
precedence where they differ. When editing existing code, match the
surrounding file's style; new code follows the standards.

## Permissions

Ask before each of these; approval covers only the current request:

- **Downloads via shell or R**: `curl`, `download.file()`, package installs, or anything else that fetches from the internet. (WebFetch/WebSearch prompt automatically.)
- **Files outside this repo**: reading or writing. Exempt: Claude Code's own files under `~/.claude/` (memory, settings) and the session scratchpad.

For research questions, read `docs/literature/` (PDFs) first; propose a web search only if they don't answer it.
