# RELAY — Claude Code Master Instructions

## What Is Relay

Relay is a deployable middleware layer that transforms any existing website into an
agent-optimised, machine-readable interface. It creates a "shadow layer" of structured,
semantically-enriched content served via MCP (Model Context Protocol) endpoints, without
touching the underlying site.

**The core moat is the MCP registry.** Every connected site gets its own MCP-compliant
server endpoint. Any MCP-compatible agent (Claude Desktop, GPT, Perplexity, custom agents)
can connect to `mcp.relay.so/{site-id}` and immediately have full agentic access to that
site's content and capabilities.

**Exit thesis:** At ~5,000 connected sites with active MCP endpoints, Relay becomes
infrastructure. Acquisition targets are Google, Anthropic, OpenAI, and Perplexity.

---

## Non-Negotiable Technical Rules

1. **No third-party scraping dependencies.** Do not use Firecrawl, Jina, Diffbot, or any
   external scraping/extraction API. The scraper is proprietary and built from scratch.
   Only permitted scraping-related dependency is Playwright (headless browser automation).

2. **TypeScript everywhere, strict mode.** All packages use TypeScript with `strict: true`.
   Use Zod for all runtime validation and schema definitions.

3. **Monorepo with Turborepo.** All packages live under `/packages/`. Shared types live in
   `/packages/shared/`. Never duplicate type definitions across packages.

4. **MCP endpoints are public by default.** No authentication required to read a site's
   MCP endpoint. Site owners can optionally add permissioning later (future feature).
   Do not build auth into the MCP layer in MVP.

5. **Cloudflare Workers for all edge delivery.** The relay endpoints
   (`/llms.txt`, `/relay/context`, `/relay/sitemap`, `/relay/page/{slug}`, `/mcp`)
   are served via Cloudflare Workers, not the client's own server.

6. **Claude API (Sonnet) for all LLM operations.** Model: `claude-sonnet-4-20250514`.
   Never use OpenAI or any other LLM provider.

7. **Supabase for all persistence.** Postgres via Supabase. Use pgvector for semantic
   search (do not introduce Pinecone or external vector DBs in MVP).

8. **No monetisation in MVP.** Stripe integration is explicitly out of scope until
   critical mass is reached. Do not add pricing, billing, or subscription logic.

---

## Repository Structure

```
relay/
├── packages/
│   ├── shared/               ← Shared TypeScript types and Zod schemas
│   ├── scraper/              ← Custom crawler (NO external scraping APIs)
│   ├── structurer/           ← Claude API semantic processing pipeline
│   ├── mcp-server/           ← Per-site MCP endpoint (THE MOAT)
│   ├── api/                  ← Core backend (Hono on Node.js)
│   ├── snippet/              ← JS one-liner for site owners
│   └── dashboard/            ← Owner UI (Next.js)
├── infra/
│   ├── cloudflare/           ← Workers config
│   ├── supabase/             ← Migrations and RLS policies
│   └── docker-compose.yml    ← Local dev stack
├── CLAUDE.md                 ← This file
├── PRD.md                    ← Full product requirements
└── package.json              ← Turborepo monorepo root
```

---

## Current Build Status

**Phase:** Sprint 1 — Custom Scraper

**Proof-of-concept site (Site Zero):** `tiny-tools.co`
- Simple multi-page site
- Used for end-to-end validation before expanding to more complex sites
- Owner has full access (Ian — Head of AI Consulting, NTT DATA)

**Sprint sequence:**
- [x] Project scaffolding and CLAUDE.md
- [ ] Sprint 1: Custom scraper (`packages/scraper`)
- [ ] Sprint 2: Structuring pipeline (`packages/structurer`)
- [ ] Sprint 3: llms.txt + shadow endpoints (`packages/api` + Cloudflare Workers)
- [ ] Sprint 4: MCP server per site (`packages/mcp-server`)
- [ ] Sprint 5: JS snippet + dashboard (`packages/snippet` + `packages/dashboard`)

---

## Package Responsibilities

### `packages/shared`
- All shared Zod schemas and TypeScript interfaces
- Key types: `Site`, `Page`, `PageContent`, `Capability`, `MCPSession`, `CrawlJob`
- Import as `@relay/shared` across all packages

### `packages/scraper`
Custom-built crawler. No external scraping APIs permitted.

**Core classes:**
- `Fetcher` — dual-mode HTTP (native fetch) + Browser (Playwright). Auto-detects which
  mode is needed. HTTP is default; falls back to Playwright if content is JS-rendered.
- `Parser` — takes raw HTML, extracts: title, meta description, clean main content
  (strips nav/footer/cookie banners/ads), internal links, JSON-LD structured data,
  Open Graph tags.
