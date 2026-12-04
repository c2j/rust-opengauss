---
title: Contributing
linkTitle: Contributing
description: How to build, test, and contribute to rust-opengauss.
weight: 50
---

## Prerequisites {#prerequisites}

- Rust **1.85+** (stable toolchain; there is no `rust-toolchain.toml` pinning a version)
- For DB integration tests: Docker and `docker compose up -d` at the repo root (starts the test database)

## Common commands {#common-commands}

```bash
# Build the gaussdb binary
cargo build -p gaussdb-mcp --release

# Unit tests for the MCP tools (no database needed)
cargo test -p gaussdb-mcp

# Workspace gates (match CI)
cargo fmt --all -- --check
RUSTFLAGS="-Dwarnings" cargo clippy --all --all-targets
cargo test --all
cargo test --all --all-features

# DB integration tests (require docker compose up -d first)
cargo test -p tokio-opengauss --features integration

# wasm32 compatibility check for the tokio-opengauss js backend
cargo check --target wasm32-unknown-unknown \
  --manifest-path crates/tokio-opengauss/Cargo.toml --no-default-features --features js
```

`cargo test --all` (default features) does **not** need a database — the tokio-opengauss integration tests are gated behind the `integration` feature.

## Repository layout for contributors {#repo-layout}

- `crates/` — the driver crates (`opengauss`, `tokio-opengauss`, protocol/types/derive/TLS crates, `gaussdb` facade)
- `tools/gaussdb-mcp` — the `gaussdb` binary (MCP server + CLI + REPL); `tools/codegen` — codegen
- `tests/` — `opengauss-derive-test` and `regress` test crates
- `docker/` + `docker-compose.yml` — test database fixtures
- `docs/` — this documentation site (Hugo/Oink); `docs/plans/` holds design notes

## Conventions {#conventions}

- Commit style: semantic, English only — e.g. `feat(mcp): ...`, `fix(gaussdb-mcp): ...`, `docs: ...`
- See `AGENTS.md` for the full TDD workflow and pre-commit checklist.
- License: MIT OR Apache-2.0 dual — contributions are accepted under the same terms.

## Where to go next {#next}

- [Architecture]({{< relref "architecture" >}}) — crate map and module layout.
- [CLI reference]({{< relref "cli-reference" >}}) — the surface you are documenting.
