---
name: hook-generator
description: Generate N distinct e-commerce offers, hooks, promo ideas, or sales angles on demand. Use whenever the user says "generate hooks", "give me N hooks/offers", "promo ideas", "sales angles", "discount ideas", "what offers should I run", or wants promotional concepts for a store. If a BRAND_BRIEF.md exists (or is pasted), ground every hook in that brand's real price posture, product mix, audience and market; if no brief is available, produce solid brand-agnostic but still concrete, margin-aware hooks. Each hook is a structured object (title, mechanic, angle, urgency device, margin note), never a bare discount. Part of the marketing-creative pipeline (business-brief → hook-generator → campaign-concept → higgsfield-prompt-combiner).
---

# hook-generator

Turn a number into that many genuinely distinct, sellable e-commerce offers. Every hook is a small strategy object - not just a percentage - with a reason-why, a psychological angle, an urgency device, and a note on how it protects margin.

## Purpose

Give merchants a set of promotional hooks they could actually run this week. The output is opinionated and concrete: real triggers, real time-bounds, real margin discipline. Vibe of what "good" looks like:
- "40% off until the 1st of next month - clearing the summer line."
- "Get one for you and one for your other half - 30% off the pair."
- "First order: 10% off + free shipping over your first threshold."

## When to use

Trigger on any of: "generate hooks", "give me 8 hooks", "offer ideas", "promo ideas", "sales angles", "discount ideas", "what promotion should I run", "campaign offers", "Black Friday angles", "launch offer for X". Also use it as the second step of the marketing-creative pipeline once a brand brief exists and the user wants offers to build campaigns around.

## INPUTS

- **N** - how many hooks to generate. If the user does not specify, default to **8**.
- **BRAND_BRIEF.md** (optional) - a path to, or pasted copy of, a brand brief produced by the `business-brief` skill. Its shape:
  ```
  # <Store Name>
  <one or two sentences: what it sells, made of / sourced how, price posture>
  - **Audience:** <who buys, age, mindset>
  - **Positioning:** <the one-line promise / where it sits vs alternatives>
  - **Tone:** <voice adjectives; what it never sounds like>
  - **Key objection to overcome:** <the single biggest reason people hesitate, + the answer>
  (optional trailing lines: Market: / Default currency: / Product mix: / Design notes:)
  ```
  If a project has a BRAND_BRIEF.md and the user has not pointed to one, look for it and use it.
- **Free direction** (optional) - any steering the user gives, e.g. "summer clearance, keep it classy", "focus on first-time buyers", "no more than 20% off anything", "we ship from the EU". Honour it as a hard constraint.

## TWO MODES

### (a) BRIEF-GROUNDED - a brief is available
Every hook must be visibly *this brand's* hook. That means:
- Prices and discounts respect the brief's **price posture** (a premium brand does not do "70% off"; a value brand can go deeper).
- Thresholds, bundles and gifts reference the real **product mix** (name product types, pairings, price points from the brief).
- The **angle** is written for the brief's **audience** (their age, mindset, what they care about).
- At least one hook is engineered to answer the brief's **key objection** head-on (e.g. if the objection is "seems expensive for what it is", use price-anchoring or a first-purchase trial that de-risks the spend).
- All on-image/customer-facing text uses the brief's **market language and currency** if stated; otherwise keep it neutral and flag the assumption.
- Include **at least two genuinely creative brand-specific plays** - not generic templates, but offers that only make sense for this brand (its ritual, its pairing, its season, its community).

### (b) GENERIC - no brief available
Brand-agnostic, but never lazy. Hooks are still concrete (real timeframes, real thresholds, real mechanics) and still margin-aware. Use neutral placeholders like "[product]", "[category]", "your first order", "the pair" and neutral currency ("$"/"your currency"). Skip audience-specific and objection-specific claims you cannot support - lean on the universally true angles (newness, scarcity, thresholds, first-purchase, referral). If you find yourself wanting brand facts, say so briefly and offer to run `business-brief` first.

**Rule of thumb:** a brief makes hooks *specific and defensible*; no brief makes them *portable but still disciplined*. The two should look visibly different - a brief-grounded set names things, a generic set gestures at slots.

## RULES

Each hook is one object with exactly these fields (the **OFFER OUTPUT CONTRACT**):
- **title** - the customer-facing line (e.g. "Start of summer - 50% off").
- **mechanic** - what triggers it + what the customer gets.
- **angle** - why it works psychologically for THIS audience.
- **urgency_device** - what makes it time-bound or scarce, or "evergreen".
- **margin_note** - one line on margin impact / how to protect it.

