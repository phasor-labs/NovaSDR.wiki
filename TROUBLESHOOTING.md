# Troubleshooting

## Fast checks

> [!TIP]
> Use the probe tool to confirm the server is actually streaming:
>
> ```bash
> cargo build -p novasdr-server
> ./target/debug/ws_probe ws://127.0.0.1:9002/audio
> ./target/debug/ws_probe ws://127.0.0.1:9002/waterfall
> ```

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

<details>
<summary><strong>Symptoms and likely causes</strong></summary>

| Symptom | Likely cause | Where to look |
|---|---|---|
| `/waterfall` works, `/audio` connects but no sound | wrong modulation/window, muted, decoder issue | browser console, [Audio](AUDIO), [Protocol](PROTOCOL) |
| WebSocket closes immediately | proxy missing upgrade headers | [Operations](OPERATIONS) |
| S-meter updates but audio does not | audio commands not applied or rejected | browser console, server logs with `--debug` |
| High latency / stutter | slow client, CPU bound | [Operations](OPERATIONS) |

</details>

## High CPU

Reduce:

- `input.fft_size` (first)
- then `input.sps`

> [!NOTE]
> NovaSDR prioritizes real-time behavior: slow clients drop frames instead of buffering unbounded memory.
