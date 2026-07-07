---
name: higgsfield-prompt-combiner
description: Use when the user wants a Higgsfield prompt, a "higgsfield prompt", an "image (or video) generation prompt", a "model recommendation", or asks to "make a prompt to generate this creative" / "turn this campaign concept into a Higgsfield prompt". Combines a campaign or visual_direction (plus an optional hook/offer to render on-image and optional product reference image(s) as URL or local path) into ONE correctly-formatted Higgsfield generation prompt AND recommends the best Higgsfield model + parameters, scaled to a budget from low (cheap) to expensive (premium).
---

# Higgsfield Prompt Combiner

Turn a campaign idea into a single, ready-to-generate Higgsfield prompt plus a precise model + parameter recommendation. You take a creative description (ideally a `visual_direction` from the campaign-concept skill), an optional hook/offer to render on the image, optional product reference photos, and a budget on a low→expensive scale - and you fuse them into one block the user can paste straight into Higgsfield.

This skill is part of the marketing-creative pipeline:

    business-brief  →  hook-generator  →  campaign-concept  →  higgsfield-prompt-combiner

## Purpose & when to use

Use this skill when someone has a creative concept and needs the concrete generation prompt + model to actually make the image or video. Typical triggers: "make a Higgsfield prompt for this", "which Higgsfield model should I use", "turn this visual direction into an image prompt", "generate this ad - I have a budget of X", "here's the product photo, build me a prompt that uses it".

**Producing the prompt is pure Claude** - this skill's core output (the prompt string + model + parameters) requires no tools and no application code. **Actually running it needs the Higgsfield MCP** (`mcp__higgsfield__generate_image` / `generate_video`, plus the media tools for references) or another image model. Deliver the prompt block first; offer to run it if the MCP is available.

## Inputs

- **Campaign / creative description** - free text, or a full `visual_direction` object from campaign-concept (composition, framing, colours, typography treatment, badge/overlay placement). The richer this is, the better the prompt.
- **Optional hook / offer** - a title + mechanic from hook-generator (e.g. "Start of summer - 50% off"). Its `title` becomes the on-image headline; the mechanic/urgency device informs any sub-line or badge.
- **Optional product reference image(s)** - URL(s) or local file path(s). When present, the real product must appear in the render, not a lookalike.
- **Budget** - on a low→expensive scale (low / budget, mid / standard, high / premium, or video). Drives price tier, model, resolution, and retry policy.
- **Optional aspect ratio** - else default by placement (see below).
- **Optional quality** - standard / high / ultra → 1k / 2k / 4k.
- **Optional market / language** - sets the language of on-image text and the currency + formatting of any price.

## Process

### 1. Choose media type & aspect ratio
Default to **image**. Use **video** only if the user asks for video/Reel/TikTok/motion. Aspect ratio defaults to **4:5** (feed portrait, the default for most ads); guide by placement:
- 1:1 feed square · 4:5 feed portrait (default) · 9:16 stories/reels · 16:9 landscape · 21:9 wide banner.

### 2. Map budget → tier → model (+ one fallback)
Pick a primary model and one fallback from the budget mapping:
- **low / budget** → `nano_banana_2_lite` or `flux_2`, 1k, no retries.
- **mid / standard** → `nano_banana_2`, `flux_2`, or `seedream_v4_5`, 1k.
- **high / premium** → `marketing_studio_image` or `nano_banana_pro` (or `seedream_v4_5` at high res), 2k, retry weak results.
- **video** → `marketing_studio_video`.

**OVERRIDES:**
- If the creative is **text/badge/price-heavy**, lean `marketing_studio_image` or `nano_banana_pro` regardless of budget - they render text and badges best.
- If a **specific product must appear faithfully**, you MUST pick a **reference-capable** model (never `recraft_v4_1`) and attach the product image. `recraft_v4_1` takes NO reference images - only use it for flat vector/grid/mockup layouts with exact brand palettes and no product photo.

See `references/model-catalog.md` for the full table, credits, and the reference role each model accepts.

### 3. If references are provided - the reference-image workflow
So the *real* product appears (not a lookalike):
1. Try `mcp__higgsfield__media_import_url` with the image URL; keep the returned `media_id`.
2. If import fails (e.g. 403 from a product CDN), upload the local file: `mcp__higgsfield__media_upload` → PUT the bytes to the presigned URL with `curl` → `mcp__higgsfield__media_confirm` to get a `media_id`.
3. Pass `media_ids` in the generate call's `medias` array using the **chosen model's role** (`image` OR `image_references` per the catalog). NEVER pass a raw `https` URL in `medias` - only confirmed `media_id`s.
4. **Product fidelity is the top evaluation criterion:** a gorgeous shot of the WRONG product is a failure.

### 4. Localize
On-image text must be in the market's language. Any price uses the market's currency and local formatting (e.g. `1 299 kr`, `€49`, `£39`).

### 5. Map quality → resolution
standard = 1k · high = 2k · ultra = 4k. (4k only on `marketing_studio_image`, `nano_banana_pro`, `nano_banana_2`.)

