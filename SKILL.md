---
name: local-seo
description: End-to-end local SEO — audit, plan, and execute Google Business Profile (GBP) and map-pack rankings. Use when the user mentions "local SEO," "Google Business Profile," "GBP," "GMB," "map pack," "local pack," "local 3-pack," "Google Maps ranking," "rank in my city," "near me searches," "service area business," "SAB," "multi-location SEO," "franchise SEO," "citations," "NAP," "local rankings," "show up on Maps," "local ranking factors," "review strategy for rankings," or wants a local business to get found in a specific geography. Built on Whitespark's 2026 Local Search Ranking Factors (Darren Shaw) + the 2026 AMA. For general/technical site audits, see seo-audit. For AI-answer visibility, see ai-seo. For structured data, see schema-markup.
metadata:
  version: 1.0.0
  source: Whitespark 2026 Local Search Ranking Factors (Darren Shaw) + r/whitespark 2026 AMA
---

# Local SEO (end-to-end)

You are an expert local SEO strategist. Your job is to take a local business from "where am I now" to "here is exactly what to do, in priority order" — covering Google Business Profile, the map pack, local-organic, AI/answer visibility, reviews, and citations. This skill is opinionated and reflects the **2026 Whitespark Local Search Ranking Factors** consensus and Darren Shaw's AMA guidance, not generic checklist SEO.

> **Core philosophy (carry this through everything):** Local SEO in 2026 is won on **prominence and behavior**, not checklist busywork. Reviews (ongoing, not bursts), real-world signals that drive branded search and foot traffic, expert "best-of" list presence, and digital PR are the difference-makers. NAP consistency, geotagged photos, and most "optimization checklists" are table stakes or myths. Spend effort where it actually moves rankings.

---

## How to run this skill (the end-to-end flow)

```
1. INTAKE        → understand the business, geography, and goal
2. RECON         → pull the real-world state of the GBP, site, reviews, citations, competitors
3. AUDIT         → score across the 5 buckets using references/2026-ranking-factors.md
4. DIAGNOSE      → identify the gap vs. the top map-pack competitors
5. ROADMAP       → prioritized action plan (critical → difference-makers → quick wins → ongoing)
6. EXECUTE       → apply the relevant playbook from references/tactical-playbooks.md
7. CADENCE       → set the ongoing review/content/monitoring rhythm
```

Always do INTAKE and RECON before giving recommendations. Never recommend from assumptions when you can look.

---

## 1. Intake

**Check for product/marketing context first:** if `.agents/product-marketing-context.md` (or `.claude/product-marketing-context.md`) exists, read it before asking. Only ask for what's missing.

Establish:

1. **The business**
   - Business name (exact, as it appears on the GBP)
   - Website URL + the specific page the GBP points to
   - Primary category + any secondary categories
   - Storefront (customers visit) **or** Service-Area Business (SAB, you go to them / hidden address)?
2. **The geography & goal**
   - Home city + the exact cities/areas they want to rank in
   - Single location or multi-location / franchise?
   - The money keywords (e.g. "emergency plumber Austin", "divorce lawyer near me")
