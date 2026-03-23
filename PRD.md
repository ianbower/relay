# Relay — Product Requirements Document

**Version:** 0.1 MVP
**Last Updated:** March 2026
**Owner:** Ian (Head of AI Consulting, NTT DATA — building as independent venture)
**Status:** Pre-launch, active development

---

## 1. Executive Summary

Relay is a deployable middleware layer that makes any existing website immediately readable
and actionable by AI agents. Website owners add a single script tag; Relay does the rest,
crawling the site, structuring the content semantically, and serving it via a public MCP
(Model Context Protocol) endpoint that any agent can connect to.

The product addresses a structural gap: AI agents are increasingly browsing and acting on
the web autonomously, but websites are built for human eyes. Relay bridges this gap without
requiring any changes to the underlying site.

**The strategic moat is the MCP registry.** The more sites connected, the more useful the
layer becomes to the entire agent ecosystem. This positions Relay as infrastructure-level
IP, attractive for acquisition by Google, Anthropic, OpenAI, or Perplexity at scale
(target: ~5,000 active MCP endpoints).

---

## 2. Problem Statement

### For Website Owners
- AI agents visiting their sites cannot reliably understand what the site does, what
  content is available, or what actions are possible
- There is no simple, deployable solution to make a site agent-ready without significant
  developer investment
- Emerging standards (llms.txt, MCP, JSON-LD) are fragmented and require manual
  implementation
- Businesses risk becoming invisible to AI-driven discovery and navigation as agent
  usage grows

### For AI Agents and Agent Builders
- The web is structurally optimised for humans, not machines
- Scraping raw HTML is noisy, inconsistent, and unreliable
- There is no standard way to discover what a website can do, or what actions are
  available, without custom integration work per site
- MCP is emerging as the standard for agent-to-system communication, but almost no
  websites expose an MCP interface

### The Market Timing
- GPT Operator, Claude, Perplexity, and Gemini are all moving toward autonomous
  web browsing and task execution
- The gap between agent-capable and agent-invisible websites will be a major
  competitive differentiator within 12 to 18 months
- No dominant player owns the agent-readiness middleware category yet

---

## 3. Product Vision

**One-liner:** Relay makes every website speak the language of AI agents.

**The analogy:** Just as Google Analytics gave every website traffic intelligence with a
single script tag, and just as Google Search Console gave every site search visibility,
Relay gives every website agentic visibility. One line of code, immediate effect.

**Three-year vision:**
- Relay is the de facto standard for agentic web presence
- Tens of thousands of sites connected, forming the largest structured MCP registry
  on the internet
- The Relay MCP index is acquired by or deeply integrated with a major AI platform,
  becoming the structured web layer for the next generation of AI agents

---

## 4. Target Users (MVP)

**Primary:** Small, owner-operated websites and simple business sites.

**Site Zero:** `tiny-tools.co` (owner-operated, simple multi-page utility site).
Used as the primary validation and demonstration case.

**MVP target profile:**
- Sites with 5 to 200 pages
- Built on common platforms (static HTML, WordPress, Webflow, simple custom sites)
- Owner has basic technical ability (can paste a script tag)
- Cares about being visible and useful to AI-powered search and agents
- Does not have a dedicated development team

**Not targeted in MVP:**
- Large enterprise sites with complex authentication or dynamic personalisation
- Single-page applications with heavy client-side rendering (Playwright handles some
  of this, but prioritise simpler sites first)
- Sites requiring login to access content

---

## 5. Core User Journey (MVP)

```
1. Owner visits relay.so
2. Enters their website URL
3. Relay assigns a unique relay-id and initiates a crawl
4. Owner pastes one script tag into their site's <head>
5. Relay crawls, structures, and generates the shadow layer
6. Owner sees their Agentic Readiness Score in the dashboard
7. Owner copies their MCP endpoint URL (mcp.relay.so/{relay-id})
8. Any MCP-compatible agent can now connect and interact with the site
```

