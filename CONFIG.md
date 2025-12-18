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
  - `signal = "iq"` → `fft_size`
  - `signal = "real"` → `fft_size/2`
- `basefreq`:
  - `signal = "iq"` → `input.frequency - input.sps/2`
  - `signal = "real"` → `input.frequency`
- `audio_max_fft_size`:
  - `ceil(audio_sps * fft_size / sps / 4) * 4`

The server clamps the default audio window (`input.defaults`) to fit into `audio_max_fft_size` so audio always starts.

## Input sample formats

`input.driver.format` defines how stdin bytes are converted to `f32`:

- `u8`, `s8`
- `u16`, `s16`
- `f32`, `f64`
- `cs16`, `cf32` (interleaved IQ, re/im pairs)

Match this to whatever tool you pipe into NovaSDR.

<details>
<summary><strong>Choosing a sensible FFT size</strong></summary>

- Larger `fft_size` increases frequency resolution but costs CPU and memory.
- Smaller `fft_size` reduces CPU but makes tuning and demodulation less selective.

If you are unsure, start with `131072` at `sps` up to a few MSPS, then tune based on CPU usage.

</details>
