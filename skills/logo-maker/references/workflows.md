# Monipix AI Logo Maker — Specialized Workflows

## 1. Startup Multi-Concept Exploration (Quote-First → Batch Create)

Use when a founder wants to compare 2–4 visual directions for a new brand before committing to one mark.

1. **Clarify the brief**: Capture exact `brand_name` spelling, optional `tagline`, `industry`, `style` (`minimal_icon`, `wordmark`, `emblem`, `mascot`, or `geometric`), `palette`, and `background`.
2. **Quote when requested**: Call `quote_logo` with `model: "gpt-image-2"` and `count: 2`–`4` (only `gpt-image-2` supports multi-concept batches up to 4). Do not call `create_logo` if the user asked for a quote only.
3. **Generate & poll cleanly**: Once asked to generate, call `create_logo` (optionally passing `quote_id`), then respect `nextAction` and `pollAfterSeconds` when calling `get_logo_status` until `nextAction` is `present_output` or `retry_new_request`.

## 2. Draft-First → Flagship-Final Workflow

Use when the user wants to test icon silhouettes or typography cheaply before spending credits on flagship renders.

1. **Low-credit draft (2 credits)**: Use `model: "seedream-5-5"` (`resolution: "1K"`, `count: 1`) or `gpt-image-2` (`quality: "low"`, `count: 1`) to validate silhouette, spelling, and color contrast.
2. **Refine direction**: Adjust `style`, `palette`, `background`, and `additional_directions` based on the draft output.
3. **Flagship final**: Render the approved direction with `gpt-image-2` (`quality: "high"`), `nano-banana-pro`, or `nano-banana-2-1` only after the user asks to generate it.

## 3. Transparent-Ready Asset Presentation

Use when the user plans to place the logo on websites, slides, dark headers, or favicons.

1. **Isolate cleanly**: Set `background: "transparent_style"` so the logo is rendered centered on a pure seamless white canvas with crisp hard edges and zero drop shadows, ready for clean background cutout or favicon conversion.
2. **Post-generation review**: Remind the user to double-check exact brand-name spelling and letterforms before publishing.