**Time to value:** Under 5 minutes from URL entry to first MCP endpoint live.

---

## 6. Feature Requirements

### 6.1 Custom Scraper (packages/scraper)

**Must have (MVP):**
- HTTP-mode fetching using native fetch (primary mode, fastest)
- Playwright browser-mode fetching (fallback for JS-rendered pages)
- Automatic mode detection based on content quality of HTTP response
- robots.txt fetching and compliance
- Sitemap discovery (sitemap.xml, sitemap index files, HTML fallback)
- Clean content extraction: strips navigation, footer, cookie banners, ads,
  social share widgets, and other non-content HTML
- Extraction of: title, meta description, H1-H3 headings, main body text,
  internal links, JSON-LD structured data, Open Graph tags
- SHA-256 content fingerprinting for change detection on recrawls
- Rate limiting: maximum 2 concurrent requests per domain
- Crawl-delay respect from robots.txt
- Custom user agent: `Relay/1.0 (+https://relay.so/bot)`
- Timeout handling: 10s HTTP, 30s Playwright

**Out of scope for MVP:**
- JavaScript form submission or interaction simulation
- Authentication/login-gated content
- File parsing (PDF, Word, etc.)
- Image analysis or alt-text extraction

### 6.2 Structuring Pipeline (packages/structurer)

**Must have (MVP):**
- Page intent classification into: `informational | transactional | navigational |
  support | contact | legal`
- Capability extraction per page: natural language descriptions of what an agent
  can do on this page
- Entity extraction: business names, people, products, services, locations
- Site-level context generation: business summary, target audience, top 5 agent facts
- llms.txt generation per the fast.ai / Jeremy Howard emerging standard
- Agentic Readiness Score calculation (0 to 100, see scoring rubric in CLAUDE.md)
- All LLM calls via Claude API (claude-sonnet-4-20250514)
- All prompts in separate files under `/packages/structurer/src/prompts/`
- Graceful degradation: if LLM call fails, store raw content and mark as
  `pending_structuring`

**Out of scope for MVP:**
- Multi-language support
- Custom prompt configuration by site owner
- Real-time structuring (batch processing only)

### 6.3 MCP Server (packages/mcp-server)

**Must have (MVP):**

Resources:
- `relay://site-id/context` — full structured site context (SiteContextBuilder output)
- `relay://site-id/pages` — all pages with intent and capability metadata
- `relay://site-id/page/{slug}` — individual clean page content
- `relay://site-id/capabilities` — all detected agent capabilities

Tools:
- `search_site(query: string)` — semantic search via pgvector
- `get_contact_info()` — structured contact/location data
- `get_services()` — extracted service/product list
- `find_page(intent: string)` — natural language page lookup
- `check_capability(action: string)` — boolean + explanation
- `get_site_context()` — full site context object

Prompts:
- `site_assistant` — system prompt for an agent acting on this site
- `visitor_helper` — prompt for an agent helping a visitor

**Technical requirements:**
- MCP transport: HTTP with SSE per MCP specification
- Endpoint: `mcp.relay.so/{relay-id}`
- Public by default (no authentication in MVP)
- All MCP interactions logged to `mcp_sessions` table
- MCP server must pass the standard MCP inspector validation tool

**Out of scope for MVP:**
- Per-site API key authentication
- OAuth integration for protected site content
- Streaming tool responses

### 6.4 Shadow Endpoints (via Cloudflare Workers)

Each connected site gets the following endpoints, served by Relay (not the client's
server), accessible via Cloudflare Workers:

```
/llms.txt                    ← LLM-readable site description
/relay/context               ← Full structured site context (JSON)
/relay/sitemap               ← Semantic page map (JSON)
/relay/page/{slug}           ← Clean individual page content (JSON)
```

These are served at the site's own domain, proxied via Cloudflare, so they appear as
native to the site.

### 6.5 JS Snippet (packages/snippet)

