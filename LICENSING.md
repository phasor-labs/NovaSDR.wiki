# Licensing

## Project license

NovaSDR is licensed under the GNU General Public License, Version 3 (GPLv3).

- License text: `LICENSE`
- Attribution: `NOTICE`

## Why GPLv3

This repository is a port/continuation of earlier GPLv3 WebSDR work from:

- https://github.com/rhgndf

When a project is derived from GPLv3-licensed work, the resulting combined work must
remain under GPLv3-compatible terms. As a result, this Rust port is distributed under
GPLv3 as well.

## Copyright

You may add your own copyright notice for your original contributions while preserving
the upstream copyright notices and GPLv3 terms.

## Frontend licensing

The UI in `frontend/` is tracked as a git submodule. It is distributed with the overall
system and must be license-compatible with GPLv3 if shipped together.

When you distribute NovaSDR, ensure you also include:

- the frontend repository’s license files (from within the submodule), and
- the license information for third-party JavaScript dependencies (npm packages).

## Third-party crates

The Rust backend depends on third-party crates which are licensed under their respective
terms (commonly MIT/Apache-2.0/BSD). GPLv3 permits linking to such components as long as
distribution requirements are met. For compliance workflows, capture a license report
using your preferred tooling (e.g. `cargo-deny`, `cargo-about`) as part of releases.

