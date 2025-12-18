# Contributing

NovaSDR uses a simple two-branch model.

## Branches

- `main`: stable releases
- `develop`: day-to-day development

## Development flow

1. Branch from `develop` (feature branch).
2. Open a PR into `develop` for review.
3. Merge into `develop` after CI passes.
4. When a release is ready, open a PR from `develop` into `main`.

## CI behavior

CI runs on pull requests targeting `main` or `develop` and validates:

- formatting (`cargo fmt --check`)
- unit tests (`cargo test`)
- lint (`cargo clippy --workspace --all-targets -- -D warnings`)
- compile-only check for the optional clFFT feature (`cargo check -p novasdr-server --features clfft`)

