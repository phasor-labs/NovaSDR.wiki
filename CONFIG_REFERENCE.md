# Configuration Reference

This document enumerates the configuration keys consumed by the Rust backend.

## `[server]`

| Key | Type | Default | Notes |
|---|---:|---:|---|
| `port` | int | `9002` | Listen port |
| `host` | string | `"0.0.0.0"` | Bind address |
| `html_root` | string | `"html/"` | Static UI directory (e.g. `frontend/dist/`) |
| `otherusers` | int | `1` | Enables â€œother usersâ€ overlays (`/events` `signal_changes`) |
| `threads` | int | `1` | Currently reserved (Tokio runtime handles concurrency) |

## `[websdr]`

| Key | Type | Default | Notes |
|---|---:|---:|---|
| `register_online` | bool | `false` | Enables periodic registration updates to `register_url` |
| `register_url` | string | `"https://sdr-list.xyz/api/update_websdr"` | Registration endpoint |
| `name` | string | `"NovaSDR"` | Used by `/server-info.json` |
| `antenna` | string | `""` | Informational |
| `grid_locator` | string | `"-"` | Used by UI and settings |
| `hostname` | string | `""` | Informational |
| `operator` | string | `""` | Used by `/server-info.json` |
| `email` | string | `""` | Used by `/server-info.json` |
| `callsign_lookup_url` | string | `"https://www.qrz.com/db/"` | UI link |
| `chat_enabled` | bool | `true` | Enables chat in UI |

## `[limits]`

Enforced at WebSocket connection time. When the limit is reached, new connections are rejected with HTTP `429`.

| Key | Type | Default |
|---|---:|---:|
| `audio` | int | `1000` |
| `waterfall` | int | `1000` |
| `events` | int | `1000` |

## `[input]`

| Key | Type | Required | Notes |
|---|---:|---:|---|
| `sps` | int | yes | Input sample rate (samples/sec) |
| `frequency` | int | yes | Center frequency (Hz) |
| `signal` | `"iq"` \| `"real"` | yes | Determines FFT layout |
| `fft_size` | int | no | Must be power-of-two for the FFT engine |
| `brightness_offset` | int | no | Waterfall visual offset |
| `audio_sps` | int | no | Target audio rate; used to derive `audio_max_fft_size` |
| `waterfall_size` | int | no | Target waterfall width at client; drives downsample level selection |
| `waterfall_compression` | `"zstd"` | no | Only `zstd` supported |
| `audio_compression` | `"flac"` | no | Only `flac` supported |
| `accelerator` | `"none"` \| `"clfft"` | no | `clfft` is optional and requires building with `--features clfft` + a working OpenCL + clFFT install |
| `smeter_offset` | int | no | UI-only offset |

### `[input.driver]`

| Key | Type | Required | Notes |
|---|---:|---:|---|
| `name` | string | yes | `"stdin"` or `"rtl_tcp"` |
| `format` | string | yes | `u8`, `s8`, `u16`, `s16`, `cs16`, `f32`, `cf32`, `f64` |

When `input.driver.name = "rtl_tcp"`:

- `input.signal` must be `"iq"`
- `input.driver.format` must be `"u8"`

### `[input.rtl_tcp]`

Used when `input.driver.name = "rtl_tcp"`.

| Key | Type | Default | Notes |
|---|---:|---:|---|
| `host` | string | `"127.0.0.1"` | `rtl_tcp` hostname/IP |
| `port` | int | `1234` | `rtl_tcp` port |
| `apply_settings` | bool | `true` | If true, sends sample rate + frequency (and any optional knobs below) to the server |
| `gain_tenths_db` | int | unset | If set, forces manual gain mode and sends gain in 0.1 dB units (e.g. `480` = 48.0 dB) |
| `ppm` | int | unset | Sends PPM correction (can be negative) |
| `agc` | bool | unset | Enables/disables tuner AGC |
| `bias_tee` | bool | unset | Enables/disables bias tee (if supported by the device/server build) |

### `[input.defaults]`

| Key | Type | Required | Notes |
|---|---:|---:|---|
| `frequency` | int | no | `-1` means â€œcenterâ€ |
| `modulation` | string | no | `USB`, `LSB`, `AM`, `SAM`, `FM`, `WBFM` |

The backend clamps the derived default `(l,r)` audio window to `audio_max_fft_size` so `/audio` always starts.