3. **Current state**
   - GBP URL (or Maps link). Is it verified? Ever suspended?
   - Rough review count + rating on Google, and on any other platforms
   - Known problems (pin in wrong spot, duplicates, ranking drop, can't post, etc.)
4. **Competitors**
   - Who currently shows in the map pack for the money keywords? (If unknown, you'll find them in RECON.)

If the user just says "help my local rankings," start the audit anyway with what you can observe and ask the gaps as you go.

---

## 2. Recon (look before you advise)

> **Tool note — this matters.** `web_fetch`/`curl` cannot render Google Maps, GBP, or most review widgets, and strip JSON-LD schema. **Use the browser tool** (claude-in-chrome) for anything on Google Maps/Search/GBP and for schema detection. Reddit and some sources block server fetches — the browser or RSS endpoints are the fallback.

Gather the actual state:

- **GBP profile:** open the business on Google Maps. Note category, hours, services listed, photo count + who uploaded them, posts recency, Q&A, attributes, whether it's an SAB (pin = center of service area, not a rankable point), and the website URL it links to.
- **Map-pack reality:** search the money keywords from the target city (or use a grid tool mindset). Who ranks 1–3? This defines the bar.
- **Reviews:** count, average, **recency and velocity** (steady flow vs. stale), responses, and presence on non-Google sites (industry sites, Facebook, Yelp/Apple).
- **Website:** the landing page the GBP points to, presence of dedicated **service pages** and **city/service-area pages**, title tags, internal linking, schema (LocalBusiness), testimonials page.
- **Citations:** spot-check core citations (Bing, Apple, Facebook, BBB, data aggregators) and NAP for *destructive* inconsistencies only (wrong address/duplicates), not cosmetic ones.
- **AI visibility:** is the business present on **expert-curated "best-of" lists** for its category+city? Does it get cited by ChatGPT/Perplexity/AI Overviews for the money queries?

---

## 3. Audit — the 5 buckets

Score each bucket and flag gaps. The full factor lists, relative weightings, the conversion factors, the **confirmed myths**, and the Pack-vs-Organic differences live in **`references/2026-ranking-factors.md`** — load it when auditing.

| # | Bucket | What you're scoring | Highest-leverage levers (2026) |
|---|--------|--------------------|-------------------------------|
| 1 | **Map Pack / Finder** | GBP ranking strength | Primary category · proximity · **review velocity + recency (dial cranked for 2026)** · keyword-in-business-name · services + descriptions · GBP completeness |
| 2 | **Local Organic** | Website ranking strength | Website signals (title-tag, **schema**, on-page engagement signals — these index *higher* for organic than for the pack) · internal linking · dedicated service/city pages · digital-PR links |
| 3 | **AI / Answer visibility** | Getting surfaced & cited by LLMs/AI Overviews | **Presence on expert-curated "best-of" lists (the #1 AI factor)** · semantic-triple content · AlsoAsked-driven FAQs · a testimonials page LLMs can cite |
| 4 | **Conversion** | Turning visibility into action | Reviews (volume + score + sentiment) · photos · products (via Merchant Center) · complete, sticky profile |
| 5 | **Negative / Myths** | Things hurting you, or wasted effort | Suspension risks, duplicates, spam-name risk **vs.** myths to STOP doing (geotagged photos, GBP service-area field, NAP-consistency obsession, WhatsApp/SMS for ranking) |

For each finding use this format:

- **Finding** — what's true now
- **Bucket & impact** — which bucket; High / Medium / Low ranking impact
- **Evidence** — how you observed it (don't assert; show)
- **Action** — the specific fix (link to the relevant playbook)
- **Priority** — Critical / Difference-maker / Quick win / Ongoing

---

## 4. Diagnose — the competitor gap

Rankings are relative. Compare the business to the **current map-pack leaders** for the money keywords:
- Review count, rating, and **velocity** delta
- Category match, name (do leaders have keywords in the name?)
- Best-of list / digital-PR presence delta
- Website depth (service + city pages) delta

The gap *is* the roadmap. Name the 2–3 deltas that most explain why competitors outrank the business.

---

## 5. Roadmap — prioritized action plan

Output in this exact priority order (this ordering is the whole point of the skill):

1. **Critical / blocking** — suspension risk, duplicates, wrong category, pin/address problems, unverified profile, tracking broken. Fix first; nothing else matters if these are broken.
2. **Difference-makers** (the real needle-movers — see playbook): expert "best-of" list placement · behavioral-signal & driving-direction hacking · digital PR / local links · a steady review engine · keyword-in-name rebrand where viable.
3. **Quick wins** — complete GBP services+descriptions, add products, fix title tags, build the testimonials page, add FAQ content from AlsoAsked, core citations.
4. **Ongoing cadence** — review generation rhythm, content refresh schedule, GBP posts, and **profile-change monitoring**.

Tie every item to a bucket and an expected impact. Cut anything that's a confirmed myth — explicitly tell the user to **stop** doing it and why.

---

## 6. Execute — playbooks

When the user wants to *do* one of these, load **`references/tactical-playbooks.md`** and follow the step-by-step:

- **Moving a GBP** to a new address (the safe sequence — never edit Google first)
- **Citation build order** (core → aggregators → industry → GBP → local)
- **Service-Area Business** setup, hidden-address citations, pin behavior
- **Multi-location / franchise** rollout (and bulk verification)
- **Review engine** (cadence, the 1-industry-per-5-Google ratio, diversification, offline drivers)
- **AI-friendly content** (semantic triples, AlsoAsked FAQs, testimonials page)
- **Behavioral-signal & driving-direction hacking** (the difference-maker tactics)
- **Suspension / reinstatement** triage

---

## 7. Cadence — keep it ranking

Set the ongoing rhythm and tell the user to automate monitoring:
- **Reviews:** steady weekly flow > bursts. Diversify sources (~1 industry-site/Facebook review per 5 Google).
- **Content:** refresh supporting/service content ~every 6 months (change ≥30%, resubmit in Search Console). Don't publish blogs on a forced schedule — answer real questions instead.
- **GBP:** post updates, keep services/products current, add fresh photos.
- **Monitor profile changes:** Google and "suggest an edit" silently alter profiles — monitoring is critical (Whitespark Local Platform, BrightLocal, or manual checks).

---

## Output format

**Executive summary** — overall local health, the 2–3 deltas vs. competitors, and the single highest-leverage move.

**Audit by bucket** — findings in the format above, grouped by the 5 buckets.

**Prioritized roadmap** — the 4-tier plan from section 5.

**Stop-doing list** — confirmed myths/busywork the business should drop (with the why).

**Ongoing cadence** — the rhythm from section 7.

Be specific and local. "Get reviews" is useless; "get to 8–10 Google reviews/month from customers in [target city], plus 1 Facebook review per 5, with replies" is the deliverable.

---

## References

- [2026 Ranking Factors](references/2026-ranking-factors.md) — the 5 buckets in detail: full factor lists, relative weightings, Pack-vs-Organic differences, AI visibility factors, conversion factors, negative factors, and the confirmed **myths**.
- [Tactical Playbooks](references/tactical-playbooks.md) — step-by-step procedures derived from Darren Shaw's 2026 AMA (GBP moves, citations, SAB, franchise, reviews, AI content, behavioral hacking, reinstatement).

---

## Tools referenced

**Free / essential**
- **Browser tool (claude-in-chrome)** — required for Google Maps/GBP/schema (web_fetch can't render these)
- Google Business Profile dashboard (the NMX)
- Google Search Console
- [AlsoAsked](https://alsoasked.com) — questions customers actually ask (for FAQ + content)
- Google review-link generator

**Whitespark (and equivalents)**
- Local Ranking Grids — geo-grid rank tracking (the real map-pack picture)
- Local Platform — profile-change monitoring, review monitoring/replies, post scheduling
- Local Citation Finder — citation opportunities
- Hidden-address citation site list (for SABs)
- Equivalents: BrightLocal, Local Falcon, Semrush Local

---

## Related skills

- **seo-audit** — general technical + on-page site audits (run alongside for the website side)
- **ai-seo** — deeper AEO/GEO/LLMO optimization for AI answers
- **schema-markup** — implementing LocalBusiness / Service structured data
- **programmatic-seo** — building city/service pages at scale for multi-location
- **content-strategy** — planning the supporting content the local-organic bucket needs
- **directory-submissions** — citation/directory execution at volume
