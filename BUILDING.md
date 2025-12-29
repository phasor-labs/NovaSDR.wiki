# Building (Rust backend)

## Prereqs

- Rust toolchain (stable)
- Node.js + npm (frontend build)

> [!TIP]
> For best performance, use a native toolchain on Linux and build in `--release`.

## Repository checkout

```bash
git clone https://github.com/Steven9101/novasdr-develop.git
cd novasdr-develop
```

## Backend

```bash
cargo build -p novasdr-server --release
```

<details>
<summary><strong>Optional: clFFT (OpenCL) acceleration</strong></summary>

NovaSDR can optionally use `clFFT` for the forward complex FFT when `input.accelerator = "clfft"`.

Build:

```bash
cargo build -p novasdr-server --release --features clfft
```

Notes:

- Requires an OpenCL runtime/driver for your GPU.
- Requires the `clFFT` library to be installed and discoverable by the linker/loader.
- Both IQ and real-input forward FFT are GPU-backed when `clfft` is enabled.

Select platform/device (optional):

- `NOVASDR_OPENCL_PLATFORM=0`
- `NOVASDR_OPENCL_DEVICE=0`

</details>

<details>
<summary><strong>Optional: SoapySDR input (feature-gated)</strong></summary>

NovaSDR can optionally capture samples directly from SoapySDR devices when built with the `soapysdr` feature.

Build:

```bash
cargo build -p novasdr-server --release --features soapysdr
```

Notes:

- Requires the SoapySDR library installed on the system.
- Requires a SoapySDR device module for your SDR (e.g. `SoapyRTLSDR` for RTL-SDR).
- Requires `pkg-config` (and a `SoapySDR.pc`) so the build can find headers/libs.
- Requires `libclang` (bindgen runs at build time). On Ubuntu/Debian this is typically `clang` + `libclang-dev`.
- This feature is intended primarily for Linux; Windows support depends on your SoapySDR install/toolchain.

</details>

## Frontend

```bash
cd frontend
npm install
npm run build
cd ..
```

## Run

NovaSDR reads raw samples from stdin by default. When built with `--features soapysdr`, it can also capture directly from SoapySDR devices (configure `receivers[].input.driver.kind = "soapysdr"` or run `novasdr-server setup`).

Recommended (SoapySDR):

```bash
./target/release/novasdr-server -c config.json -r receivers.json
```

stdin example (RTL-SDR):

```bash
rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./target/release/novasdr-server -c config.json -r receivers.json
```

<details>
<summary><strong>Common build issues</strong></summary>

### `frontend/` build fails

- Ensure a supported Node.js version is installed.
- Delete `frontend/node_modules/` and rerun `npm install`.

### WebSockets do not connect behind a reverse proxy

See [Operations](\OPERATIONS) for the required proxy headers.

</details>
