# Higgsfield Model Catalog & Parameter Reference

Lookup table for the `higgsfield-prompt-combiner` skill. Credits are **per generation**. `Reference role` is the value used in each `medias[].role` when attaching product images.

## Model table

| id | kind | credits | reference role | best for | notes |
|---|---|---|---|---|---|
| `marketing_studio_image` | image | 2 | `image` | Finished product ads with text/badges/layout | Best text + badge rendering; up to 4K. Default for text/badge/price-heavy creatives. |
| `nano_banana_pro` | image | 2 | `image` | Ultimate quality, text & diagrams, photoreal | Google. 1k/2k/4k. Auto-routes to `nano_banana_2` when references are attached. |
| `nano_banana_2` | image | 1.5 | `image` | Photoreal scenes & lifestyle, strong reference fidelity | Fast, 4K, great image-to-image. Standard-tier workhorse with product refs. |
| `nano_banana_2_lite` | image | 1 | `image_references` | Budget / drafts that still honour product refs | Cheapest; good fidelity for the price. |
| `flux_2` | image | 1 | `image_references` | Complex briefs needing exact prompt adherence | pro / flex / max variants. |
| `seedream_v4_5` | image | 1 | `image_references` | Hi-res detail, macro / texture | Up to ~6K, precise edits. |
| `recraft_v4_1` | image | 1.25 | NONE | Flat layouts, grids, vector / mockups, exact brand palettes | Takes NO reference images - never use when a specific product must appear. |
| `marketing_studio_video` | video | 75 | `image` | 12 - 15s TikTok/Reels product ad with audio | UGC / unboxing / tutorial presets. Premium - use once the static concept is proven. |

## Budget → tier → model mapping

| Budget (low → expensive) | Price tier | Primary model(s) | Resolution | Retries |
|---|---|---|---|---|
| low / budget | low | `nano_banana_2_lite` or `flux_2` | 1k | none |
| mid / standard | standard | `nano_banana_2`, `flux_2`, or `seedream_v4_5` | 1k | none |
| high / premium | premium | `marketing_studio_image` or `nano_banana_pro` (or `seedream_v4_5` at high res) | 2k | retry weak results |
| video | - | `marketing_studio_video` | - | - |

### Overrides (apply regardless of budget)

- **Text / badge / price-heavy creative** → lean `marketing_studio_image` or `nano_banana_pro`; they render on-image text, badges and layout best.
- **A specific product must appear faithfully** → you MUST pick a reference-capable model (never `recraft_v4_1`) and attach the product image.

## Reference-image role rules

When product photos are provided, attach confirmed `media_id`s in the `medias` array using the chosen model's role:

- Role **`image`**: `marketing_studio_image`, `nano_banana_pro`, `nano_banana_2`, `marketing_studio_video`.
- Role **`image_references`**: `nano_banana_2_lite`, `flux_2`, `seedream_v4_5`.
- Role **NONE** (no references accepted): `recraft_v4_1`.

Workflow to obtain a `media_id`:
1. `mcp__higgsfield__media_import_url` with the image URL → keep the returned `media_id`.
2. If import fails (e.g. 403 from a product CDN): `mcp__higgsfield__media_upload` → `curl` PUT the bytes to the presigned URL → `mcp__higgsfield__media_confirm` → `media_id`.
3. Pass `media_ids` in `medias` with the correct role. **Never pass a raw `https` URL in `medias` - only confirmed `media_id`s.**
4. Product fidelity is the top evaluation criterion - a gorgeous shot of the wrong product is a failure.

## Quality → resolution

| Quality | Resolution |
|---|---|
| standard | 1k |
| high | 2k |
| ultra | 4k |

4K is available only on `marketing_studio_image`, `nano_banana_pro`, and `nano_banana_2`.

## Aspect-ratio guidance

| Ratio | Use for |
|---|---|
| 1:1 | Feed square |
| 4:5 | Feed portrait - **default for most ads** |
| 9:16 | Stories / Reels / TikTok |
| 16:9 | Landscape |
| 21:9 | Wide banner |

## Localization

On-image text must be in the market's language; any price uses the market's currency and local formatting (e.g. `1 299 kr`, `€49`, `£39`).
