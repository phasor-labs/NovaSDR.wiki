# Frontend Integration

The Svelte UI expects the WebSocket and packet formats described in `PROTOCOL.md`.

## Startup sequence

```mermaid
sequenceDiagram
  participant UI as Browser UI
  participant A as /audio
  participant W as /waterfall
  participant E as /events

  UI->>A: WS connect
  A-->>UI: settings JSON (text)
  UI->>W: WS connect
  W-->>UI: settings JSON (text)
  UI->>E: WS connect
  E-->>UI: initial state JSON (text)
```

## Tuning updates

UI sends `cmd: "window"` to both `/audio` and `/waterfall`.

For `/audio`, `m` (center bin) is required to compute the demodulation mapping.

## Audio decoding

The UI uses the WASM decoder in `frontend/src/modules/phantomsdrdsp_bg.wasm`.

Expectations:
- audio stream bytes are FLAC (mono, 8-bit samples)
- packets are CBOR maps with a `data` field containing FLAC bytes