**Must have (MVP):**
- Single `<script>` tag deployment
- Injects `<link rel="relay-mcp" href="https://mcp.relay.so/{id}">` into `<head>`
- Sends lightweight beacon to Relay API on page load (for recrawl triggering)
- Under 5kb minified and gzipped
- No cookies, no tracking, no PII collection
- Works on all modern browsers
- Async loading (must not block page render)

```html
<script src="https://cdn.relay.so/relay.js" data-id="YOUR_RELAY_ID" async></script>
```

### 6.6 Dashboard (packages/dashboard)

**Must have (MVP):**

Pages:
- `/` — connect a site (URL input → relay-id assignment → snippet display)
- `/sites` — list of all connected sites with status and readiness score
- `/sites/{id}` — site detail view
- `/sites/{id}/pages` — page-level detail

Site Detail view must show:
- Agentic Readiness Score (0–100, prominent hero metric)
- MCP endpoint URL (copyable)
- Snippet code (copyable)
- Index status (pending / crawling / indexed / error)
- Page count and last crawled timestamp
- Top capabilities detected
- Recent MCP agent activity (last 10 sessions from mcp_sessions)
- llms.txt preview

**Design principles:**
- Tailwind CSS only, no heavy component libraries
- Clean and minimal
- Fast: static where possible, no unnecessary client-side JS
- Mobile-readable (owners may check on phone)

---

## 7. Technical Architecture

### 7.1 Stack

| Layer | Technology | Rationale |
|---|---|---|
| Monorepo | Turborepo + pnpm | Fast builds, shared types |
| Language | TypeScript (strict) | Type safety across all packages |
| Validation | Zod | Runtime safety + MCP schema generation |
| Backend | Hono on Node.js | Lightweight, edge-compatible |
| Scraping | Custom (Playwright) | No external dependencies, defensible IP |
| LLM | Claude API (Sonnet) | Anthropic-native, best structured output |
| Database | Supabase (Postgres + pgvector) | Managed, real-time, vector search built in |
| Edge delivery | Cloudflare Workers | Global low-latency for MCP + shadow endpoints |
| Frontend | Next.js 14 (App Router) | Familiar, well-supported |
| Testing | Vitest | Fast, TypeScript-native |
| CI | GitHub Actions | Standard |

### 7.2 Data Flow

```
[Website] → [Relay Scraper] → [Raw Content Store]
                                       ↓
                          [Structuring Pipeline (Claude API)]
                                       ↓
                          [Structured Content Store (Supabase)]
                                       ↓
                    ┌──────────────────┼──────────────────┐
                    ↓                  ↓                  ↓
             [MCP Server]    [Shadow Endpoints]    [Dashboard]
          mcp.relay.so/{id}   /llms.txt etc.       (owner view)
                    ↓
             [AI Agents]
          (Claude, GPT, etc.)
                    ↓
           [mcp_sessions log]
```

### 7.3 Crawl Trigger Events

A crawl is triggered by any of:
1. Manual trigger via dashboard ("Re-index now")
2. Snippet beacon detecting a URL not yet in the index
3. Scheduled recrawl (weekly by default for MVP)
4. Sitemap change detection (future)

### 7.4 Rendering Mode Decision Logic

```
fetch(url) → response
  if response.text contains meaningful content (>200 words of non-tag text):
    → use HTTP mode result
  else:
    → launch Playwright, render page, extract content
    → log render_mode = 'browser' on page record
```

---

## 8. MCP Specification Detail

Relay implements MCP version 2025-03-26 (current stable).

### Resource Schema

```typescript
// relay://site-id/context
{
  relay_id: string,
  site_url: string,
  business_summary: string,
  target_audience: string,
  key_facts: string[],          // top 5 things an agent must know
  capabilities: Capability[],
  readiness_score: number,
  last_updated: string
}

// relay://site-id/pages
{
  pages: {
    slug: string,
    url: string,
    title: string,
    intent: PageIntent,
    capabilities: string[],
    last_crawled: string
  }[]
}

// relay://site-id/page/{slug}
{
  url: string,
  title: string,
  description: string,
  intent: PageIntent,
  clean_text: string,
  entities: Entity[],
  capabilities: Capability[],
  structured_data: object | null
}
```

