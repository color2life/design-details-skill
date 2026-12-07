# Imagery and media

## Plan before sourcing
For each meaningful asset record its communication job, subject, source, placement, crop, aspect ratio, art direction and fallback. Choose one coherent photographic or illustrative language: lighting, palette, texture, perspective and treatment. Media must support the page direction, not compete with its signature move. A section may need no image.

## Source in order of suitability
- Prefer supplied brand assets and authentic product screenshots, photography or video. Inspect the actual asset and preserve identity.
- For missing product screens, use the agreed polished HTML sample workflow; label samples honestly. Never imply invented metrics or customers are real.
- For photography, use relevant licensed assets or intentional generated imagery if the available tools and brief permit. Verify usage rights, attribution and source; do not assume a public URL grants reuse.
- Generate with a specific art-direction brief (subject, setting, composition, light, crop, exclusions). Keep a consistent treatment across assets. Do not fabricate documentary evidence, endorsements or product capabilities.
- Use SVG for icons, diagrams, logos and deliberate vector illustration when appropriate, not as a substitute for unavailable photography. Reject arbitrary blobs, meaningless icons, floating badges, generic gradients and ornamental pseudo-product graphics.
- If no suitable asset can be obtained, choose a purposeful text/product-led composition or ask for material. Never invent an asset URL or silently ship a broken placeholder.

## Choosing an image source
When material texture, gestures or a specific setting carry the idea, source or generate the actual image during the study. Inspect it in the intended crop before approving the direction. Reserve CSS drawings for deliberate graphic illustration. Give a second photograph a different narrative job, such as showing the outcome of the action in the first. Keep sample UI and important copy in accessible HTML.

### Licensed photo search
When the brief allows free-licensed photos and none are supplied, find them yourself; do not skip them because no image tool exists.
- Search Openverse (no key): `curl -s 'https://api.openverse.org/v1/images/?q=<what you would see>&license_type=commercial,modification&page_size=20'`. Each result has `url`, `width`, `height`, `license`, `license_version`, `creator`, `foreign_landing_url`.
- Write queries as the picture you want (subject, setting, light): "smiling colleague welcoming new hire at desk, natural light", not "onboarding".
- Inspect candidates at their intended display size. Verify the licence and creator at the source. Record provenance and include any required attribution.
- For generated scenes, inspect hands, legible text, continuity across shots and accidental claims. Document their generated origin in the handoff. Use a product view if the available photos add atmosphere alone.

## Reference evidence
A reference screenshot is inspiration, not a reusable production asset. Inspect actual pixels before claiming visual fit. If a connector returns only metadata or URLs, attempt supported retrieval; if unavailable, disclose the limitation and do not claim inspection. Show references to the designer when supported.

## Build and validate
Use responsive crops with deliberate focal points, appropriate dimensions, modern compressed formats and stable aspect ratios. Prioritize the hero asset; lazy-load below-fold media where appropriate. Provide meaningful alt text for informative images and empty alt text for decorative images. Video needs a poster, appropriate controls, captions for meaningful speech and a reduced-motion alternative; avoid autoplay audio. Preserve contrast and legibility over media.

Check asset loading, crop, sharpness, consistency, contrast, accessibility and page weight at the widths in scope. Inspect the rendered page, not just source code. Record source/licence and any generated or sample status. If rendering or visual access is blocked, mark validation incomplete and request review before approval.
