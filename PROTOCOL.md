# Client protocol

NovaSDR serves:

- HTTP static UI from `server.html_root`
- `GET /server-info.json` (JSON)
- WebSockets:
  - `/waterfall` (text JSON settings once, then binary zstd+CBOR packets)
  - `/audio` (text JSON settings once, then binary CBOR packets with FLAC payloads)
  - `/events` (text JSON, periodic updates)
  - `/chat` (text JSON)

## Initial settings message (text JSON)

On `/audio` and `/waterfall`, the first WebSocket message is a JSON object containing:

- `sps`, `fft_size`, `fft_result_size`, `basefreq`, `total_bandwidth`
- `defaults` (default tuning window + mode)
- `waterfall_compression` (`"zstd"`)
- `audio_compression` (`"flac"`)
- `overlap`, `fft_overlap` (both `fft_size/2` for the 50 percent overlap model)
- `markers` (stringified JSON; optional file `markers.json`)

The frontend expects this message before any binary frames.

## WebSocket commands (JSON)

Clients send JSON objects with `cmd`:
- `window` (`l`, `r`, optional `m`, optional `level`)
- `demodulation` (`demodulation`)
- `mute` (`mute`)
- `agc` (`speed`, optional `attack`, optional `release`)
- `chat` (`username`, `message`, optional `user_id`, optional `reply_to_id`, optional `reply_to_username`)

## `/waterfall` binary frames

Binary WebSocket frames are Zstd-stream-compressed CBOR packets.

CBOR schema (map):

```text
{
  frame_num: u64,
  l: i32,
  r: i32,
  data: bytes (i8 intensity values)
}
```

The frontend decodes: Zstd stream â†’ CBOR â†’ `Int8Array`.

## `/audio` binary frames

Binary WebSocket frames are CBOR packets.

CBOR schema (map):

```text
{
  frame_num: u64,
  l: i32,
  m: f64,
  r: i32,
  pwr: f32,
  data: bytes (FLAC stream bytes; 8-bit mono)
}
```
