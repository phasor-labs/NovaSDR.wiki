# Configuration

NovaSDR reads a single TOML file (default: `config.toml`).

The Rust backend supports:
- `input.waterfall_compression = "zstd"`
- `input.audio_compression = "flac"`
- `input.accelerator = "none"`

## Online listing registration

NovaSDR can periodically publish basic server information to an SDR list service.

Configuration:

- `websdr.register_online = true`
- `websdr.register_url = "https://sdr-list.xyz/api/update_websdr"` (default)

The registration payload includes server name, antenna, grid locator, hostname, port, user count, bandwidth and center frequency.

## Minimal working config

```toml
[server]
host = "0.0.0.0"
port = 9002
html_root = "frontend/dist/"

[websdr]
name = "NovaSDR"
operator = "operator"
email = "operator@example.com"
grid_locator = "-"
chat_enabled = true

[limits]
audio = 1000
waterfall = 1000
events = 1000

[input]
sps = 2048000
frequency = 100900000
signal = "iq"
fft_size = 131072
audio_sps = 12000
waterfall_size = 1024
waterfall_compression = "zstd"
audio_compression = "flac"
accelerator = "none"
smeter_offset = 0

[input.driver]
name = "stdin"
format = "u8"

[input.defaults]
frequency = -1
modulation = "USB"
```

> [!NOTE]
> `server.html_root` must point to the built frontend output directory (typically `frontend/dist/`).

## Important derived values

Some runtime values are derived from the configuration:

- `fft_result_size`:
  - `signal = "iq"` â†’ `fft_size`
  - `signal = "real"` â†’ `fft_size/2`
- `basefreq`:
  - `signal = "iq"` â†’ `input.frequency - input.sps/2`
  - `signal = "real"` â†’ `input.frequency`
- `audio_max_fft_size`:
  - `ceil(audio_sps * fft_size / sps / 4) * 4`

The server clamps the default audio window (`input.defaults`) to fit into `audio_max_fft_size` so audio always starts.

## Input sample formats

`input.driver.format` defines how input bytes are converted to `f32`:

- `u8`, `s8`
- `u16`, `s16`
- `f32`, `f64`
- `cs16`, `cf32` (interleaved IQ, re/im pairs)

Match this to whatever tool you pipe into NovaSDR.

## Input sources

NovaSDR supports multiple sample sources. Select the source via `input.driver.name`.

### `stdin`

This is the default mode and expects raw sample bytes on standard input.

Example:

- `rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./target/release/novasdr-server -c config.toml`

### `rtl_tcp`

Connects to an `rtl_tcp` server and reads 8-bit unsigned IQ (`u8`) samples over TCP.

Requirements:

- `input.signal = "iq"`
- `input.driver.format = "u8"`
- `input.driver.name = "rtl_tcp"`

Example snippet:

```toml
[input.driver]
name = "rtl_tcp"
format = "u8"

[input.rtl_tcp]
host = "127.0.0.1"
port = 1234
apply_settings = true
```

When `input.rtl_tcp.apply_settings = true`, NovaSDR configures the remote server using:

- `input.sps` (sample rate)
- `input.frequency` (center frequency)

<details>
<summary><strong>Choosing a sensible FFT size</strong></summary>

The FFT size determines frequency resolution and processing load. At high sample rates, the FFT must complete before the next frame arrives.

**Processing time budget:**

```
time_per_frame = (fft_size / 2) / sample_rate
```

**Guidelines:**

- **Target frame rate:** 20â€“60 fps is a good practical range
- **Frequency resolution:** `sample_rate / fft_size` Hz per bin
- **Processing headroom:** Larger FFT needs more time; ensure frame budget is adequate

**Recommended FFT sizes:**

| Sample Rate | Recommended `fft_size` | Typical frame rate | Frequency resolution |
|-------------|------------------------|------------|---------------------|
| 0-3 MHz     | 131,072               | 20-45 fps  | 15-23 Hz/bin        |
| 3-10 MHz    | 131,072 - 262,144     | 20-75 fps  | 11-76 Hz/bin        |
| 10-30 MHz   | 524,288 - 1,048,576   | 20-60 fps  | 10-57 Hz/bin        |
| 30-100 MHz  | 524,288 - 1,048,576   | 25-95 fps  | 29-190 Hz/bin       |

**Example calculations (20 MSPS):**

- With `fft_size = 524288`:
  - Frame rate â‰ˆ \(20,000,000 / (524,288 / 2)\) â‰ˆ 76 fps
  - Time budget â‰ˆ 13 ms per frame
- With `fft_size = 1048576`:
  - Frame rate â‰ˆ \(20,000,000 / (1,048,576 / 2)\) â‰ˆ 38 fps
  - Time budget â‰ˆ 26 ms per frame

In practice, for 10â€“30 MSPS, `fft_size` in the **500kâ€“1M** range is a common sweet spot. For example, an Intel HD 530-class machine can run this range with headroom (observed ~60% utilization in typical configurations).

**Performance tips:**

1. Start with a larger FFT at high sample rates (10â€“30 MSPS: 500kâ€“1M), then adjust based on CPU/GPU load.
2. Use `accelerator = "clfft"` (GPU) for high sample rates (requires `--features clfft`).
3. Monitor logs for `waterfall frame skip` to see how much work is being throttled under load.
4. See [TROUBLESHOOTING.md](TROUBLESHOOTING) for tuning guidance.

If you are unsure, start with `131072` at `sps` up to 3 MSPS, then tune based on CPU usage and logs.

</details>
