# NovaSDR Documentation

<h1 align="center">NovaSDR</h1>

<p align="center">
  <a href="https://github.com/Steven9101/novasdr-develop/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/license-GPL--3.0--only-blue"></a>
  <img alt="Backend" src="https://img.shields.io/badge/backend-Rust-orange">
  <img alt="Audio" src="https://img.shields.io/badge/audio-FLAC-informational">
  <img alt="Waterfall" src="https://img.shields.io/badge/waterfall-Zstd-informational">
  <img alt="Transport" src="https://img.shields.io/badge/transport-WebSocket-informational">
</p>

NovaSDR is a WebSDR server that streams waterfall/spectrum data and demodulated audio to a browser UI.

> [!NOTE]
> The GitHub wiki is the main entrypoint:
> `https://github.com/Steven9101/novasdr-develop/wiki`

## Quick start (typical workflow)

1. Build backend: `cargo build -p novasdr-server --release`
2. Build frontend: `cd frontend && npm install && npm run build`
3. Pick a config: `cp config.example.rtlsdr.toml config.toml`
4. Run with samples on stdin:

   - RTL-SDR: `rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./target/release/novasdr-server -c config.toml`

5. Open: `http://localhost:9002`

<details>
<summary><strong>Example device commands</strong></summary>

```bash
# RTL-SDR
rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./target/release/novasdr-server -c config.toml

# RTL-SDR (rtl_tcp)
rtl_tcp -a 127.0.0.1 -p 1234
./target/release/novasdr-server -c config.example.rtl_tcp.toml

# HackRF
hackrf_transfer -r - -f 100900000 -s 8000000 | ./target/release/novasdr-server -c config.example.hackrf.toml

# SDRplay (SoapySDR)
rx_sdr -d driver=sdrplay -f 7100000 -s 2000000 - | ./target/release/novasdr-server -c config-rsp1a.toml
```

</details>

## What to read next

- Installation and runtime prerequisites: [Building](BUILDING)
- How configuration maps to runtime behavior: [Configuration](CONFIG)
- All configuration keys: [Configuration Reference](CONFIG_REFERENCE)
- Wire contract between UI and backend: [Protocol](PROTOCOL)
- Chat UI behavior (username, tokens, URL params): [Chat](CHAT)
- How the backend is structured: [Architecture](ARCHITECTURE)
- Signal processing details: [DSP](DSP), [Audio](AUDIO), [Waterfall](WATERFALL)
- Deployment guidance: [Operations](OPERATIONS)
- Known issues and fixes: [Troubleshooting](TROUBLESHOOTING)
- Licensing and attribution: [Licensing](LICENSING), [Third-party](THIRD_PARTY)
- Contributing (fork-first): [Contributing](CONTRIBUTING)

## System overview

## Startup sequence (browser)

```mermaid
sequenceDiagram
  participant UI as Browser UI
  participant A as audio
  participant W as waterfall
  participant E as events

  UI->>A: WS connect
  A-->>UI: settings JSON
  UI->>W: WS connect
  W-->>UI: settings JSON
  UI->>E: WS connect
  E-->>UI: initial state JSON
```

## Documentation publishing

The repository `docs/` directory is synced into the GitHub wiki using:

`tools/publish_wiki.sh Steven9101/novasdr-develop`