### Tool Input/Output Schemas

All tool schemas use Zod with `.describe()` on every field. These descriptions are
surfaced directly to agents consuming the MCP endpoint, so they must be clear and
precise.

```typescript
// search_site
input:  { query: z.string().describe("Natural language search query") }
output: { results: { slug, title, excerpt, relevance_score }[] }

// check_capability
input:  { action: z.string().describe("Describe what you want to do on this site") }
output: { possible: boolean, explanation: string, relevant_page?: string }
```

---

## 9. The Agentic Readiness Score

The score (0–100) is the primary output metric for site owners. It serves as both a
diagnostic and a marketing hook (the public-facing score drives top-of-funnel).

| Dimension | Max Points | Measurement |
|---|---|---|
| Content coverage | 20 | % of discovered pages successfully indexed |
| Intent clarity | 20 | % of pages with high-confidence intent classification |
| Capability detection | 20 | Number of distinct agent capabilities found (capped at 10) |
| Structured data | 15 | JSON-LD or Open Graph presence across pages |
| llms.txt quality | 15 | Completeness score of generated llms.txt |
| MCP endpoint live | 10 | MCP server passing inspector validation |

Score bands:
- 0–30: Not Agent Ready
- 31–60: Partially Agent Ready
- 61–85: Agent Ready
- 86–100: Fully Optimised for Agents

---

## 10. llms.txt Standard

Relay implements the llms.txt specification as proposed by Jeremy Howard (fast.ai).
The generated file follows this structure:

```markdown
# {Site Name}

> {One-sentence business description}

{2-3 paragraph site context for LLMs}

## Pages

- [{Page Title}]({URL}): {One-line page description}
...

## Capabilities

- {Capability description}
...

## Key Facts

- {Fact}
...
```

The file is served at `/{domain}/llms.txt` via Cloudflare Workers and updated on
every successful recrawl.

---

## 11. Site Zero Validation Plan

**Site:** tiny-tools.co
**Owner:** Ian (direct access for deployment and testing)

### Phase 1: Scraper Validation
- [ ] Successfully crawl all pages on tiny-tools.co
- [ ] Confirm HTTP mode is sufficient (no Playwright needed)
- [ ] Clean text extraction quality check (manual review of 5 pages)
- [ ] robots.txt fetched and respected
- [ ] All internal links discovered

### Phase 2: Structuring Validation
- [ ] Intent classification reviewed for each page (manual spot check)
- [ ] Capabilities extracted look accurate and useful
- [ ] llms.txt generated and reviewed
- [ ] Readiness Score calculated and explained

### Phase 3: MCP Endpoint Validation
- [ ] MCP server live at mcp.relay.so/tiny-tools
- [ ] MCP Inspector tool passes all checks
- [ ] Claude Desktop connected to MCP endpoint
- [ ] Test queries answered correctly by Claude via MCP:
  - "What does this site do?"
  - "What tools are available on tiny-tools.co?"
  - "Find the page about {specific tool}"
  - "Can I contact the site owner through this site?"
- [ ] mcp_sessions table recording interactions

### Phase 4: Dashboard Validation
- [ ] Site appears in dashboard with correct status
- [ ] Readiness Score displayed prominently
- [ ] MCP endpoint URL copyable
- [ ] Snippet code displayed and functional
- [ ] Agent activity visible in recent sessions

### Phase 5: End-to-End Demo
- [ ] Record a screen capture showing:
  1. Raw Claude trying to answer questions about tiny-tools.co (baseline)
  2. Claude connected via Relay MCP endpoint answering the same questions
  3. The qualitative difference in accuracy and depth
- [ ] This becomes the primary marketing asset for beta acquisition