- `SitemapParser` — reads `sitemap.xml` and sitemap index files. Falls back to
  crawling from `/` if no sitemap exists.
- `Scheduler` — manages incremental recrawls. Uses SHA-256 content fingerprinting to
  skip unchanged pages. Respects `robots.txt` and `crawl-delay`.
- `Crawler` — orchestrates the above. Accepts a `Site` object, returns structured
  `CrawlResult`.

**Key behaviours:**
- Always fetch `robots.txt` first and respect it
- Rate limit to max 2 concurrent requests per domain
- Timeout: 10s for HTTP, 30s for Playwright
- User agent: `Relay/1.0 (+https://relay.so/bot)`

### `packages/structurer`
LLM-powered semantic processing using Claude API (Sonnet).

**Pipeline steps (in order):**
1. `PageIntentClassifier` — classifies each page:
   `informational | transactional | navigational | support | contact | legal`
2. `CapabilityExtractor` — extracts what actions an agent can take on this page:
   e.g. "submit enquiry form", "view pricing", "download resource"
3. `EntityExtractor` — key people, products, services, locations mentioned
4. `SiteContextBuilder` — site-level summary: what does this business do, who for,
   top 5 things an agent must know
5. `LLMSTxtGenerator` — produces the `/llms.txt` file content per the Jeremy Howard
   / fast.ai emerging standard

**Prompt discipline:** All prompts live in `/packages/structurer/src/prompts/` as
separate `.ts` files. Never inline long prompts in logic files.

### `packages/mcp-server`
The core moat. Generates a fully MCP-compliant server for each connected site.

**MCP Resources exposed per site:**
```
relay://site-id/context         → full site overview and business context
relay://site-id/pages           → all pages with intent and capability metadata
relay://site-id/page/{slug}     → individual clean page content
relay://site-id/capabilities    → all detected agent-actionable capabilities
```

**MCP Tools exposed per site:**
```
search_site(query: string)          → semantic search across site content
get_contact_info()                  → structured contact / location data
get_services()                      → extracted service / product list
find_page(intent: string)           → "find me the pricing page"
check_capability(action: string)    → "can I book an appointment here?"
get_site_context()                  → returns full SiteContextBuilder output
```

**MCP Prompts exposed per site:**
```
site_assistant       → system prompt for an agent acting on behalf of this site
visitor_helper       → prompt for an agent helping a visitor navigate the site
```

**Endpoint pattern:** `mcp.relay.so/{site-id}` (public, no auth in MVP)

**Transport:** HTTP with SSE (Server-Sent Events) per MCP specification.

### `packages/api`
Hono on Node.js. Handles:
- `POST /sites` — register a new site
- `GET /sites/{id}` — get site status and metadata
- `POST /sites/{id}/crawl` — trigger a crawl job
- `GET /sites/{id}/status` — crawl job status
- `GET /sites/{id}/context` — returns structured site context
- `GET /sites/{id}/llms.txt` — returns generated llms.txt
- `GET /mcp/{site-id}/*` — proxies to the MCP server for that site

### `packages/snippet`
Lightweight JS beacon. Under 5kb minified and gzipped.

**What it does:**
1. Identifies the current site's Relay ID from the script `data-id` attribute
2. Injects `<link rel="relay-mcp" href="https://mcp.relay.so/{id}">` into `<head>`
3. Adds `X-Relay-MCP` HTTP header via a Cloudflare Worker (cannot be done from JS
   snippet alone — note this requires the Cloudflare layer)
4. Sends a lightweight page-view beacon to the Relay API (for recrawl triggering)

**Usage:**
```html
<script src="https://cdn.relay.so/relay.js" data-id="YOUR_RELAY_ID" async></script>
```

### `packages/dashboard`
Next.js 14 (App Router). Minimal, functional MVP UI.

**Pages:**
- `/` — landing / connect a site
- `/sites` — list of connected sites
- `/sites/{id}` — site detail: index status, page count, Agentic Readiness Score,
  MCP endpoint URL, snippet code, recent agent activity
- `/sites/{id}/pages` — page-level breakdown with intent and capability tags

**Design:** Clean, minimal. No heavy component libraries. Tailwind only.
The Agentic Readiness Score (0–100) is the hero metric on the site detail page.

---

## Database Schema (Supabase / Postgres)

