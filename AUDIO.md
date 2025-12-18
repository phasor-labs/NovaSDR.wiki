# Audio Pipeline

Audio is derived from slices of the FFT spectrum and streamed to browsers.

## Overview

```mermaid
flowchart LR
  A[Spectrum slice (Complex32)] --> B[Bin mapping to baseband]
  B --> C[IFFT → time domain]
  C --> D[Overlap-add (50 percent)]
  D --> E[DC removal]
  E --> F[AGC]
  F --> G[Quantize (i8)]
  G --> H[FLAC encode (8-bit)]
  H --> I[CBOR packet]
  I --> J[/audio WS binary]
```

## Modes

The server accepts demodulation changes from the frontend:

```json
{ "cmd": "demodulation", "demodulation": "USB" }
```

Supported mode strings:
- `USB`, `LSB`, `AM`, `FM`, `SAM` (SAM currently behaves like AM unless a PLL is implemented)

## Output format (frontend contract)

The frontend uses a persistent decoder instance and expects to receive chunks of a FLAC stream.

Each WebSocket binary frame is CBOR encoding of:

```text
{
  frame_num: u64,
  l: i32,
  m: f64,
  r: i32,
  pwr: f32,
  data: bytes (FLAC stream bytes)
}
```

See: `crates/novasdr-core/src/protocol.rs` (`AudioPacket`)

## 8-bit FLAC

For bandwidth and compatibility with the existing frontend decoder, the backend produces 8‑bit mono FLAC.

- DSP produces `f32` audio samples.
- Samples are quantized to signed 8-bit centered PCM (`[-128, 127]`).
- The FLAC encoder is configured for `bits_per_sample = 8`.

Implementation:
- Quantizer: `crates/novasdr-core/src/dsp/demod.rs`
- Pipeline: `crates/novasdr-server/src/ws/audio.rs`

## Window sizing and `audio_max_fft_size`

The server only processes audio windows up to `audio_max_fft_size` bins.

This size is derived from:

```text
audio_max_fft_size = ceil(audio_sps * fft_size / sps / 4) * 4
```

The runtime clamps default `(l,r)` to this maximum to guarantee audio starts even for wideband defaults.

Note: `audio_max_fft_size` is not required to be a power-of-two (the legacy backend uses FFTW which supports arbitrary sizes). The Rust port uses `rustfft` for the inverse transform, which also supports non-power-of-two sizes.
