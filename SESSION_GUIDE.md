# Relay — Claude Code Session 1 Prompt

Paste this as your first message in a new Claude Code session.
This primes Claude Code with full project context before writing any code.

---

## Opening Prompt

I am building a product called Relay. Please read the CLAUDE.md file at the root of
this repository before writing any code. It contains all architectural decisions,
technical rules, and the full package structure.

The repository is a Turborepo monorepo. The root package.json, turbo.json, tsconfig.json,
and .env.example are already in place.

I want to start with Sprint 1: building the custom web scraper in packages/scraper.

Please begin by:
1. Creating the packages/scraper directory and package.json
2. Creating packages/shared with the core Zod schemas (Site, Page, PageContent,
   CrawlJob, CrawlResult) that the scraper will use
3. Then implement the Fetcher class (dual-mode HTTP + Playwright as described in CLAUDE.md)

Site Zero for testing is https://tiny-tools.co — a simple multi-page site.

Rules to follow as you build:
- TypeScript strict mode throughout
- No external scraping APIs (Playwright only for browser mode)
- Zod for all schemas with .describe() on every field
- Vitest test file alongside every module
- The crawler must respect robots.txt

Begin with the packages/shared Zod schemas, then move to packages/scraper.

---

## Subsequent Session Primers

For sessions 2 onwards, open with:

"Please re-read CLAUDE.md and PRD.md before we continue.
We are currently on [Sprint X]. Last session we completed [X].
Today I want to [specific goal]."

---

## Sprint Completion Checklist

Before ending each Claude Code session, verify:
- [ ] All new files have corresponding .test.ts files
- [ ] No console.log in production code (use structured logger)
- [ ] All Zod schemas have .describe() on every field
- [ ] No external scraping API dependencies introduced
- [ ] Changes committed with conventional commit message
