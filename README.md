# Fit Intelligence for Fashion Shopify Brands — MVP Spec

Working name: **RunsSmall** (alternatives: Fitnote, SizeSignal). Check trademark and domain before committing.

One-line pitch: reads a brand's return reasons and product reviews, tells the founder which SKUs are losing money to fit problems and why, then publishes a data-backed fit note and size recommendation on the product page so the next buyer picks the right size.

Buyer: founder or ecom manager at a fashion Shopify brand doing $500K–5M/yr. Pain: 15–25% return rates, no idea which products or reasons drive them, no time to read 400 reviews.

---

## 1. Product scope (v1)

Ship exactly four things:

1. **Ingestion** — pull orders, returns/refunds, products/variants from Shopify; pull reviews from Judge.me API or CSV upload (covers brands on Loox/Okendo/Yotpo until those integrations exist).
2. **Classification pipeline** — LLM tags every return note and review against a fixed fit taxonomy, aggregated per product/variant.
3. **Dashboard** — "money leak" table: return rate, fit-related share, estimated cost per product, with evidence quotes. Weekly email digest.
4. **Fit note publishing** — merchant approves an auto-drafted fit note ("Runs small: 68% of buyers who mentioned fit sized up"); it renders on the product page via a theme app extension reading a metafield. Zero storefront latency, no API call.

Deferred to v2: size quiz widget, Loop/AfterShip returns integration, support email parsing, before/after ROI attribution reports, multi-language.

## 2. Stack

- **App framework:** official Shopify Remix app template (OAuth, session storage, App Bridge, Polaris admin UI out of the box).
- **DB:** Postgres (Neon or Supabase) + Prisma.
- **Jobs:** Trigger.dev (or BullMQ + Upstash Redis) for backfills and nightly aggregation.
- **LLM:** Claude Haiku for classification (structured JSON output, Batch API for historical backfill), Sonnet for fit-note phrasing. Cache by text hash so nothing is classified twice.
- **Hosting:** Fly.io or Railway.
- Rough LLM cost: ~200 tokens per text; a 20k-text backfill costs a few dollars on the Batch API. Negligible against $49/mo pricing.

## 3. Shopify integration

**Scopes (request the minimum):**
- `read_products`, `write_products` (metafields for fit notes)
- `read_orders` — note: history beyond 60 days requires `read_all_orders`, which needs Shopify approval. Design the backfill to work with 60 days first; apply for `read_all_orders` in parallel.
- `read_returns`

**Protected customer data:** orders access triggers Shopify's data protection review. Store no customer PII. Persist only order ID, line items, variant IDs, timestamps, and return reason text. This makes the review straightforward and is a selling point.

**Key objects:** the GraphQL Admin API `Return` / `ReturnLineItem` already carry a `returnReason` enum (`SIZE_TOO_SMALL`, `SIZE_TOO_LARGE`, `COLOR`, `DEFECTIVE`, `STYLE`, `UNWANTED`, etc.) plus a free-text `returnReasonNote`. The enum gives you a baseline signal on day one; the LLM adds granularity (which body zone, how severe) from notes and reviews. For brands that only issue refunds without Shopify Returns, fall back to `Refund.note`.

**Webhooks:** `orders/create`, `returns/request`, `returns/approve`, `refunds/create`, `products/update`, `app/uninstalled`, plus the mandatory compliance trio: `customers/data_request`, `customers/redact`, `shop/redact`.

**Storefront:** theme app extension with one app block that reads metafield `runssmall.fit_summary` and renders the fit note under the size selector. Merchant drags it into place in the theme editor.

**Billing:** `appSubscriptionCreate` with a 14-day trial.

## 4. Data model

```prisma
model Shop            { id, shopifyDomain, accessToken(enc), plan, avgReturnCost, installedAt }
model Product         { id, shopId, shopifyProductId, title, category }
model Variant         { id, productId, shopifyVariantId, sizeLabel, sku }
model OrderLineItem   { id, shopId, shopifyOrderId, variantId, qty, price, orderedAt }
model ReturnLineItem  { id, shopId, shopifyReturnId, variantId, qty, reasonEnum, reasonNote, returnedAt }
model Review          { id, shopId, productId, source, externalId, rating, body, createdAt }
model FitSignal       { id, shopId, productId, variantId?, source(RETURN|REVIEW),
                        code, direction(SMALL|LARGE|NA), bodyZone(BUST|WAIST|HIP|SHOULDER|LENGTH|SLEEVE|NA),
                        confidence, evidenceQuote, sourceId, createdAt }
model FitProfile      { id, productId, computedAt, verdict(TTS|RUNS_SMALL|RUNS_LARGE|MIXED),
                        sizeUpPct, signalCount, topIssues Json, draftNote, status(DRAFT|APPROVED|PUBLISHED) }
```

