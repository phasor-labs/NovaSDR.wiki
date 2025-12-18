# Troubleshooting

## No audio

Checklist:

- Confirm the `/audio` WebSocket receives the initial JSON settings.
- Confirm `input.defaults.modulation` and the resulting default `(l,r)` window are within `audio_max_fft_size`.
- Confirm stdin sample format matches `input.driver.format`.
- Confirm the browser console has no decoder errors.

## Waterfall works, audio silent

Common causes:

- Default audio window too wide for the current `sps`/`fft_size` (the server clamps defaults, but custom ranges may be rejected).
- Sample format mismatch (e.g., `u8` vs `s16`).

## High CPU

Reduce:

- `input.fft_size` (first)
- then `input.sps`

