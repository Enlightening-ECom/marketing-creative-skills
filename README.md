# marketing-creative-skills

Four composable Claude skills that turn a plain-English store description into a full creative stack: a brand brief, a set of offers and hooks, ad-campaign concepts, and ready-to-run Higgsfield image and video prompts. Each skill stands on its own, but together they form an end-to-end pipeline. You describe your store once, and by the end you have a scroll-stopping campaign concept plus the exact Higgsfield model, resolution, aspect ratio, and prompt text needed to render it.

The first three skills are pure Claude reasoning with no external services. The fourth produces a production-ready prompt and a model recommendation that you can hand to Higgsfield (via its MCP server or the Higgsfield app) to actually generate the asset.

## The pipeline

```
business-brief  ->  hook-generator  ->  campaign-concept  ->  higgsfield-prompt-combiner
```

- **business-brief** - reads whatever you know about a store and writes a tight `BRAND_BRIEF.md` (audience, positioning, tone, key objection).
- **hook-generator** - turns the brief into a set of distinct offers and hooks, each with a mechanic, a psychological angle, an urgency device, and a margin note.
- **campaign-concept** - turns a brief and a hook into concrete ad-campaign concepts with format, big idea, visual direction, copy, and KPI focus.
- **higgsfield-prompt-combiner** - turns a chosen concept into a final Higgsfield prompt plus the right model, resolution, and aspect ratio for your budget.

The `BRAND_BRIEF.md` produced by the first skill is the grounding file the other three optionally consume. Generate it once and every downstream skill gets sharper, but each skill also works from a short description if you skip ahead.

## The four skills

| Skill | What it does | Example trigger phrase |
| --- | --- | --- |
| `business-brief` | Synthesizes scattered store info into a compact `BRAND_BRIEF.md` (audience, positioning, tone, key objection). | "Write a brand brief for my ceramics shop." |
| `hook-generator` | Produces a set of offers and hooks, each with mechanic, angle, urgency device, and margin note. | "Give me five promo hooks for a spring sale." |
| `campaign-concept` | Generates ad-campaign concepts with format, big idea, art direction, copy, and KPI focus. | "Turn this hook into three ad concepts." |
| `higgsfield-prompt-combiner` | Combines a concept into a final Higgsfield prompt plus model, resolution, and aspect-ratio choice. | "Build the Higgsfield prompt for the noir concept, mid budget." |

## Installation

### Method A - Claude Code plugin marketplace

```
/plugin marketplace add CristianBabalauCSUM/marketing-creative-skills
/plugin install marketing-creative-skills@marketing-creative-skills
```

Then invoke a skill by name:

```
/marketing-creative-skills:business-brief
/marketing-creative-skills:hook-generator
/marketing-creative-skills:campaign-concept
/marketing-creative-skills:higgsfield-prompt-combiner
```

### Method B - manual (any Claude with skills support)

```
git clone https://github.com/CristianBabalauCSUM/marketing-creative-skills
cp -r marketing-creative-skills/skills/* ~/.claude/skills/
```

Then invoke a skill directly:

```
/business-brief
/hook-generator
/campaign-concept
/higgsfield-prompt-combiner
```

Or just describe the task in plain language and Claude auto-triggers the right skill by its description. You never have to remember the exact name.

## Usage: an end-to-end walkthrough

Here is the full pipeline for a sample store, a small-batch hot sauce brand called **Ember & Ash**.

### 1. business-brief

**You say:** "Write a brand brief. Ember & Ash sells small-batch fermented hot sauces, made in Austin from locally grown chilies, 12 to 15 dollars a bottle. Buyers are food nerds who cook at home."

**Claude produces `BRAND_BRIEF.md`:**

