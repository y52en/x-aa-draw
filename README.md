# X AA Draw

A tiny touch-first Unicode Braille AA editor tuned for X/Twitter timeline layout.

## Current behavior

- Draw/erase directly with pointer or finger.
- Converts a 2×4 dot cell to one Unicode Braille character.
- Uses X timeline body typography as the preview baseline: 15px font / 20px line-height.
- Calculates the Braille columns from the actual rendered glyph advance in the browser instead of assuming a fixed-width font.
- Width presets: iPhone 390 / 393 / 430 and X Web 598.
- Shows an X-style live post preview and an X weighted-length counter for generated Braille content.
- Copies only the generated AA text.

## Run

```bash
python3 -m http.server 8787 --bind 127.0.0.1
```

No third-party runtime dependencies are required.
