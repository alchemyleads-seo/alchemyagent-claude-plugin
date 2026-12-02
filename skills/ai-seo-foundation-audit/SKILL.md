---
name: ai-seo-foundation-audit
description: The foundation audit to run before any AI SEO content or prompt-tracking work - 59 checks in 7 groups (crawl and index, real-phone speed and UX, content inventory, trust signals, what Google and AI think the brand is, commercial truth, people). Run it in the first 30 days of an engagement and again every 6 months. Use for "foundation audit", "what should we fix before creating content", "month one AI SEO audit", "6-month re-audit", or before building a content plan for a site that has never been audited.
---

# AI SEO foundation audit

*From [AlchemyLeads](https://alchemyleads.com) · [ai-seo-skills](https://github.com/alchemyleads-seo/ai-seo-skills) · MIT license*

**Rule:** no new content until this audit has run and its priority fixes are scheduled. A prompt tracker shows what AI models say about a brand. Only the site, and what the rest of the web says about it, can change that. Fix the foundation first, then the content and prompt numbers have something to move.

The checklist is adapted from Carl Hendy's "Do these before you track a single prompt" (Audits.com / Salience.com, LinkedIn, Dec 2026). Credit him when the list appears in client work.

## Cadence

| When | What |
|---|---|
| Days 1-30 of an engagement, once access is in place | Full audit, before any new content ships |
| Every 6 months | Full re-run, compared row by row with the last audit |
| After a redesign, migration, CMS change or rebrand | Re-run the affected groups |

Capture your prompt-tracking baseline in month 1 if you use a tracker (you need the before number), but don't optimize toward prompts until the priority fixes are live.

Keep a short state file per site: last run date, next due date (last run + 6 months), a link to the audit, and open priority fixes.

## How to run it in an engagement

| Week | Step |
|---|---|
| 0 | Get access: Search Console, analytics, Bing Webmaster Tools, CMS, Google Business Profile, server or CDN logs if available. Ask the team which forms or pages they already know are broken. |
| 1 | Groups 1, 2 and 5 (crawl, speed, entity and AI answers). These need tools, not the client. Capture the tracking baseline. |
| 2 | Groups 3, 4 and 6 (content inventory, trust, pricing). Book the stakeholder and customer calls (group 7). |
| 3 | Write the audit. Review it internally, then share it with the cut-and-merge list for approval. |
| 4 | Priority fixes scheduled or shipped. Only now: content planning. |
| Every 6 months | Re-run with a "Then → Now" column and lead the summary with what moved. |

## Guardrails

- **Read-only.** The audit finds and proves. Fixes go through your normal change process.
- **Don't rewrite pages that already win.** "Rewrite pages untouched for two years" applies to pages averaging position 8 or lower. Pages in positions 1-7, or carrying a large share of AI impressions, get additive changes at most.
- **Merge and delete with a 301** to the best match whenever a URL has links, impressions or citations. List every cut for the owner to approve first.
- **Verify negatives at the source.** Open the review, the profile, the AI answer. A blank field or a tool's silence means "not checked", not a finding.
- **Evidence on every row:** a URL, a screenshot, or a number with its date range. No row passes without something you looked at.

## The 59 checks

Mark each **Pass / Fix / N/A** with evidence, owner, effort (S/M/L) and priority (P1 = fix within 30 days). Tool names in `code` are from the free [AlchemyAgent](https://alchemyagent.ai) MCP server. Use your own equivalents if you prefer. The Search Console, image, log, OpenStreetMap and mention tools (`gsc_*`, `image_audit`, `log_file_analysis`, `osm_listing`, `community_mentions`, `news_mentions`) run in the AlchemyAgent desktop bundle; with the hosted connector, use Search Console and your own tools for those rows.

### 1. Crawl, index and what bots receive
| Check | How |
|---|---|
| Staging site is noindexed | `site:` the staging host; check robots meta and headers |
| Canonical tags | Self or intended target on top templates, never staging or http |
| Sitemap is current | Sitemap URLs vs the Search Console Pages report; no 3xx, 4xx or noindex URLs in it |
| Redirects | Chains, loops, 302s that should be 301s (any site crawler) |
| 404s, 500s, broken links, broken images | Search Console Pages report plus a crawl; fix or 301 anything with links or traffic. `image_audit` for images |
| Duplicate title tags | Crawl export; rewrite each one to answer the page's question |
| Test it with JavaScript off | `ai_render_check`: what non-JS AI crawlers get in raw HTML. Content, navigation, prices and FAQs must be in the HTML |
| Which AI bots reach the site | `ai_crawler_check` (robots.txt, firewall, noindex), plus server or CDN logs (`log_file_analysis` for Cloudflare) |
| Read the server logs | Crawl waste, bot 4xx/5xx, pages bots never visit |
| Search Console opened weekly | Confirm someone owns it. `gsc_performance` and `gsc_ai_queries` for the data |

### 2. Real-world speed and UX
| Check | How |
|---|---|
| Cheap phone on slow 4G | Browser DevTools: low-end mobile device + Slow 4G throttle on the home page, top landing page and form or checkout |
| Loading speed, layout shift | `pagespeed_check` and `cwv_trend` (field data, not just lab) |
| Fonts under 2MB, images compressed | Network panel weight per page; `image_audit` |
| Hamburger menu, trimmed menus | Mobile navigation opens, closes and every item works; keep top navigation short |
| Site search box | Search three real product or service terms; results must be relevant |
| Forms the team knows are broken | Ask, then submit every form once with a test lead and confirm it reaches the CRM |
| Test the checkout yourself | Ecommerce: a full test order on mobile (test mode or a discount code) |
| Kill pop-ups, stop autoplaying video | List every interstitial and autoplay; intrusive mobile interstitials are a Fix |
| Accessibility basics | WAVE or axe on the home page and top template |

### 3. Content inventory (cut before you add)
| Check | How |
|---|---|
| Pages untouched for 2+ years | Sitemap lastmod or CMS modified date. Position 8+ with impressions goes on the refresh list; positions 1-7 stay or get additive changes only |
| Posts that say the same thing | Two URLs earning the same queries in Search Console; merge and 301 |
| Guides that never ranked, thin pages, dead weight | 16 months of Search Console: zero clicks, very few impressions, no links. Prune or noindex |
| Cut the fluff, delete more | Flag intros and filler that delay the answer |
| Check the dates, refresh every screenshot | Old years, stats, UI screenshots, "new for last year" copy |

### 4. Trust signals on the page
| Check | How |
|---|---|
| Real author and date on advice | Each advice post has a named author with a bio page and a visible published or updated date |
| Team page current, departed staff removed | Compare team and author pages with the current staff list |
| Copyright year | Footer |
| Publish the case studies you can | Ask which results the client can name; list the proof they already have |
| Remove handshake stock photos | Flag generic stock on home, about and service pages |
| Stop "industry-leading", replace adjectives with facts | List every superlative; each needs a number or proof, or it goes |
| Check the claims are true, be honest | Every stat, award, certification and origin claim has a source |
| Read the homepage as a stranger | In five seconds: what they do, for whom, where, and what to do next. Note what a stranger would get wrong |
| Descriptions a human would click | Meta descriptions on the top 20 pages by impressions, lowest CTR first |
| Heading hierarchy | One H1 and a logical H2/H3 order on top templates |
| Fix the ancient structured data | `schema_check`: deprecated types, wrong organization data, broken `sameAs`, dangling `@id`s |

### 5. Entity: what Google and AI think the brand is
| Check | How |
|---|---|
| What the knowledge graph thinks | `entity_check` and `wikipedia_presence` |
| What ChatGPT says they do | Ask ChatGPT, Gemini, Perplexity, Claude and Google AI Mode: "What does {brand} do?", "Is {brand} legit?", "{brand} pricing", "{brand} vs {competitor}". Save the answers word for word with the date |
| Fix what AI gets wrong | For each wrong fact, find the source it came from and fix that source (site copy, directory, review, schema) |
| Match details across profiles | Name, address, phone, founding year, services and logo across Google Business Profile, LinkedIn, review sites, Crunchbase, BBB, Yelp, Apple Maps and Bing Places. Prove each profile is the right company before you count it |
| Google Business Profile | Categories, hours, services, photos, Q&A, posts. `osm_listing` for OpenStreetMap |
| Answer the bad reviews too | Unanswered negative reviews on Google and the main directories (check each is real, current and theirs) |
| Backlink profile | `authority_check` plus your backlink tool: toxic spikes, lost links worth reclaiming, competitor gaps. `community_mentions` and `news_mentions` for unlinked mentions |

### 6. Commercial truth
| Check | How |
|---|---|
| Prices on the pricing page | If they sell at a public price or range and hide it, AI fills the gap with guesses. Recommend a range or "from" price where the business allows it |
| Pricing matches the quote | Compare site pricing with real quotes or invoices; any mismatch is P1 |

### 7. People
| Check | How |
|---|---|
| Speak to key stakeholders | A short call with sales or support: the top buyer questions, top objections, what's broken |
| Speak to the customers | Two or three customer calls or review mining; their words feed the content plan |

## Output

1. **The audit document.** Summary (5-7 bullets, each with a number), then P1 fixes (30 days), the full 59-row scorecard grouped as above, what AI says about the brand (verbatim answers and what's wrong), content to cut or merge (for approval), and 0-3 questions for the owner.
2. The P1 and P2 rows go to the top of the content plan as "fix first".
3. Update the state file with the run date, next due date and open P1s.

**6-month re-runs:** open the last audit, re-check every row, add a "Then → Now" column, and lead with what moved: fixed items, AI answers that changed, speed and index numbers, and anything that regressed.
