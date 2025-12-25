# Frontend Integration

The UI expects the WebSocket and packet formats described in `PROTOCOL.md`.

`frontend/` is the current React UI (shadcn/ui). It is served from `server.html_root`.

The WASM DSP and Zstd stream decoder modules are kept in `frontend/src/modules/` and reused by the new UI.

## Receiver UI layout

The receiver UI is built around a fixed desktop layout (no page scrolling):

- Top: waterfall header (status + bands/bookmarks/share + VFO indicator)
- Middle: spectrum (optional) + waterfall (newest at bottom, scrolls upward)
- Bottom (under waterfall): passband tuner bar + frequency scale (with band plan + zoom-aware ticks)
- Bottom: control panels in a two-row grid (demodulation, audio, waterfall controls, chat, server info)

Dialogs and menus are animated with Framer Motion to keep transitions subtle and consistent.

## VFO A/B

The UI maintains two independent VFOs (A and B) and can switch between them:

- Keybind: `V`
- Each VFO stores its own mode, center frequency, demod bandwidth, passband, and waterfall viewport.
- Switching to an uninitialized VFO behaves like a fresh page load (default passband + full-span view).

## Decoders (FT8)

The frontend can run decoders in the background. FT8 is implemented in a Web Worker:

- Worker: `frontend/src/decoders/ft8/ft8Worker.ts`
- Decoder: `ft8js` (WASM-compiled `ft8_lib`) via Emscripten output in `frontend/src/decoders/ft8/emscripten/` ([e04/ft8js](https://github.com/e04/ft8js))
- UI: Decoders menu in the waterfall header; decodes shown in a dialog.

## Startup sequence

```mermaid
sequenceDiagram
  participant UI as Browser UI
  participant A as audio
  participant W as waterfall
  participant E as events

  UI->>A: WS connect
  A-->>UI: settings JSON (text)
  UI->>W: WS connect
  W-->>UI: settings JSON (text)
  UI->>E: WS connect
  E-->>UI: initial state JSON (text)
```

On first connect, the UI reads `defaults.modulation` from the settings JSON and initializes the demodulation mode once. It then sends `cmd: "demodulation"` to `/audio` so the backend starts in the configured mode.

## Tuning updates

UI sends `cmd: "window"` to both `/audio` and `/waterfall`.

For `/audio`, `m` (center bin) is required to compute the demodulation mapping.

## Audio decoding

The UI uses the WASM decoder in `frontend/src/modules/phantomsdrdsp_bg.wasm`.

Attribution for bundled WebAssembly modules and other third-party components is tracked in `docs/THIRD_PARTY.md`.

Expectations:
- audio stream bytes are FLAC (mono, 16-bit samples)
- packets are CBOR maps with a `data` field containing FLAC bytes

## Settings persistence

The Settings dialog can persist a small set of configuration values to `localStorage`.

Persisted:
- AGC settings (`agcSpeed`, `agcAttackMs`, `agcReleaseMs`)
- Frontend audio buffer mode (`bufferMode`)
- Tuning step size (`tuningStepHz`)
- Auto mode switching by band (`autoBandMode`)

Not persisted:
- runtime audio controls like `mute`, `squelch`, `nr`, `nb`, `an`, or volume
