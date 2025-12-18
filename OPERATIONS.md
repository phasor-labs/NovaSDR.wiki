# Operations

## Running behind a reverse proxy

NovaSDR serves static UI and WebSockets from the same origin. If you reverse-proxy:
- forward `Upgrade` and `Connection` headers
- increase timeouts for long-lived sockets

## Resource sizing

CPU usage is dominated by:
- FFT execution (`input.fft_size`)
- number of connected clients (per-client demod + compression)

Memory pressure is driven by:
- FFT buffers
- slow WebSocket clients (bounded queues; audio/waterfall frames may be dropped)

## Observability

The Rust backend currently emits limited logs. For production:
- add structured tracing at the WebSocket and DSP fan-out boundaries
- add bounded channels with drop policy for slow clients
