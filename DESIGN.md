# AzurVerdeArt – design system

## Brand overview
AzurVerdeArt sells made-to-order fine art prints (canvas and framed) of original oil paintings and drawings by Croatian painter Ivana Barišić Tomšić, plus a small line of wearable art. Buyers are design-conscious adults in Croatia and Europe furnishing homes and kids' rooms, or buying a meaningful gift (prints 198–470 €). The site should feel like walking into a quiet gallery: calm, confident, warm.

## Design thesis
A white gallery wall where the paintings do all the talking – the frame is the interface.

## Colors (settings → color_palette)
| Name | Value | Token | Role |
|---|---|---|---|
| Paper | #FAF9F6 | background | Page background, text on dark |
| Ink | #1B2428 | foreground | Text, primary buttons |
| Azur | #2E5E73 | color1 | Accent: links, secondary emphasis (7:1 on Paper) |
| Verde mist | #ECEFEA | color2 | Quiet surfaces, sold-out badge |
| Line | #D7DCD9 | color3 | Borders, inputs |
Hero overlay: Ink at 65% opacity, gradient to top.

## Typography
- Display/headings: Lora 500 (`lora_n5`), fallback Georgia, serif. Tight line height, heading-tight tracking, sentence case.
- Body/UI: Poppins 400 (`poppins_n4`), subheading Poppins 500; fallback sans-serif. Body 16 px, loose line height.
- Scale: H1 88 / H2 48 / H3 32 / H4 24 / H5 14 uppercase (labels only) / H6 12.
- No italics, no all-caps headings. Brand print material uses the same pair (Lora + Poppins).

## Spacing and composition
- Page width: normal. Sections 64–96 px vertical padding; hero full-width, large height.
- Corner radius 0 everywhere (buttons, cards, inputs, badges, popovers) – gallery hard edges.
- No shadows. Product grids: 3 columns for canvases (big images), 4 for smaller items; 24 px column gap, 40 px row gap.

## Components
- Primary button: Ink fill, Paper text, square. Hero uses the custom inverse (Paper fill, Ink text).
- Secondary button: 1 px Ink outline, square.
- Product card: image (adapt ratio), title in body font, price below; hover = subtle zoom.
- Header/footer: Paper background, logo mark centered/left, minimal links.
- Inputs: 1 px Line border, square.

## Dos and don'ts
- Do let paintings fill space; one idea per section.
- Do lead with the artist before the shop grid.
- Don't add badges, eyebrows, decorative shapes or beige gradients.
- Don't put text on paintings without the Ink overlay.
- Don't mix more than Lora + Poppins.

## Motion
Quiet and slow: subtle image zoom on hover only, no carousels autoplaying, no parallax.
