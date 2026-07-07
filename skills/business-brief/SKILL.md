---
name: business-brief
description: Use this when the user wants to turn a free-text store description into a single grounding file for marketing - triggers include "create a brand brief", "make a brand file", "write my store description .md", "build my business compacted file", "summarize my brand for ads", or "positioning doc". Also use proactively BEFORE running the other marketing skills (hook-generator, campaign-concept, higgsfield-prompt-combiner) whenever no BRAND_BRIEF.md exists yet - offer to generate one first so the rest of the pipeline has a shared source of truth. Takes what the user sells, who buys, price posture, and tone, and compacts it into BRAND_BRIEF.md (~1500-2000 chars).
---

# business-brief

## Purpose
Turn a messy, free-text description of a store into one tight, reusable grounding file: `BRAND_BRIEF.md`. This brief is the shared source of truth for the whole marketing-creative pipeline - every downstream skill reads it so hooks, campaigns, and image prompts all speak with the same audience, positioning, and voice. It is a *compacted* brief (roughly 1500-2000 characters), not an essay: dense, specific, and skimmable.

This skill is part of the marketing-creative pipeline. It is self-contained instructions for Claude and depends on no application code.

## When to use
- The user asks for a brand brief, brand file, store description file, positioning doc, or "business compacted file".
- The user is about to run `hook-generator`, `campaign-concept`, or `higgsfield-prompt-combiner` and no `BRAND_BRIEF.md` exists yet. Offer to make one first.
- The user has scattered brand facts (product list, sourcing notes, price points, tone ideas) and wants them synthesized into one reference.

## When NOT to use
- A good `BRAND_BRIEF.md` already exists and the request is downstream (generating offers, campaigns, or images). Use the relevant pipeline skill instead; only regenerate the brief if the user asks or the facts changed.
- The user wants full brand strategy, naming, or a long-form deck. This produces a compact operational brief, not a strategy document.

## Inputs it accepts
Either works:
1. **Free description** - a paragraph or two where the user describes what they sell, the products, who buys, price posture, and how it should sound. Most common input.
2. **Interview answers** - if the user prefers, ask a short set of questions and assemble their answers.

You can also fold in any facts the user has already shared in the conversation (product names, materials, currency, market).

## Process
Extract and compact into these fields. Infer sensibly from context; do not pad.

1. **Store name** - the customer-facing name.
2. **What it sells + materials/sourcing + price posture** - one or two sentences. What the catalog is, what it is made of or how it is sourced, and where it sits on price (value / mid / premium / luxury).
3. **Audience** - who buys: rough age, life stage, and mindset (what they care about when buying this).
4. **Positioning** - the one-line promise, and where it sits versus the obvious alternatives.
5. **Tone** - three to five voice adjectives, plus what it must never sound like.
6. **Key objection to overcome** - the single biggest reason a fitting buyer hesitates, and the one-line answer to it. This is the most valuable field; make it real, not generic.
7. **Optional trailing lines when known** - `Market:`, `Default currency:`, `Product mix:`, `Design notes:` (fonts, colours, logo usage).

### Clarify-first rule
Five fields are CRITICAL: **name, what it sells, who buys, price posture, key objection.** If any of these is missing and cannot be reasonably inferred from what the user gave you, ask up to **3 crisp clarifying questions first**, then proceed. If everything critical is present or safely inferable, do not interrogate the user - infer and write the file.

### Voice of the brief itself
Plain and specific. No marketing fluff, no hype adjectives stacked for their own sake, no em-dashes used as decoration. Every line should tell a downstream skill something it can act on. Keep the whole file to roughly 1500-2000 characters. If you are running long, cut adjectives before you cut facts.

## Output
Write the result to a file named **`BRAND_BRIEF.md`** in the working directory (or wherever the user keeps the project). Confirm the path back to the user. Use this exact skeleton:

```markdown
# <Store Name>
<one or two sentences: what it sells, made of / sourced how, price posture>
- **Audience:** <who buys, age, mindset>
- **Positioning:** <the one-line promise / where it sits vs alternatives>
- **Tone:** <voice adjectives; what it never sounds like>
- **Key objection to overcome:** <the single biggest reason people hesitate, + the answer>
Market: <region>
Default currency: <code + formatting>
Product mix: <the main categories / hero SKUs>
Design notes: <fonts, colours, logo usage>
```

Include the trailing `Market:` / `Default currency:` / `Product mix:` / `Design notes:` lines only when you actually know them. Drop any you would have to invent.

## Worked example

**Messy user description (input):**
> ok so my brand is called Ember & Oat, we roast specialty coffee, single-origin stuff mostly from Ethiopia and Colombia, small batch, we do whole bean and ground. it's not cheap, bag is like £14-18, we're going for the people who already got into coffee and are bored of supermarket beans but find the hardcore third-wave places kind of intimidating and snobby. want it to feel warm and human, like a knowledgeable friend, not a wine-snob tasting-notes lecture. biggest problem is people think £16 for coffee is mad when Tesco is £4. UK based, sell in pounds.

**Finished `BRAND_BRIEF.md` (output):**

```markdown
# Ember & Oat
Small-batch specialty coffee roasters. Single-origin beans, mostly Ethiopian and Colombian, roasted in small batches and sold as whole bean or ground. Premium posture: £14-18 a bag, well above supermarket coffee and priced like a considered treat.
- **Audience:** Curious home-coffee drinkers, roughly 28-45, who have outgrown supermarket beans but find hardcore third-wave roasters snobby and intimidating. They want better coffee without the gatekeeping.
- **Positioning:** The friendly step up from the supermarket aisle. Genuinely great specialty coffee explained like a knowledgeable friend would, not a connoisseur showing off.
- **Tone:** Warm, human, plain-spoken, quietly confident, a little playful. Never snobby, never a wine-style tasting-notes lecture, never cold or clinical.
- **Key objection to overcome:** "£16 for coffee is mad when the supermarket is £4." Answer: reframe per-cup, not per-bag. A bag is around 15-18 cups, so it is roughly £1 a cup for coffee that beats the café, and it is fresh-roasted, not sat on a shelf for months.
Market: United Kingdom
Default currency: GBP (£, symbol before amount, e.g. £16)
Product mix: Single-origin whole bean and ground; Ethiopian and Colombian hero SKUs; roast-to-order small batches.
Design notes: Warm, earthy palette; friendly rounded wordmark; approachable over luxe.
```

Notice every critical field is filled, the objection carries a concrete answer, and the trailing lines only appear because the input actually supported them. Design notes here are lightly inferred from the stated "warm and human" intent; keep such inferences modest and clearly grounded.

## Works well with
This brief is the first stage of the marketing-creative pipeline:

**business-brief → hook-generator → campaign-concept → higgsfield-prompt-combiner**

- **hook-generator** reads the Audience, Positioning, and Key objection to write offers and hooks whose angles actually fit this buyer and protect margin, instead of bare discounts.
- **campaign-concept** reads the Tone, Positioning, and price posture to build campaign concepts with on-brand copy and art direction, and to tie each concept back to the brand's market and price point.
- **higgsfield-prompt-combiner** reads the Design notes, Market, and currency so generated image prompts use the right palette, on-image language, and price formatting for the market.

Whenever a user starts partway down the pipeline with no `BRAND_BRIEF.md`, generate one with this skill first so every later stage shares the same ground truth.