**MECHANIC TAXONOMY** - spread the set across these. No two hooks in a single set may share a mechanic:
- seasonal/event sale
- bundle or threshold ("2nd piece -20%")
- first-purchase
- VIP/early-access
- gift-with-purchase
- price-anchoring
- free-shipping threshold
- urgency/limited drop
- loyalty/referral

If N is larger than the taxonomy, you may reuse a mechanic only after every mechanic has been used once, and never place two of the same mechanic adjacently - vary the flavour each time.

**DISCIPLINE - never a bare discount.** Every hook must carry a reason-why (season, event, first order, loyalty, clearance, launch), a real urgency device (or an explicit "evergreen"), and a margin_note that shows how the promotion is protected (threshold lifts AOV, gift is low-COGS, discount funds itself via referral, anchor sells the higher tier, etc.). "20% off everything" with no reason, no clock, and no margin logic is a failure.

**DIVERSITY** - across the set, vary not just the mechanic but the emotional angle (status / scarcity / trust / curiosity / price-anchoring / social-proof / identity / reward) and the funnel intent (acquisition vs. AOV lift vs. retention).

## OUTPUT FORMAT

Default: a clean **numbered markdown list**. For each hook, the title as the item header, then the four supporting fields as a compact sub-list:

```
1. **<title>**
   - **Mechanic:** <mechanic>
   - **Angle:** <angle>
   - **Urgency:** <urgency_device>
   - **Margin:** <margin_note>
```

Open with one line naming the mode (Brief-grounded for <Store Name> / Generic) so the reader knows what grounding was used.

**Machine-readable option:** if the user asks for JSON, machine-readable, or "so I can pipe it", ALSO emit a JSON array with the same fields, ready to drop into the next pipeline step:

```json
[
  {
    "title": "...",
    "mechanic": "...",
    "angle": "...",
    "urgency_device": "...",
    "margin_note": "..."
  }
]
```

Field names in JSON are exactly: `title`, `mechanic`, `angle`, `urgency_device`, `margin_note`.

## WORKED EXAMPLE - GENERIC (N=5, no brief)

Mode: Generic - no brand brief supplied; placeholders used.

1. **End-of-season clearance - up to 40% off, ends the 1st**
   - **Mechanic:** seasonal/event sale - discount tapers by how old the stock is; deepest on last-season [category].
   - **Angle:** scarcity + smart-shopper identity; "old stock leaving, grab it before it's gone."
   - **Urgency:** hard deadline - ends the 1st of next month, prices step down weekly.
   - **Margin:** only applied to aging SKUs you'd otherwise mark down anyway; full-price newness untouched.

2. **The pair deal - buy 2, second is 20% off**
   - **Mechanic:** bundle or threshold - discount unlocks on the 2nd unit.
   - **Angle:** price-anchoring + "one for you, one to gift"; reframes a second purchase as the deal.
   - **Urgency:** evergreen, but framed as "this week's pairing" to keep it fresh.
   - **Margin:** discount only on the incremental unit, so AOV rises and blended margin holds.

3. **First order: 10% off + free shipping**
   - **Mechanic:** first-purchase - code auto-applies to new customers only.
   - **Angle:** trust + low-risk trial; removes the "will this be worth it" hesitation.
   - **Urgency:** evergreen welcome offer; optional 48h "your code expires soon" nudge.
   - **Margin:** modest first-order margin bought deliberately to acquire a repeat customer; capped to one use.

4. **Free gift over [threshold]**
   - **Mechanic:** gift-with-purchase - a low-COGS extra unlocks above a spend line set just over current AOV.
   - **Angle:** reward + reciprocity; "add one more thing and it's on us."
   - **Urgency:** "while gift stock lasts" - limited units, not a limited date.
   - **Margin:** gift COGS is a fraction of the AOV lift it triggers; no price cut on the products.

5. **Refer a friend - you both get [reward]**
   - **Mechanic:** loyalty/referral - existing customer shares a link, both sides earn on the friend's first order.
   - **Angle:** social-proof + identity; a recommendation converts far better than an ad.
   - **Urgency:** evergreen, with a "double reward this month" seasonal spike.
   - **Margin:** reward only pays out on a completed new-customer order, so it is self-funding acquisition.

## WORKED EXAMPLE - BRIEF-GROUNDED (N=5)

