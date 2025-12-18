# Architecture (Rust backend)

## Components

- DSP runner thread: `crates/novasdr-server/src/dsp_runner.rs`
- HTTP + WebSockets: `crates/novasdr-server/src/main.rs`, `crates/novasdr-server/src/ws/*`
- Shared state and client registries: `crates/novasdr-server/src/state.rs`
- Core algorithms and codecs: `crates/novasdr-core/src/*`

## Runtime topology

```mermaid
flowchart TB
  subgraph Tokio["Tokio runtime"]
    HTTP[HTTP static files]
    WS1[/audio ws/]
    WS2[/waterfall ws/]
    WS3[/events ws/]
    WS4[/chat ws/]
  end

  subgraph DSP["DSP thread"]
    IN[stdin] --> SR[SampleReader]
    SR --> FFT[FftEngine]
    FFT --> FAN[Fan-out]
  end

  FAN -->|audio slices| WS1
  FAN -->|waterfall slices| WS2
  WS3 -->|periodic JSON| Clients
  WS4 -->|chat JSON| Clients
  HTTP -->|frontend assets| Clients
```

## Backpressure strategy

- The DSP thread does not block on WebSocket writes.
- Each client has a bounded queue; slow clients may drop frames under load rather than accumulating unbounded memory.

## Data ownership model

- FFT outputs are produced per frame and sliced per client.
- Per-client audio pipelines store their own demodulation scratch buffers and encoder state.
