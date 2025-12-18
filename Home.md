# NovaSDR Documentation

NovaSDR is a WebSDR server that streams:

- Waterfall/spectrum data to a browser UI (real-time)
- Demodulated audio to the browser (real-time)

This documentation is written to be sufficient for first-time installation and day-2 operations.

## Quick start (typical workflow)

1. Build backend: `cargo build -p novasdr-server --release`
2. Build frontend: `cd frontend && npm install && npm run build`
3. Pick a config: `cp config.example.rtlsdr.toml config.toml`
4. Run with samples on stdin:

   - RTL-SDR: `rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./target/release/novasdr-server -c config.toml`

5. Open: `http://localhost:9002`

## What to read next

- Installation and runtime prerequisites: [Building](BUILDING)
- How configuration maps to runtime behavior: [Configuration](CONFIG)
- All configuration keys: [Configuration Reference](CONFIG_REFERENCE)
- Wire contract between UI and backend: [Protocol](PROTOCOL)
- How the backend is structured: [Architecture](ARCHITECTURE)
- Signal processing details: [DSP](DSP), [Audio](AUDIO), [Waterfall](WATERFALL)
- Deployment guidance: [Operations](OPERATIONS)
- Known issues and fixes: [Troubleshooting](TROUBLESHOOTING)

## System overview

```mermaid
flowchart TB
  subgraph Browser["Browser"]
    UI["UI (Svelte)"]
    UI -->|WS commands| A["/audio"]
    UI -->|WS commands| W["/waterfall"]
    UI -->|WS connect| E["/events"]
    UI -->|WS connect| C["/chat"]
  end

  subgraph Server["NovaSDR server (Rust)"]
    HTTP["HTTP static files"]
    DSP["DSP thread\n(stdin -> FFT -> fan-out)"]
    A --> DSP
    W --> DSP
    E --> DSP
    C --> DSP
    HTTP --> UI
  end

  DSP -->|FLAC-in-CBOR| A
  DSP -->|Zstd-stream(CBOR)| W
  DSP -->|JSON| E
  DSP -->|JSON| C
```

## Startup sequence (browser)

```mermaid
sequenceDiagram
  participant UI as Browser UI
  participant A as /audio
  participant W as /waterfall
  participant E as /events

  UI->>A: WS connect
  A-->>UI: settings JSON
  UI->>W: WS connect
  W-->>UI: settings JSON
  UI->>E: WS connect
  E-->>UI: initial state JSON
```

## Documentation publishing

The GitHub wiki is the readable entrypoint:

`https://github.com/Steven9101/novasdr-develop/wiki`

The repository `docs/` directory is the source-of-truth and is synced into the wiki using:

`tools/publish_wiki.sh`