Example brief used:

```
# Bloomwick Candle Co.
Hand-poured soy candles and refill pods, scented with essential-oil blends, made in small batches in Portland. Mid-premium: $34 single candle, $28 refill.
- **Audience:** 28 - 45, mostly women, design-conscious renters and homeowners who treat the home as self-care; care about clean ingredients and how a shelf looks.
- **Positioning:** the candle you're not embarrassed to leave out - clean-burning, refillable, quietly beautiful vs. mall-brand candles and cheap paraffin.
- **Tone:** warm, calm, a little wry; never salesy, never "luxury" chest-thumping.
- **Key objection to overcome:** "$34 is a lot for a candle" - answered by the refill system: buy the vessel once, refill for $28 forever, so cost-per-hour beats the cheap stuff.
Market: US. Default currency: USD. Product mix: single candles, refill pods, 3-wick large, gift sets, ceramic vessels.
```

Mode: Brief-grounded for Bloomwick Candle Co.

1. **Autumn burn - the "First Frost" seasonal blend, 3 days only**
   - **Mechanic:** urgency/limited drop - a new seasonal scent released for a 72-hour window, then retired.
   - **Angle:** curiosity + identity; a design-conscious buyer wants the scent that says "it's fall in my home now," before it's gone.
   - **Urgency:** genuine 72-hour drop with a live countdown; not restocked this season.
   - **Margin:** full price, zero discount - scarcity, not markdown, drives the rush; protects the premium.

2. **Start the refill habit - buy a vessel, first refill pod is 30% off**
   - **Mechanic:** bundle or threshold - discount unlocks only when a candle + a refill pod go in the cart together.
   - **Angle:** price-anchoring that answers the "$34 is a lot" objection directly - shows cost-per-hour dropping the moment they see the $28 refill.
   - **Urgency:** evergreen onboarding offer; framed as "lock in your scent" to nudge now.
   - **Margin:** discount lands on the low-COGS refill, not the vessel, and it converts a one-time buyer into a recurring refiller - LTV, not a loss.

3. **The Bloomwick List - early access to seasonal drops + 10% first order**
   - **Mechanic:** VIP/early-access - email/SMS subscribers get the next drop 24h early plus a welcome code.
   - **Angle:** status + belonging; this audience likes being the one who found it first and curates their shelf on purpose.
   - **Urgency:** the 24h head start is the scarcity; welcome code expires in 7 days.
   - **Margin:** first-order margin is deliberately spent to build an owned list you can drop to for free forever.

4. **"One to keep, one to give" gift set - free ceramic vessel over $80**
   - **Mechanic:** gift-with-purchase - spend past a threshold set just above AOV and the reusable ceramic vessel is included.
   - **Angle:** reciprocity + the home-as-self-care identity; the vessel is the beautiful object they'd leave out, exactly the brand promise.
   - **Urgency:** "gifting-season vessels are limited" - capped units, not a date.
   - **Margin:** the vessel's COGS is small against an $80+ order, and it seeds future $28 refills; no discount on the candles themselves.

5. **Refill & refer - share your scent, you both get a free refill pod**
   - **Mechanic:** loyalty/referral - a customer shares their blend; friend's first order earns both a free refill pod.
   - **Angle:** social-proof + warm word-of-mouth; a scent recommendation from a friend beats any ad, and it deepens the refill ritual.
   - **Urgency:** evergreen, with a "double refill" reward spiking around the holidays.
   - **Margin:** the reward is a low-COGS pod that only pays out on a completed new-customer order - self-funding acquisition that also locks in the refill loop.

Notice the difference: the generic set gestures at `[category]` and `[threshold]` slots; the brief-grounded set names the vessel, the $28 refill, the "First Frost" drop, and bends two hooks (#2 price-anchoring, and the whole refill framing) squarely at the brand's real objection.

## Works well with

- **business-brief** (upstream) - produces the BRAND_BRIEF.md that turns this skill from Generic into Brief-grounded. If a project has none, offer to run it first.
- **campaign-concept** (downstream) - takes these hooks as raw material and builds full ad concepts (format, big idea, visual direction, copy) around the strongest ones. Emit JSON when the user is heading there.
- **higgsfield-prompt-combiner** (downstream) - turns a chosen concept (built from one of these hooks) into an actual image/video generation with the right model, budget tier, and product references.

Pipeline shape: `business-brief → hook-generator → campaign-concept → higgsfield-prompt-combiner`.