Fixed taxonomy (~15 codes): `SIZE_SMALL, SIZE_LARGE, TIGHT_BUST, TIGHT_WAIST, TIGHT_HIPS, TIGHT_SHOULDERS, TOO_SHORT, TOO_LONG, SLEEVE_FIT, FABRIC_QUALITY, FABRIC_FEEL, COLOR_MISMATCH, STYLE_DISLIKE, CHANGED_MIND, DAMAGED, OTHER`. A fixed taxonomy is what makes the numbers comparable across products and time; do not let the LLM invent categories.

## 5. LLM pipeline

1. **Normalize** — collect return notes and review bodies; skip empty/duplicate texts by hash.
2. **Classify** — one Haiku call per text, strict JSON schema: `{is_fit_related, codes[], direction, body_zone, severity, quote}`. Temperature 0. Batch API for backfill, streaming queue for new webhooks.
3. **Aggregate** — nightly job per product: require a minimum of 5 signals before computing a verdict; compute `sizeUpPct` (share of fit-related signals saying "too small"), dominant issues, trend.
4. **Draft the note** — Sonnet writes one customer-facing sentence, constrained to the computed stats passed in the prompt (the model phrases, the aggregation decides). Example output: "Fits snug in the shoulders. Most reviewers recommend one size up."
5. **Guardrails** — nothing publishes without merchant approval; every stat in the dashboard links to its evidence quotes; below the signal threshold the product shows "not enough data yet" instead of a guess.

## 6. Dashboard v1

One table, sorted by money lost: product, units sold, units returned, return rate, fit-related share, estimated cost (units returned x merchant-set avg cost per return, default $15 + lost margin), top reason with a quote. One detail page per product with the signal breakdown and the approve/edit/publish flow for the fit note. That is the whole v1 admin. Resist adding charts before a paying user asks.

Retention lever (build in v1, even crudely): once a fit note is published, track the product's return rate in the 60 days after vs the 60 days before and show the delta. The merchant seeing "return rate on the Riviera Dress fell from 31% to 19% after the fit note" is what stops churn.

## 7. Pricing

- Starter $49/mo — up to 500 orders/mo analyzed
- Growth $149/mo — up to 5,000
- Scale $299/mo — up to 20,000
- 14-day free trial, annual at 2 months off.

Anchor in all copy: one prevented return per week pays for Starter.

## 8. Eight-week plan

- **Wk 1 — concierge, no app.** Python script + Claude over CSV exports (orders, returns, reviews) for 3 pilot brands. Hand back a PDF "returns autopsy." This validates the taxonomy, the report format, and willingness to pay before any Shopify code exists.
- **Wk 2–3 — app skeleton.** Remix template, OAuth, ingestion jobs, 60-day backfill.
- **Wk 4 — pipeline + dashboard table.**
- **Wk 5 — fit notes.** Metafields, theme app extension, approval flow.
- **Wk 6 — billing, compliance webhooks, privacy policy, App Store listing draft.**
- **Wk 7 — onboard pilots onto the real app; fix what breaks.**
- **Wk 8 — submit to App Store review** (allow 1–3 weeks for approval and the protected-data review; start it early if possible). Begin content: one teardown post per week, "why [category] gets returned," using anonymized aggregate data.

## 9. Distribution

1. **Cold outreach** (below) to a list built from Storeleads or Charm.io: Shopify + apparel + Judge.me installed + estimated 300–5,000 orders/mo. Judge.me installed means reviews exist, so the concierge report works immediately.
2. **Shopify App Store SEO** — target "reduce returns," "size guide," "fit recommendation." Pilot brands become the first reviews.
3. **Communities** — eCommerceFuel, r/shopify, DTC Twitter/X. Share anonymized findings, not pitches ("analyzed 12,000 return reasons across 9 apparel brands, here's what actually drives them").
4. **Later:** partner listings with returns apps (Loop, AfterShip) once there's traction; they want prevention content, you want their merchant base.

## 10. Risks and mitigations