---

## 12. Out of Scope (MVP)

The following are explicitly deferred to post-MVP:

- User authentication / accounts (MVP uses a simple relay-id system)
- Monetisation, Stripe, or subscription management
- Multi-user / team access to a site's dashboard
- Per-site MCP API key authentication
- CMS plugins (WordPress, Shopify)
- White-label or agency dashboard
- Custom structuring prompts per site owner
- Webhook triggers for recrawls
- Real-time content streaming via MCP
- Mobile dashboard app
- Public "Agentic Readiness" lookup (future marketing tool)

---

## 13. Success Metrics (MVP)

| Metric | Target |
|---|---|
| Sites indexed end-to-end | 10 (starting with tiny-tools.co) |
| MCP endpoints live and passing validation | 10 |
| Successful Claude Desktop connections via MCP | 10 |
| Average Agentic Readiness Score across sites | > 60 |
| Time from URL entry to MCP endpoint live | < 10 minutes |
| mcp_sessions recorded (proof of agent usage) | > 100 |

---

## 14. Build Sequence and Sprint Plan

### Sprint 1 — Custom Scraper (Weeks 1–2)
Build and validate `packages/scraper` against tiny-tools.co.
Exit criteria: all pages on tiny-tools.co cleanly extracted, structured data parsed,
content fingerprinting working.

### Sprint 2 — Structuring Pipeline (Weeks 2–3)
Build `packages/structurer`, wire to Claude API, validate output quality on
tiny-tools.co pages.
Exit criteria: every page has intent, capabilities, entities. llms.txt generated
and looks accurate.

### Sprint 3 — Shadow Endpoints (Weeks 3–4)
Build `packages/api` routes and Cloudflare Worker for shadow endpoint delivery.
Exit criteria: `/llms.txt`, `/relay/context`, `/relay/sitemap`, `/relay/page/{slug}`
all live and returning correct data.

### Sprint 4 — MCP Server (Weeks 4–6)
Build `packages/mcp-server`. This is the highest-priority deliverable.
Exit criteria: MCP Inspector passes. Claude Desktop connects successfully.
All resources and tools return correct data. mcp_sessions logging.

### Sprint 5 — Snippet + Dashboard (Weeks 6–8)
Build `packages/snippet` and `packages/dashboard`.
Exit criteria: end-to-end user journey works. Site owner can connect a site,
see their score, copy their snippet, and view agent activity.

### Sprint 6 — Beta Expansion (Weeks 8–12)
Onboard 9 additional sites beyond tiny-tools.co.
Identify and fix edge cases in scraper (complex sites, JS-heavy, large page counts).
Refine Agentic Readiness Score algorithm based on real data.

---

## 15. Risks and Mitigations

| Risk | Likelihood | Mitigation |
|---|---|---|
| JS-heavy sites break HTTP scraper | High | Playwright fallback handles this |
| MCP spec changes (it is evolving fast) | Medium | Abstract MCP layer, version pin the spec |
| Claude API costs too high at scale | Medium | Batch processing, cache structured output aggressively |
| robots.txt blocks Relay crawler | Low | Respect robots.txt, provide manual override for site owners |
| Large sites exceed processing capacity | Low | MVP targets <200 page sites; queue architecture handles scale |
| MCP not adopted as standard | Low | Also implement llms.txt as fallback; hedge across standards |

---

## 16. Acquisition Readiness Checklist

The following must be true to be acquisition-attractive:

- [ ] 5,000+ active MCP endpoints
- [ ] mcp_sessions table showing genuine agent usage at scale
- [ ] Proprietary scraping + structuring pipeline with no external dependency
- [ ] Demonstrable improvement in agent task completion vs raw web (benchmark study)
- [ ] Clean IP ownership (no open source licensing complications)
- [ ] MoM growth in connected sites
- [ ] At least one documented enterprise use case
- [ ] Data processing agreement and privacy policy covering crawled content
