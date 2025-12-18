# Building (Rust backend)

## Prereqs

- Rust toolchain (stable)
- Node.js + npm (frontend build)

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

