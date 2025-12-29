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
- If using stdin input, confirm the sample format matches `receivers[].input.driver.format`.
- Confirm the browser console has no decoder errors.

## Waterfall works, audio silent

Common causes:

- Default audio window too wide for the current `sps`/`fft_size` (the server clamps defaults, but custom ranges may be rejected).
- Sample format mismatch (e.g., `u8` vs `s16`).

<details>
<summary><strong>Symptoms and likely causes</strong></summary>

| Symptom | Likely cause | Where to look |
|---|---|---|
| `/waterfall` works, `/audio` connects but no sound | wrong modulation/window, muted, decoder issue | browser console, [Audio](\AUDIO), [Protocol](\PROTOCOL) |
| WebSocket closes immediately | proxy missing upgrade headers | [Operations](\OPERATIONS) |
| S-meter updates but audio does not | audio commands not applied or rejected | browser console, server logs with `--debug` |
| High latency / stutter | slow client, CPU bound | [Operations](\OPERATIONS) |

</details>

## High CPU

Reduce:

- `input.fft_size` (first)
- then `input.sps`

> [!NOTE]
> NovaSDR prioritizes real-time behavior: slow clients drop frames instead of buffering unbounded memory.

## Input underruns at high sample rates

**Symptoms:**
- Server logs show reader thread blocking warnings (if enabled)
- Audio/waterfall has gaps or stuttering
- Higher sample rates (20 MHz, 60 MHz) show more issues

**Root cause:**

At very high sample rates, the DSP loop cannot process FFTs fast enough to keep up with the incoming sample stream. This causes the input buffer to fill up and eventually overflow.

**Frame processing budget:**

Each FFT frame must be processed within a time window determined by:

```
time_per_frame = (fft_size / 2) / sample_rate
```

Examples:

| Sample Rate | FFT Size | Frame Rate | Processing Budget |
|-------------|----------|------------|-------------------|
| 2 MHz       | 131,072  | ~30 fps    | ~33 ms/frame     |
| 20 MHz      | 131,072  | ~305 fps   | ~3.3 ms/frame    |
| 20 MHz      | 1,048,576| ~38 fps    | ~26 ms/frame     |
| 60 MHz      | 131,072  | ~915 fps   | ~1.1 ms/frame    |
| 60 MHz      | 1,048,576| ~114 fps   | ~8.7 ms/frame    |

**Solutions:**

1. **Reduce `fft_size`** - Most effective solution
   - Use smaller FFT for higher sample rates
   - Rule of thumb: keep frame rate between 20-50 fps
   - Example: For 60 MHz, use `fft_size = 2097152` (2M) for ~28 fps

2. **Enable GPU acceleration** - Use `accelerator = "clfft"`
   - Requires building with `--features clfft`
   - Requires working OpenCL and clFFT installation
   - Can provide 2-10x speedup depending on hardware

3. **Increase server threads** - Limited benefit
   - Set `server.threads` higher (experimental)
   - Won't help if single FFT is too slow

**Recommended FFT sizes by sample rate:**

| Sample Rate | Recommended `fft_size` | Frame Rate | Notes |
|-------------|------------------------|------------|-------|
| 0-3 MHz     | 131,072               | 20-45 fps  | Default, good balance |
| 3-10 MHz    | 131,072 - 262,144     | 20-75 fps  | Consider GPU |
| 10-30 MHz   | 262,144 - 524,288     | 20-55 fps  | GPU recommended |
| 30-100 MHz  | 524,288 - 1,048,576   | 25-95 fps  | GPU strongly recommended |

**Code changes (v2024-12-24):**

Recent optimizations:
- Increased sample buffer pool depth from 16 to 128 buffers
- Improved waterfall frame skipping at high sample rates (targets 10 fps max)
- Better handling of transient processing delays

These changes provide more headroom but don't eliminate the need for appropriately sized FFTs.
