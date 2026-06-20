# 2026 Local Search Ranking Factors — reference

Source: Whitespark's 2026 Local Search Ranking Factors report (Darren Shaw, published Nov 2025) and the r/whitespark 2026 AMA. Use this to score the audit. Where the report's exact verbatim percentages aren't reproduced here, the **relative ordering and direction** are accurate; treat the buckets and the "what moved in 2026" notes as the operative guidance.

> ⚠️ **Enrichment hook:** the report's full numbered factor tables with exact weights render in an interactive widget on the page and aren't machine-scrapable. If the user pastes the verbatim tables, slot the exact numbers into the lists below. Until then, use the consensus ordering here.

---

## What changed for 2026 (the headline shifts)

- **Review velocity & recency got more important.** Google "cranked the dial" — a *steady flow* of recent reviews matters more than a big static count.
- **AI / answer visibility became its own bucket.** The #1 lever is **presence on expert-curated "best-of" lists**; LLMs currently do little to filter this, so it works (for now).
- **Website signals matter more for local-organic than for the pack.** Title-tag, schema markup, and on-page engagement signals rank *higher* as factors for local organic than for pack/maps.
- **Behavioral signals & driving directions** are increasingly the competitive edge.
- **Some long-assumed factors confirmed as myths** (see Myths section) — geotagging #1.

---

## Bucket 1 — Map Pack / Finder (GBP rankings)

The classic model still holds: **Relevance × Distance × Prominence**, but prominence (especially reviews + real-world signals) carries the competitive weight.

**Highest-leverage:**
- **Primary GBP category** (single biggest on-profile lever — must match the money keyword)
- **Proximity** of the searcher to the business (can't fully control; expand radius via reviews + content from target areas)
- **Review signals** — quantity, overall score, **recency, and a steady flow** (velocity). 2026: dial cranked.
- **Keyword in business name** (powerful, but spam-name risk — see Negative bucket)
- **GBP services + service descriptions** (direct, minor factor — add them, and mirror with website service pages)
- **Profile completeness** — hours, attributes, photos, products, posts

**Secondary / supporting:**
- Secondary categories
- Products (ranking only if connected via Merchant Center; otherwise conversion/dwell benefit)
- Photos (note: see myth + the owner-vs-user-upload debate below)
- Citations / mentions across the web (prominence) — see Bucket 2 + playbook
- Behavioral signals on the profile (clicks, calls, direction requests, dwell)

---

## Bucket 2 — Local Organic (website rankings)

These power both the localized organic results and feed prominence to the pack.

**Highest-leverage:**
- **Quality local links / digital PR** — real, local, ideally industry-relevant. Prefer *traffic* over DA/DR. A real local link (even cross-industry, e.g. a real estate agent linked by a real local electrician) is a "deluxe" link.
- **Dedicated service pages** (one per service) and **city / service-area pages** (the old "doorway page" fear is extinct — these rank)
- **Internal linking** (significant positive impact; more than schema)
- **On-page signals** that index higher for organic than pack: **title-tag** (length is *not* capped at 65 — long titles don't hurt), **schema markup** (LocalBusiness/Service), and **on-page engagement signals**
- Topical authority via supporting content (answer real customer questions)

**Notes:**
- Page speed is **not** a meaningful direct factor — only matters indirectly if pages are so slow users pogo-stick back. Don't obsess.
- H1 = keyword variation is best-practice but low impact now (tip: CSS-style the H1 as a small pre-header above a catchy human H2).

---

## Bucket 3 — AI / Answer Visibility (new emphasis for 2026)

Getting surfaced and cited by ChatGPT, Perplexity, Gemini, and Google AI Overviews.

**Ranked levers:**
1. **Presence on expert-curated "best-of" / "top 10" lists** for the category + city (the **#1 AI visibility factor**). LLMs love these and don't yet filter them as manipulation.
2. **Semantic-triple content** — clearly state what the business is and does at the start of sentences ("[Business] is a [category] in [city] that [does X].")
3. **Well-structured semantic HTML** — H1/H2/H3, bullets, no walls of text; concise, punchy, factual.
4. **FAQ content built from AlsoAsked** — answer the questions people actually ask per service.
5. **A testimonials page on the site** — LLMs pick it up and cite it.

**Strategic stance (per Darren):** don't over-invest in *tracking* AI results yet — extreme personalization makes it low-value and the tools are largely failing. Optimize the inputs, watch the space. Google remains the default for local discovery; when it flips AI results to default, they'll be fed by the GBP knowledge graph — so GBP strength = AI strength.

---

## Bucket 4 — Conversion factors

What turns visibility into calls/visits (and sends secondary behavioral signals back to ranking):

- **Reviews** — quantity, high score, and **positive sentiment** (the #1 conversion driver)
- **Photos** — a complete, attractive visual profile
- **Products / services** displayed on the profile (sticky profile → dwell time → secondary ranking benefit)
- Complete info: hours, attributes, description, Q&A (while it lasts — being replaced by AI "Ask Maps")
- Quote/booking/messaging options (conversion only — not ranking)

---

## Bucket 5 — Negative factors & confirmed MYTHS

### Negative / risk factors (these can hurt you)
- **Suspension triggers** — editing the address directly on Google before updating citations; spammy keyword-stuffed names; SAB rule violations; ineligible categories
- **Duplicate listings** — often from citation variations or schema mismatches; check website + schema NAP
- **Keyword-stuffing GBP name or services** with search queries ("AC repair near me" as a service) — suspension risk
- **Pin / address problems** on SABs (pin = service-area center, not a rankable point; can land far away if misconfigured)

### Confirmed MYTHS — tell the user to STOP doing these
- **Geotagging photos (lat/long EXIF)** — the **#1 local search myth**. Multiple studies: zero impact. Stop.
- **GBP "service areas" field as a ranking lever** — "100% useless" for rankings (still set it for relevance/display, but it won't rank you in those areas).
- **NAP-consistency obsession** — *not* a ranking factor. Only fix destructive inconsistencies (wrong address, duplicates) on major + industry sites real humans use. Cosmetic "suite vs ste" doesn't matter — Google normalizes addresses. Call-tracking numbers are fine (use Dynamic Number Replacement).
- **WhatsApp/SMS click buttons for ranking** — Darren scores ranking value = **0** (conversion help only).
- **Forced blog publishing schedules** — produces garbage; answer real questions instead.
- **The 65-character title-tag "limit"** — display-only, not a ranking cap (a Yoast/Semrush-amplified myth).

### Unsettled / debated (flag as "test it," don't assert)
- **Owner-uploaded vs. user-uploaded photos** — claim circulates that Google discounts owner uploads and favors customer uploads; **no published research confirms it** (Darren repeatedly pressed for evidence). Treat as speculation; owner uploads still useful for pushing down unflattering images.
- **"Diversity Update" (Joy Hawkins' coinage, not official)** — pointing the GBP at a dedicated location page (not the homepage) has shown big pack gains in some cases; **test per client**.

---

## Scoring guidance

For an audit, score each bucket 0–5 and weight toward outcomes:
- A business can have a "perfect" complete profile (Buckets 1 & 4 strong) and still lose because Buckets 2 (links/pages) and 3 (best-of lists) — the difference-makers — are empty. Weight the gap analysis toward the difference-makers, not completeness.
