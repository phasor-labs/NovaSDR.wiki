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
