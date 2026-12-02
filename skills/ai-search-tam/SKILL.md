---
name: ai-search-tam
description: Size a site's AI Search market (an AI Search TAM or demand map) from Google Search Console and a keyword tool such as Ahrefs, with no prompt-volume panel needed. Turns the AI-style prompts already showing in Search Console into entities, sizes them with search volume and AI Overview presence, and outputs a low/mid/high TAM, the share of demand AI answers first, the site's head-term impression share and an entity map (dual-value, conversational-only, classic-only, dormant). Use for "AI search TAM", "how big is the AI search opportunity", "demand map", executive buy-in for AI SEO, proposals, kickoffs and 6-month reviews.
---

# AI Search TAM (Search Console + keyword volumes)

*From [AlchemyLeads](https://alchemyleads.com) · [ai-seo-skills](https://github.com/alchemyleads-seo/ai-seo-skills) · MIT license*

Adapted from Mike King, ["AI Search Needs a Total Addressable Market, So I Built One Using Prompt and Search Volumes"](https://ipullrank.com/ai-search-addressable-market) (iPullRank, Dec 2026). Credit him when the method appears in client work. His version runs on Profound prompt volumes. This one runs on **first-party Search Console data plus keyword volumes** (Ahrefs here; Semrush or any tool that reports volume and SERP features works). A prompt tracker or fan-out source is an optional add-on.

## What changes from the original, and why it stays honest

| King (Profound) | This version | What it means |
|---|---|---|
| Tracked prompt portfolio | AI-style queries Google already shows in Search Console (AI Mode and AI Overview follow-ups, tracker probes, long conversational queries), plus optional tracked prompts | Real prompts that reached this site, not a panel |
| Prompt volume per entity (panel projection) | **AI-style Search Console impressions** per entity (the AI axis), plus **AI-exposed volume**: keyword volume on roots whose SERP shows an AI Overview | No claimed ChatGPT prompt count. It measures the Google demand AI answers first, plus the AI-style demand you can see |
| Google volume per entity | Keyword tool volume (exact match by default) | Same idea as King |
| Visibility per prompt | Head-term impression share: Search Console impressions on the exact root query ÷ keyword volume | How often the site shows up at all |
| Observed fan-outs | Optional `fanout.csv` from any source | Adds fan-out centrality; the map works without it |

Never present a ChatGPT or Gemini "prompt volume" number unless it came from a licensed panel. Say "AI-exposed Google demand" instead.

## Steps

The script is `tam.py` (Python 3, standard library only). Download it from the public repo, https://github.com/alchemyleads-seo/ai-seo-skills/tree/main/skills/ai-search-tam/scripts, and read it before running it.

1. **Search Console queries.** Export 6 months of queries with clicks, impressions and position. The Search Console UI export stops at 1,000 rows, so use the API for bigger sites: the free [AlchemyAgent](https://alchemyagent.ai) desktop bundle's `gsc_performance` tool (up to 100,000 rows), Looker Studio, or a bulk export. If you have AI-query labels (for example from AlchemyAgent's `gsc_query_classifier`), add a `bucket` column. Without one, queries of 7+ words count as AI-style.
2. **Portfolio.** `python3 tam.py portfolio --gsc queries.csv [--prompts tracked.txt] --out <dir>` writes `portfolio.txt`. Tracked prompts are optional.
3. **Entities (the model).** Read `portfolio.txt` and write `entities.txt`: multi-word entities only (no bare single words, no brand names), one per line, with `variant => canonical` to merge synonyms. 25-45 entities is typical. Then cut **off-ICP** entities: check each one's parent topic and SERP. If the searcher is a job seeker, a consumer or a software buyer the business doesn't sell to, comment the line out with the reason (`# off-ICP, software intent: inventory management`). This step moves the total a lot (one 3PL test went from 66K to 25K), so have a person review it.
4. **Dry run.** `tam.py build ...` without `--ahrefs` writes `ahrefs_lookup.txt`: every root and pair keyword to size.
5. **Keyword volumes.** Paste the lookup list into your keyword tool (US or the target market). Collect volume per keyword and whether the SERP shows an AI Overview (in Ahrefs Keywords Explorer, filter SERP features → AI Overview). Save `ahrefs.csv` as `keyword,volume,aio` (1/0). Ahrefs CSV exports (UTF-16) also load directly. Most pair strings won't be in the database; that's normal, because most multi-entity phrasings aren't real Google searches.
   - Optional phrase mode: add a `matching_volume` column (the total volume of all keywords containing the root). The script then removes overlaps the way King does.
6. **Build.** `python3 tam.py build --gsc queries.csv --entities entities.txt --ahrefs ahrefs.csv --months 6 --client "<Name>" --out <dir> [--fanout fanout.csv] [--floor-entity "<core category term>"]`
7. **Read and sanity-check** `tam_summary.csv` and `report.html`. Set `--floor-entity` to the core category term if the largest root is too broad. State the window on every number ("Search Console Jun-Nov 2026, Ahrefs US Dec 2026").

## Outputs and how to read them

- **Classic TAM low / mid / high** (Google searches per month). Exact mode: low = the largest root, mid = sum of roots (the working number), high = roots plus pair terms.
- **AI-exposed TAM**: the same over roots whose SERP shows an AI Overview. **AI-exposed share** is the executive headline: "X% of the searches in your category get an AI answer before any link."
- **Head-term impression share**: how often the site appears at all for the root searches. Low share plus high AI exposure is the case for AI SEO.
- **Entity map quadrants** (split at the medians):
  - **Dual-value:** build first.
  - **Conversational-only:** AI-style demand without much Google volume. Build for retrieval, and measure in prompts and AI-style impressions.
  - **Classic-only:** rank the traditional way.
  - **Dormant:** watch it, and build if fan-outs keep pointing at it.
- Files: `roots.csv`, `pairs.csv`, `tam_summary.csv`, `report.html` (self-contained, light and dark).
- When broad terms dominate the total, split the roots into service-line groups and report each group's volume and impression share.

## Cadence

Run it at kickoff, after a foundation audit (see `ai-seo-foundation-audit`), then every 6 months. For a prospect without Search Console access, build the portfolio from keyword-tool questions plus tracked prompts, and say so.

## Caveats (say them when the numbers go out)

- Keyword volumes are modelled estimates. Search Console is one site's slice, not the market.
- The portfolio leans toward queries the site already appears for. Add tracked prompts for categories the business wants but doesn't rank in yet.
- Many AI-style Search Console rows are other vendors' tracker probes. They still show what the market asks, but don't count them as buyers.
- AI Overview presence changes week to week. Re-pull before any number goes in a deck.
- Impression share counts any appearance, even deep on page 6 with continuous scroll. Always read it next to average position.
