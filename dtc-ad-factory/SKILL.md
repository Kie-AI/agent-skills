---
name: dtc-ad-factory
description: Batch-produce 9:16 TikTok & Meta Reels AI UGC video ads with label-locked product-in-hand first frames, 45-65+ authentic everyday spokespersons, multi-market lip-sync localization, and royalty-free BGM using a single Kie.ai API key.
---

# DTC & AI UGC Video Ad Factory Skill (Powered by Kie.ai)

Use this skill whenever the user asks to generate **TikTok / Meta Reels UGC ads**, **product-holding AI videos**, **Shopify creative variations**, **Arcads / HeyGen / Photoroom API alternatives**, or **multi-language localized ecommerce video ads**.

## Why This 4-Stage Pipeline Outperforms Single-Call Video Prompts

Directly prompting a text-to-video model with a supplement jar or skincare bottle warps packaging letters into illegible gibberish. This skill executes the proven 4-stage DTC production pipeline under a single `KIE_API_KEY`:

1. **Hook Matrix (`POST /anthropic/v1/messages` · `claude-sonnet-5-6`)**: Writes N distinct 3-second scroll-stopping hooks tailored to the buyer persona and target language (`en`, `de`, `fr`, `es`, `pl`).
2. **Label-Locked Product-in-Hand First Frame (`nano-banana-3`)**: Passes the real SKU photo into `input.image_input` to render an unedited smartphone still where an authentic everyday spokesperson holds the exact product with 100% legible typography.
3. **Natural UGC Voiceover (`google/gemini-3-8-flash-tts`)**: Generates conversational smartphone voiceover `.wav` tracks without robotic TTS cadence.
4. **9:16 Video & Lip-Sync + Optional BGM**:
   - `muse/video-2-0` (`$0.03/s` 720p): `@Image1 + @Audio1` handheld product B-roll or synced lip-sync performance;
   - `omnihuman-2-0` (`$0.07/s` 720p): High-expressiveness talking-avatar testimonial A-roll;
   - `happywan/video` (`$0.05–$0.10/s`): Dynamic commercial camera motion with `reference_image_urls`;
   - `ai-music-api/generate` (`V6`, `$0.06` for 2 tracks): Royalty-free commercial underscore safe for Meta & TikTok ad accounts.

## Quick Commands

1. **Inspect Payloads & Batch Cost Estimate (`--dry-run`, zero credits used)**:
   ```bash
   node --experimental-strip-types src/cli/generate-ad-pack.ts --dry-run --recipe nutra-gummies --hooks 5 --locales en,de --with-bgm
   ```
2. **Run Live Batch Generation**:
   ```bash
   KIE_API_KEY="$KIE_API_KEY" node --experimental-strip-types src/cli/generate-ad-pack.ts \
     --recipe pro-age-serum \
     --product-image "https://your-cdn.com/sku-front.png" \
     --engine omnihuman-2-0 \
     --hooks 5 \
     --with-bgm
   ```

## Guardrails for High-Converting Creatives

- **Avoid overused 22-year-old CGI influencer faces** for supplements, wellness, or skincare: cast relatable 40–65+ everyday homeowners in natural window daylight (`recipes.ts` -> `pro-age-serum` / `nutra-gummies`).
- **Keep fingers on bottle edges**: explicitly instruct `nano-banana-3` not to occlude front-panel typography.
- **Zero failed-task charges**: if an asynchronous task fails upstream on Kie.ai, reserved credits are automatically refunded.