- **Brands handle returns over email, not Shopify Returns** → reviews are the primary signal (every target brand has them via Judge.me); CSV import covers the rest; support-inbox parsing is a v2 feature.
- **Shopify protected-data review friction** → minimal scopes, no PII stored, documented retention policy. Start the review in week 6, not week 8.
- **Fit Quiz / SizeMe / Kiwi Sizing competition** → they ask the shopper questions or require size-chart setup. You work from data the brand already has and tell the brand something it doesn't know. Lead with the report, not the widget.
- **LLM misclassification embarrassing a merchant** → approval gate, evidence quotes, signal minimums, fixed taxonomy.

---

## 11. Cold outreach drafts

**Email v1 (the question):**

> Subject: which product gets returned most?
>
> Hi [Name], found [Brand] through [specific place: their Judge.me reviews, a TikTok, an eComFuel thread].
>
> Quick question: do you know your top 3 return reasons by product? Most founders I ask can name the product but not the reason.
>
> I'm building a tool that reads return notes and reviews and pinpoints which SKUs lose money to fit issues. Before launch I'm running the analysis by hand for a few brands, free. You export two CSVs, I send back a report within 48 hours showing exactly where the money is going.
>
> Want me to run yours?

**Email v2 (the specific finding, if their reviews are public):**

> Subject: your [product name] reviews mention sizing 14 times
>
> Hi [Name], I pulled the public reviews on [product]. 14 of the last 60 mention fit, and 11 of those say it runs small.
>
> If your return data says the same thing, a one-line fit note on that page probably saves you a few hundred dollars a month in returns. I build software that finds these patterns across a whole catalog. Happy to run your full data for free this week, report back in 48 hours.
>
> Worth a look?

Email v2 converts better because the work is already done in the first line. Doing 10 of these by hand per week is your top-of-funnel until the App Store listing carries weight.

**Follow-up (day 4, one only):**

> Still happy to run this if useful. Takes you 10 minutes to export, takes me a day to send the report. If returns aren't a headache right now, no worries, and good luck with [upcoming drop / season].

**IG DM variant:** compress v2 to two sentences. "Pulled the reviews on your [product], 11 of the last 60 say it runs small. I analyze return + review data for apparel brands, can I run your full catalog free this week and send you the report?"

---

## 12. Landing page copy

**Nav:** logo, How it works, Pricing, CTA button "Run my returns"

**Hero:**
Find out why your products come back.
Sub: [AppName] reads your return notes and reviews, shows you which products are losing money to fit issues, and puts a data-backed fit note on the product page so the next buyer orders the right size.
CTA: Install on Shopify. Secondary: See a sample report.

**Proof bar:** Sizing causes over half of fashion e-commerce returns. Each one costs you shipping twice, processing, and often the sale. You already have the data that explains yours. It's sitting in return notes and reviews nobody has time to read.

**How it works (3 steps):**
1. Connect your store. We pull your last 60 days of orders, returns, and reviews. No customer personal data is stored.
2. Get your returns report. Every return reason and review classified: which products, which sizes, which body zones, with the exact quotes.
3. Approve the fix. We draft a fit note per product ("Runs small, most buyers size up"). You approve it, it goes live on the product page in one click.

**Sample insight block (screenshot mock):**
Riviera Midi Dress: 31% return rate. 24 of 31 returns cite fit, 21 say too small in the bust. Estimated cost last 60 days: $1,140. Suggested note: "Fitted through the bust. If between sizes, size up."

**Results section:** After the fit note went live, we track the product's return rate and show you the change. If it doesn't drop, you'll see that too.

**Pricing:** the three tiers, trial, and the anchor line: one prevented return a week covers the Starter plan.

**FAQ:**
- Do you store my customers' data? No. Order IDs, line items, and the text of return reasons and reviews. No names, no emails.
- We handle returns over email, not Shopify. Reviews alone are enough to start; you can also upload a CSV of return reasons from any system.
- How is this different from a size quiz app? Quiz apps ask your shoppers questions. We start from what your buyers already told you, and we tell you where the money is going before touching your storefront.
- Will it write things that aren't true on my product pages? Nothing publishes without your approval, every claim links to the underlying quotes, and products with too little data show nothing rather than a guess.
- How long until I see the report? Backfill and analysis run on install; most stores see the full report within an hour.

**Footer CTA:** Your last 60 days of returns already explain themselves. Install and read them.
