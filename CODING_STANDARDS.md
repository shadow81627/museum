# Coding Standards

Rules for everything committed to this repo. There is no build step and no linter gate, so keep this list short and check it by reading the diff.

## Principles

- SHOULD prefer the boring solution. When you find yourself explaining an abstraction, the abstraction is suspect (KISS).
- SHOULD ship the least code that does the job.
- SHOULD split functions and files at seams where one idea ends.
- SHOULD hold the line between WET and DRY: repeat a pattern until its interface is clear, then extract one helper that replaces every copy.
- MUST a harness-file edit (`AGENTS.md`, this file, skills, `docs/agents/`) name the session moment it fixes and the check that verified it.

## Static HTML

- MUST pages work served as plain files: no build step, no bundler, no server-side code. GitHub Pages serves static output only.
- MUST use relative links only. The site lives under the `/museum/` project path, so root-absolute URLs escape it.
- MUST keep every page readable without JavaScript; JS enhances, it never gates content.
- SHOULD use semantic, simple markup and inline page-specific styles only when a shared stylesheet does not fit.

## CSS

- MUST plain CSS: no preprocessor, no framework.
- SHOULD put shared chrome in the shared stylesheet and the era-specific look in the era's own.

## JavaScript

- MUST vanilla JS in the browser: no framework, and no runtime dependency without a ticket deciding it.
- MUST authoring tools (`tools/`) run on Node 20+ and keep their dependencies in `package.json`, which never ships to Pages.
- SHOULD validate at boundaries; an error says what broke and what to do.

## Assets

- MUST mirrored assets keep their exact case and a correct extension: GitHub Pages derives MIME type from the extension.
- MUST no single file over 100 MiB (GitHub's file limit).
- SHOULD keep each exhibit's assets inside its own exhibit directory.

## File size

- Modules stay under 250 lines, hard stop at 300. Data-only files are exempt.

## Errors

- SHOULD an error say what broke and what to do about it.
- SHOULD a skip branch carry a comment naming what the absence means.

## Commits and PRs

- MUST commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`); subject under 72 characters.
- MUST stage explicit paths, never a whole directory.
- SHOULD PR bodies state what changed and why, in plain sentences.

## Checks

- MUST every behaviour change lands with a runnable check or a recorded acceptance check from the spec; a page is verified by serving it and opening it.
- MUST a capture or recreation script's output be committed, not generated at deploy time.