```
# Ember & Ash
Small-batch fermented hot sauces, made in Austin from locally grown chilies. Premium pantry pricing, 12-15 USD a bottle.
- **Audience:** Home cooks and food enthusiasts, 28-45, who read labels and care where ingredients come from.
- **Positioning:** The craft hot sauce for people who fermented their own sourdough. Depth of flavour, not just heat.
- **Tone:** Warm, confident, a little irreverent. Never gimmicky, never "extreme heat challenge" bro energy.
- **Key objection to overcome:** "Why pay 14 dollars when the grocery store has sauce for 4?" Answer: live fermentation, single-origin chilies, and a flavour you cannot get from a mass-market bottle.
Market: US · Default currency: USD · Product mix: 6 core sauces + seasonal drops
```

### 2. hook-generator

**You say:** "Give me three launch hooks for the fall seasonal drop."

**Claude produces (one object per hook, no two sharing a mechanic):**

```
[
  {
    "title": "The Reaper Harvest drop - 300 bottles only",
    "mechanic": "urgency/limited drop: a seasonal small-batch release capped at 300 numbered bottles",
    "angle": "scarcity plus craft credibility; food nerds want the bottle nobody else got",
    "urgency_device": "hard cap of 300 units, sells out every year",
    "margin_note": "full price, no discount; scarcity does the selling and protects margin"
  },
  {
    "title": "Build your shelf - any 3 sauces, free shipping",
    "mechanic": "free-shipping threshold at a 3-bottle basket",
    "angle": "encourages trial across the range; food enthusiasts love a flight",
    "urgency_device": "evergreen",
    "margin_note": "threshold lifts AOV above the shipping break-even; ship cost absorbed by larger basket"
  },
  {
    "title": "First bottle, 15% off your fermentation era",
    "mechanic": "first-purchase offer for new subscribers",
    "angle": "lowers trial risk against the 'why pay more' objection without training the base to wait for sales",
    "urgency_device": "code expires 72 hours after signup",
    "margin_note": "one-time, new-customer only; capped so it never touches repeat-buyer margin"
  }
]
```

### 3. campaign-concept

**You say:** "Turn the Reaper Harvest drop into an ad concept for a cold audience."

**Claude produces:**

```
{
  "title": "300 Bottles, Numbered by Hand",
  "format": "static",
  "hook": "Only 300 people get this sauce.",
  "big_idea": "Treat a hot sauce like a limited vinyl pressing. Lean on scarcity and craft: a single hand-numbered bottle, wax-dipped, shot like a collectible. The angle is status through scarcity for an audience that prides itself on finding things first.",
  "visual_direction": "Single bottle, dead-center, on warm charred-oak surface. Low-key side light, deep shadow, embers glowing out of focus behind it. Handwritten '№ 147 / 300' tag tied to the neck. Warm amber and ember-red palette. Serif wordmark top-left, small. Scarcity badge '300 ONLY' bottom-right in a hand-stamped ink style.",
  "copy": {
    "headline": "300 bottles. Then it's gone.",
    "primary_text": "The Reaper Harvest drop is back for fall. Live-fermented, single-origin, hand-numbered. It sold out in 4 days last year.",
    "cta": "Claim your bottle"
  },
  "production_notes": [
    "Hero product shot of one bottle with visible № tag",
    "Ember bokeh background plate",
    "Hand-stamp badge overlay asset"
  ],
  "why_it_works": "Premium 14 USD price point is justified by the collectible framing; scarcity converts a cold food-nerd audience that fears missing a limited release.",
  "kpi_focus": "CTR"
}
```

### 4. higgsfield-prompt-combiner

**You say:** "Build the Higgsfield prompt for that concept. Mid budget. I have a real product photo of the bottle."

**Claude produces a final prompt plus model choice:**

```
Model: nano_banana_2  (image, 1.5 cr, role: image)
Resolution: 1k (mid / standard budget)
Aspect ratio: 4:5 (feed portrait)
Reference: attach the real bottle photo as a confirmed media_id (role: image) so the actual product appears, not a lookalike.

Prompt:
"Editorial product photograph of a single small-batch hot sauce bottle, centered on a warm
charred-oak surface. Low-key cinematic side lighting, deep shadows, soft ember bokeh glowing
red-orange behind the bottle, out of focus. A small handwritten paper tag reading 'No 147 / 300'
tied to the bottle neck with twine. Warm amber and ember-red palette. Small hand-stamped ink badge
in the lower-right corner reading '300 ONLY'. Space at top-left for a serif wordmark. Premium,
collectible, moody. Photoreal, high detail on glass and wax seal."
```

