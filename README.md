# X AA Draw

A tiny touch-first Unicode Braille AA editor tuned for X/Twitter timeline layout.

## Current behavior

- Draw/erase directly with pointer or finger.
- Converts a 2×4 dot cell to one Unicode Braille character.
- Uses X timeline body typography as the preview baseline: 15px font / 20px line-height.
- The drawing canvas uses the same measured Braille glyph advance and line-height ratio as the preview, so drawn proportions better match the final post.
- Calculates Braille columns from the actual rendered glyph advance instead of assuming a fixed-width font.
- Uses a conservative fixed 360px X timeline width so AA is less likely to wrap on narrower mobile screens.
- Standard/Premium length modes: 280 / 25,000.
- Shows an X-style live post preview with reply, repost, like and share actions.
- Persists drawing and length mode in localStorage.
- iOS-oriented interaction: double-tap zoom is suppressed while two-finger pinch zoom remains available; drawing is locked for the full pinch gesture.
- Copies only the generated AA text.
- New users start with a centered `large bold HELLO` sample on the 6-row canvas.

- Draw and Erase have independent persisted 1–6 brush-size sliders; drawing tools are on the first row and Undo/Reset are on the second row.
- Undo/Redo are disabled when their history is unavailable; Reset asks for confirmation.
- Canvas row count can be entered directly or changed with +/- controls.
- Premium/Standard mode is switched from the preview area and updates the preview state/counter.
- Multi-touch pinch/zoom locks drawing until every touch in the gesture has ended.

## Run

```bash
python3 -m http.server 8787 --bind 127.0.0.1
```

No third-party runtime dependencies are required.

## Touch / selection behavior

- Canvas corners are square so edge cells are never clipped.
- One finger draws; when a second touch joins, the in-progress stroke is rolled back and the browser handles pinch zoom.
- Draw and Erase are explicit modes.
- X preview body text remains selectable/copyable while editor chrome stays non-selectable.

## Analytics

`analytics-config.js` contains the analytics project IDs. Both integrations stay completely inactive while their IDs are blank.

```js
window.XAAD_ANALYTICS = Object.freeze({
  gaMeasurementId: 'G-XXXXXXXXXX',
  clarityProjectId: 'xxxxxxxxxx'
});
```

The canvas and generated AA preview text are explicitly masked from Microsoft Clarity using `data-clarity-mask="true"`. The privacy policy is available at `/privacy.html`.