```sql
-- Core tables

CREATE TABLE sites (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  url         TEXT NOT NULL UNIQUE,
  relay_id    TEXT NOT NULL UNIQUE,  -- short slug used in MCP URL
  owner_id    UUID,                  -- nullable for MVP (no auth yet)
  status      TEXT DEFAULT 'pending', -- pending | crawling | indexed | error
  page_count  INTEGER DEFAULT 0,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  last_crawled TIMESTAMPTZ
);

CREATE TABLE pages (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  site_id      UUID REFERENCES sites(id) ON DELETE CASCADE,
  url          TEXT NOT NULL,
  slug         TEXT,
  content_hash TEXT,               -- SHA-256 for change detection
  last_crawled TIMESTAMPTZ,
  http_status  INTEGER,
  render_mode  TEXT                -- 'http' | 'browser'
);

CREATE TABLE page_content (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  page_id       UUID REFERENCES pages(id) ON DELETE CASCADE,
  title         TEXT,
  description   TEXT,
  clean_text    TEXT,
  intent        TEXT,              -- informational | transactional | etc.
  entities      JSONB,             -- extracted entities
  structured_data JSONB,           -- JSON-LD / Open Graph
  embedding     vector(1536),      -- pgvector for semantic search
  processed_at  TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE site_context (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  site_id         UUID REFERENCES sites(id) ON DELETE CASCADE UNIQUE,
  business_summary TEXT,
  target_audience  TEXT,
  key_facts        JSONB,          -- top 5 things an agent must know
  capabilities     JSONB,          -- all detected agent capabilities
  llms_txt         TEXT,           -- generated llms.txt content
  readiness_score  INTEGER,        -- 0-100 Agentic Readiness Score
  generated_at     TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE capabilities (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  site_id         UUID REFERENCES sites(id) ON DELETE CASCADE,
  page_id         UUID REFERENCES pages(id),
  capability_type TEXT,            -- enquiry | purchase | booking | download | navigation
  description     TEXT,
  metadata        JSONB
);

CREATE TABLE mcp_sessions (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  site_id     UUID REFERENCES sites(id) ON DELETE CASCADE,
  agent_id    TEXT,               -- user agent or client ID of the calling agent
  tool_called TEXT,
  resource_read TEXT,
  duration_ms INTEGER,
  timestamp   TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE crawl_jobs (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  site_id     UUID REFERENCES sites(id) ON DELETE CASCADE,
  status      TEXT DEFAULT 'queued', -- queued | running | complete | failed
  pages_found INTEGER DEFAULT 0,
  pages_processed INTEGER DEFAULT 0,
  error       TEXT,
  started_at  TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

---

## Agentic Readiness Score — Scoring Logic

The score (0–100) is calculated as follows:

| Dimension | Max Points | Criteria |
|---|---|---|
| Content coverage | 20 | % of pages successfully indexed |
| Intent clarity | 20 | % of pages with clear intent classification |
| Capability detection | 20 | Number of agent-actionable capabilities found |
| Structured data | 15 | JSON-LD / Open Graph presence |
| llms.txt quality | 15 | Completeness of generated llms.txt |
| MCP endpoint live | 10 | MCP server responding correctly |

---

## Site Zero: tiny-tools.co

The first site to be indexed end-to-end. Use this site to validate every stage of
the pipeline before building generalisation logic.

**Expected characteristics:**
- Static or lightly dynamic pages
- Small page count (under 50)
- Simple content structure (tools / utilities)
- Good test case for HTTP-mode fetching (may not need Playwright)

**Validation checklist for Site Zero:**
- [ ] Sitemap discovered or crawled from root
- [ ] All pages fetched and parsed cleanly
- [ ] Clean text extraction removes nav/footer noise
- [ ] Intent classification looks correct for each page
- [ ] Capabilities extracted (e.g. "use a tool", "navigate to tool X")
- [ ] llms.txt generated and looks sensible
- [ ] MCP endpoint live and returning resources
- [ ] Claude Desktop can connect to the MCP endpoint and answer questions about the site
- [ ] Agentic Readiness Score calculated and displayed in dashboard

---

## Environment Variables

```
# Anthropic
ANTHROPIC_API_KEY=

# Supabase
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=

# Cloudflare
CLOUDFLARE_ACCOUNT_ID=
CLOUDFLARE_API_TOKEN=

# App
RELAY_API_URL=http://localhost:3001
RELAY_CDN_URL=https://cdn.relay.so
RELAY_MCP_URL=https://mcp.relay.so
NODE_ENV=development
```

---

## Local Dev

```bash
# Install all dependencies
pnpm install

# Start local stack (Supabase, API, Dashboard)
docker-compose up -d
pnpm dev

# Run scraper against Site Zero
pnpm --filter @relay/scraper dev -- --url https://tiny-tools.co

# Run tests
pnpm test
```

---

## Code Quality Rules

- All async functions must handle errors explicitly (no silent catches)
- All Zod schemas must have `.describe()` on every field (used in MCP schema generation)
- Console logs in production code must use the structured logger, not `console.log`
- Every new module needs a corresponding `.test.ts` file (Vitest)
- Commits follow conventional commits: `feat:`, `fix:`, `chore:`, `docs:`
