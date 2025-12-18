# Configuration

NovaSDR reads a single TOML file (default: `config.toml`).

The Rust backend supports:
- `input.waterfall_compression = "zstd"`
- `input.audio_compression = "flac"`
- `input.accelerator = "none"`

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