### 6. Write the generation prompt
One vivid paragraph that faithfully executes the visual direction: composition, framing, lighting, colour palette, the **EXACT on-image text and its placement**, and any badge/overlay. Make it a strong single shot - specific and varied, not generic. When a reference is attached, describe the scene around the product but keep the product itself faithful ("the exact product shown in the reference image"). Spell out on-image copy in quotes so the model renders it verbatim.

## Output format

Return this compact, paste-ready block as the centrepiece:

```
Model: <id>  (fallback: <id>)   ·  credits ~<n>
Aspect: <ratio>   Resolution: <1k|2k|4k>
medias: [{ role: <image|image_references|none>, value: <media_id from your uploaded refs> }]   (or "none")
Prompt: "<the full ready-to-paste generation prompt>"
Rationale: <2-3 lines: why this model, tier, and any fidelity/text considerations>
```

## Worked examples

### (a) LOW budget · no reference · simple lifestyle image
Input: "Cosy autumn lifestyle shot for a Scandinavian throw blanket, warm and inviting, no text." Budget: low. Market: default.

```
Model: nano_banana_2_lite  (fallback: flux_2)   ·  credits ~1
Aspect: 4:5   Resolution: 1k
medias: none
Prompt: "A soft wool throw blanket in oatmeal cream draped over the arm of a pale linen sofa beside a sunlit window, morning autumn light raking across the weave to reveal texture, a ceramic mug and a single dried eucalyptus stem just out of focus in the background, muted warm palette of cream, sand and soft grey, shot at eye level with a shallow depth of field and generous negative space on the left, calm editorial lifestyle photography, no text."
Rationale: Cheapest model that still renders photoreal lifestyle well; no product fidelity requirement and no on-image text, so lite tier is enough at 1k. Fallback flux_2 if adherence to the composition needs tightening.
```

### (b) STANDARD budget · WITH a product reference image · role handling
Input: visual_direction for a specific ceramic carafe on a stone kitchen counter. Product photo provided at a URL. Budget: standard.

First, handle the reference: `media_import_url(url)` → `media_id` (if 403, `media_upload` → `curl` PUT → `media_confirm`). Chosen model `nano_banana_2` uses role **image**.

```
Model: nano_banana_2  (fallback: seedream_v4_5)   ·  credits ~1.5
Aspect: 4:5   Resolution: 1k
medias: [{ role: image, value: med_abc123 }]
Prompt: "The exact ceramic carafe shown in the reference image, placed on a honed grey stone kitchen counter in soft diffused daylight from a side window, a sprig of fresh herbs and a folded linen cloth arranged nearby, background gently blurred to a warm neutral kitchen, natural realistic shadows anchoring the carafe to the surface, faithful matte glaze and proportions from the reference, three-quarter angle at counter height, clean negative space upper right, premium product lifestyle photography, no text."
Rationale: nano_banana_2 is the standard-tier choice with strong reference fidelity and great image-to-image, so the real carafe appears rather than a lookalike. Role is "image" for this model; seedream_v4_5 is the fallback for extra macro/texture detail.
```

### (c) PREMIUM budget · text + badge-heavy promo
Input: hook "Start of summer - 50% off" + visual_direction for a bold discount hero. Budget: premium. Market: Sweden (Swedish, SEK).

```
Model: marketing_studio_image  (fallback: nano_banana_pro)   ·  credits ~2
Aspect: 4:5   Resolution: 2k
medias: none
Prompt: "A bright, high-contrast summer promo hero: a single hero product centred on a sunlit coral-and-cream gradient backdrop with crisp studio lighting, bold clean sans-serif headline 'SOMMARSTART' across the top third and a large circular sale badge in the lower right reading '-50%', a slim sub-line beneath the headline reading 'Halva priset - endast denna vecka', generous negative space around the product, confident editorial layout with a single coral accent colour, sharp legible typography, balanced margins, premium retail advertising poster."
Rationale: Text- and badge-heavy, so marketing_studio_image is used regardless of budget - it renders on-image copy, badges and layout best; 2k with retry on weak results for the premium tier. Copy localized to Swedish; nano_banana_pro is the fallback for equally strong text rendering.
```

## Style discipline

- One clear focal subject. One accent colour. Deliberate negative space.
- On-image type must be legible and spelled in quotes so it renders verbatim.
- No clutter, no fake logos or invented brand marks.
- When a product reference is attached, keep the product faithful - right shape, colour, material, proportions.

## Works well with

- Consumes **campaign-concept**'s `visual_direction` (composition, framing, colours, typography, badge/overlay placement) as the creative brief.
- Renders a **hook-generator** offer on-image: its `title` becomes the headline, its mechanic/urgency device informs the badge or sub-line.
- Grounds tone, palette and market/currency in the `BRAND_BRIEF.md` produced by the business-brief skill, when present.

## References

- `references/model-catalog.md` - the full Higgsfield model table (id, kind, credits, reference role, best for, notes), the budget→tier→model mapping, reference-role rules, quality→resolution, and aspect-ratio guidance.
