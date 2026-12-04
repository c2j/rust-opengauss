---
title: Architecture
linkTitle: Architecture
description: The rust-opengauss workspace — driver crates, the gaussdb binary, and how they fit together.
weight: 40
---

## Workspace layout {#workspace-layout}

rust-opengauss is a Cargo workspace (`resolver = "2"`). The members, from the root `Cargo.toml`:

| Crate | Path | Role |
| ----- | ---- | ---- |
| `opengauss` | `crates/opengauss` | Core synchronous client/driver (v0.19.13) |
| `tokio-opengauss` | `crates/tokio-opengauss` | Async (tokio) wrapper over the driver (v0.7.17), incl. a wasm32/js backend |
| `opengauss-protocol` | `crates/opengauss-protocol` | Wire-protocol implementation (v0.6.11) |
| `opengauss-types` | `crates/opengauss-types` | Type system / `ToSql` / `FromSql` support (v0.2.13) |
| `opengauss-derive` | `crates/opengauss-derive` | Procedural macros (v0.4.8) |
| `opengauss-native-tls` | `crates/opengauss-native-tls` | TLS connector via `native-tls` (v0.5.3) |
| `opengauss-openssl` | `crates/opengauss-openssl` | TLS connector via OpenSSL (v0.5.3) |
| `gaussdb` | `crates/gaussdb` | Higher-level client facade used by the MCP tool (v0.1.0) — `gaussdb::Client`, `gaussdb::connect`, config resolution |
| `gaussdb-mcp` | `tools/gaussdb-mcp` | The `gaussdb` binary: MCP server + CLI + REPL (v0.5.5) |
| `codegen` | `tools/codegen` | Code generation tooling |

Integration tests live under `tests/` (`opengauss-derive-test`, `regress`).

## The `gaussdb` binary {#the-gaussdb-binary}

`tools/gaussdb-mcp` is a clap application. `src/main.rs` defines four subcommands — `mcp` (default), `cli`, `check`, `store-password` — and global `--config` / `--name` flags. Module layout:

- `server.rs` — rmcp-based MCP server (`#[tool_router]` with 6 tools, stdio transport)
- `cli.rs` — SQL execution, output formatting (table/json/vertical/csv), timeout handling
- `interactive.rs` — the REPL (crossterm raw mode, history, dot commands)
- `config.rs` — wraps `gaussdb::config`: `~/.gaussdb.toml` discovery, env vars, lazy multi-connection resolution, OS-keychain password source
- `connection.rs`, `queries.rs`, `output.rs` — connection lifecycle, catalog SQL, result rendering

## Protocol and auth {#protocol-and-auth}

The driver speaks the openGauss/PostgreSQL wire protocol v3.0+ directly — no libpq. Authentication modes supported include SHA256, MD5+SHA256, SM3, SCRAM-SHA-256, and MD5. TLS is negotiated via `sslmode` (`disable` / `require` / `verify-full`) using either the `native-tls` or `openssl` connector crates.

## Configuration flow {#configuration-flow}

1. `GAUSSDB_URL` / `DATABASE_URL` env var wins and yields a single `default` connection.
2. Otherwise `~/.gaussdb.toml` (or `--config <path>`) is parsed as a `MultiConfig`: flat keys wrap into one `"default"` connection; `[connections.<name>]` tables define named connections with `default_connection` as fallback.
3. Passwords resolve from plaintext (auto-migrated to the OS keychain on first successful connect) or the literal `"keyring"`, which reads the keychain at connect time.
4. Connections open lazily and are cached by the MCP server; `check` exercises NoTls → TLS-skip → TLS-verify in sequence.

## License {#license}

MIT OR Apache-2.0 dual license (see `license/`).
