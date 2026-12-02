# Security policy

The Modern Web Development Agent Skill gives Claude Code, Codex and other coding agents the GoogleChrome Modern Web Guidance as reference pages, with search, grading and share preview scripts. Its scripts run on your computer only when you or your agent start one; installing or loading the skill runs none of them. It has no analytics, telemetry or tracking.

## Supported versions

The latest commit on the default branch is supported.

## Reporting a vulnerability

Report a vulnerability privately through this repository's [Security tab](https://github.com/LevyBytes/AI-SKILL-modern-web-development/security/advisories/new) ("Report a vulnerability"). This keeps the report private until a fix is ready.

Include what you observed and why it is a security problem, the page or script and the prompt or command that reproduce it, the commit you installed (`git rev-parse --short HEAD` in the skill's folder), your agent and its version, and your operating system.

Keep working exploits, and files made to trigger a problem, out of public issues; send them only in the private report. A bug with no security risk is welcome as a normal [issue](https://github.com/LevyBytes/AI-SKILL-modern-web-development/issues/new).

## Software design

- **Pages are read as text.** Installing or loading the skill runs nothing: an agent reads `SKILL.md` and the reference pages as text when a task calls for them. A page that tells an agent to send your data somewhere, to turn off its permission prompts, or to run a command without showing it to you is in scope for a report.
- **Commands in pages are examples.** Your agent runs a command or code from a page only through its own tools, as its permission settings allow.
- **Local search.** The TypeScript files in `scripts/` search the skill's own pages on your computer and write their index to `assets/search/pages.json.gz` inside the skill; they use no network and start no other program.
- **Grading.** `scripts/run-grader.ts` runs Playwright tests in Chromium against a site you run and name.
- **Share previews.** The scripts in `scripts/share-previews/` build a preview gallery and proposed site files for your own site, with Playwright's Chromium for screenshots. The IndexNow step they write is a GitHub Actions workflow for your repository: it runs on GitHub after a push and sends the changed page addresses to `api.indexnow.org`. On your computer it runs only as a dry run that sends nothing.
- **Upstream source.** `assets/upstream/` holds Google's Modern Web Guidance source as published, for reference. When someone runs them, its command line installs and updates skills with `npx skills`, and its grader starts `pnpm` and Playwright.
