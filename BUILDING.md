# Building (Rust backend)

## Prereqs

- Rust toolchain (stable)
- Node.js + npm (frontend build)

> [!TIP]
> For best performance, use a native toolchain on Linux and build in `--release`.

## Repository checkout

```bash
git clone --recurse-submodules https://github.com/Steven9101/novasdr-develop.git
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

## Frontend

```bash
cd frontend
npm install
npm run build
cd ..
```

## Run

NovaSDR reads raw samples from stdin.

```bash
rtl_sdr -g 48 -f 100900000 -s 2048000 - | ./target/release/novasdr-server -c config.toml
```

<details>
<summary><strong>Common build issues</strong></summary>

### `frontend/` build fails

- Ensure a supported Node.js version is installed.
- Delete `frontend/node_modules/` and rerun `npm install`.

### WebSockets do not connect behind a reverse proxy

See [Operations](OPERATIONS) for the required proxy headers.

</details>