Because a specific product must appear faithfully, the recommendation is a reference-capable model with the real bottle photo attached. If the creative were heavier on rendered text, badges, or an exact price overlay, the combiner would push you toward `marketing_studio_image` or `nano_banana_pro` regardless of budget, since those render text and badges best. To turn the proven static into a 12 to 15 second Reels ad, the combiner steps you up to `marketing_studio_video`.

## Requirements and notes

- **The first three skills are pure Claude.** `business-brief`, `hook-generator`, and `campaign-concept` need no API keys, no external services, and no network access. They run on any Claude with skills support.
- **`higgsfield-prompt-combiner` produces a prompt and a model choice with any Claude.** Deciding the model, resolution, aspect ratio, reference workflow, and prompt text is pure reasoning and requires nothing extra.
- **Actually generating the image or video requires access to Higgsfield.** Use the Higgsfield MCP server or the Higgsfield app to run the prompt the combiner hands you. This repo bundles no API keys and calls no paid service on its own.
- Every skill is self-contained instructions for Claude. No skill imports application code or depends on any server.

## Examples

These six images were produced by the pipeline (brief to concept to Higgsfield prompt) for a demo store, and are shown as illustrative output of what the last step feeds into.

![Shop-the-edit product grid layout](examples/01-shop-the-edit-grid.png)
*01 - "Shop the Edit" grid: a multi-product flat layout, the kind of concept that routes to a grid-friendly model.*

![Noir spotlight hero product shot](examples/02-noir-spotlight-hero.png)
*02 - Noir spotlight hero: single product, dramatic low-key light, a cold-audience scroll-stopper.*

![Luxe velvet gift box presentation](examples/03-luxe-velvet-box.png)
*03 - Luxe velvet box: a gift-with-purchase or premium-positioning concept rendered as a hero.*

![Big price drop promotional creative](examples/04-big-price-drop.png)
*04 - Big price drop: a text-and-badge-heavy promo, the case where the combiner leans on the best text-rendering model.*

![Receipt-style social proof creative](examples/05-receipt-proof.png)
*05 - Receipt proof: a trust and social-proof angle built around a familiar visual metaphor.*

![Editorial worn-product lifestyle shot](examples/06-editorial-worn-shot.png)
*06 - Editorial worn shot: a lifestyle, in-use framing for a retargeting or identity angle.*

## How the skills are designed

The output quality comes from strict contracts, not vibes:

- **Rigorous, JSON-style output contracts.** Every hook is one object with `title`, `mechanic`, `angle`, `urgency_device`, and `margin_note`. Every campaign concept names its `format`, `big_idea`, `visual_direction`, `copy`, `production_notes`, `why_it_works`, and `kpi_focus`. The shape is fixed, so the output is usable, not prose.
- **Anti-lazy rules.** Concepts may not fall back on empty phrases like "showcase products beautifully" or generic "clean and elegant". A diversity mandate forces variety across format, psychological angle, and funnel stage within a set, and a specificity contract requires naming the composition, the exact on-screen copy, and how the first 1.5 seconds earns attention.
- **Margin discipline on offers.** No hook is ever a bare discount. Each carries a reason-why, an urgency device, or an angle that protects margin, and no two hooks in a set share a mechanic.
- **Budget-to-model mapping.** The combiner maps low, mid, and high budgets to specific Higgsfield models, resolutions, and retry behavior, with overrides for text-heavy creative and a mandatory reference-image workflow whenever a specific real product must appear faithfully.

## License

MIT. See [LICENSE](LICENSE).
