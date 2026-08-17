---
name: photo-silhouette-montage
description: "Transform source photos into a premium double-exposure silhouette montage: lower strip remains the original image, upper area is warm paper with a soft photo-filled animal/object mask. Use when the user asks to process images in the learned demo style, reuse the confirmed shapes/templates, apply butterfly, hummingbird, fish, deer-head, or jellyfish masks, or batch-process photos in an image folder with this reusable silhouette style."
---

# Photo Silhouette Montage

## Purpose

Create square editorial images in the learned demo style:

- Lower 30-35%: the original photo, preserved as a clean horizontal strip.
- Upper 65-70%: warm off-white paper, thin divider line, and one large photo-filled silhouette.
- Silhouette edges: soft watercolor feathering, translucent texture, premium quiet mood.
- No text, logos, watermark, hard frame, decorative blobs, or extra animals.

Use the bundled template references in `assets/templates/` whenever generating or editing with image tools.

## Required Shape Set

Reuse only these confirmed shapes unless the user explicitly adds a new one:

- `butterfly`: refined organic wings, especially good for lights, flowers, dusk, warm scenes.
- `hummingbird`: blurred/poetic bird form; head and eye must stay indistinct.
- `fish`: horizontal fish with clean forked tail, especially good for lakes, rivers, valleys, reflections.
- `deer_head`: deer head and neck only, with antlers merging into trees, branches, mountains, or clouds.
- `jellyfish`: translucent bell and faint long tentacles, especially good for clouds, sky, mist, underwater-feeling landscapes.

Do not use the wolf shape unless the user explicitly re-approves it.

For detailed prompt language and shape-specific constraints, read `references/shape-recipes.md`.

## Workflow

1. Inspect the source photos and choose a shape by visual affinity.
2. Use the matching template reference from `assets/templates/` plus, when available, a demo/reference image showing the overall layout.
3. Generate one image per source with a square composition.
4. Save outputs in a clear folder such as `processed/reusable_shapes_batch/`.
5. Make a contact sheet for visual QA when processing more than three images.
6. Review for shape readability, soft mask quality, clean lower strip, and absence of text/watermark.

## Shape Selection

- Forest, fog, mountains, snow, trees, cable cars: prefer `deer_head`.
- Lakes, rivers, waterfalls, mountain valleys, reflections: prefer `fish`.
- Sky, clouds, mist, pale layered mountains: prefer `jellyfish`.
- Lanterns, night lights, warm bokeh, flowers, delicate branches: prefer `butterfly`.
- Small airy subjects, flight, negative space, blossoms, sunset: use `hummingbird` only when a soft indistinct head is acceptable.

When uncertain, choose the shape that lets the source photo remain legible inside the silhouette without creating clutter.

## Generation Rules

Prompt for:

- Warm off-white paper background in the upper area.
- A thin, subtle horizontal divider line above the lower strip.
- The original source photo preserved in the lower strip without stylization.
- The same source photo filling the silhouette in the upper area.
- Soft watercolor mask edges and slight transparency.
- Quiet, high-end gallery-poster feel.

Avoid:

- Hard vector-cutout edges.
- Cartoon, logo, icon, sticker, or emblem styling.
- Over-sharp animal faces, especially hummingbird eyes and deer eyes.
- Messy fish tails or chaotic fin fragments.
- Overcrowded jellyfish tentacles.
- Any text, signature, watermark, border frame, or decorative background blobs.

## Template Assets

- `assets/templates/butterfly_premium.png`
- `assets/templates/hummingbird_blurred.png`
- `assets/templates/fish_tail_refined.png`
- `assets/templates/deer_head_premium.png`
- `assets/templates/jellyfish_premium.png`

Use absolute local paths to these assets when passing them to an image generation or editing tool.
