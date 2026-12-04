---
title: Getting started
linkTitle: Getting started
description: Install the gaussdb binary, configure a connection, and run your first query.
weight: 10
---

## What gaussdb is {#what-gaussdb-is}

`gaussdb` is a single binary shipped by the `gaussdb-mcp` crate in this workspace. It implements the openGauss/PostgreSQL wire protocol (v3.0+) natively in Rust with **zero FFI dependencies** — no libpq, no C libraries. It runs in three modes:

- **MCP server** (default): stdio JSON-RPC server exposing 6 database-introspection tools to MCP-compatible AI assistants.
- **CLI**: one-shot SQL execution with `--sql`, `--file`, or stdin.
- **Interactive REPL**: a readline-style SQL shell via `gaussdb cli -i`.

## Install {#install}

**Pre-built binary (recommended):** download the zip for your platform from [GitHub Releases](https://github.com/c2j/rust-opengauss/releases), unzip, and put `gaussdb` on your `PATH`.

**From source** — Rust 1.85 or later:

```bash
git clone https://github.com/c2j/rust-opengauss.git
cd rust-opengauss
cargo build -p gaussdb-mcp --release
# binary: target/release/gaussdb
```

## Configure a connection {#configure-a-connection}

The fastest path is the environment variable:

```sh
export GAUSSDB_URL="host=127.0.0.1 user=gaussdb password=secret dbname=postgres"
gaussdb check
```

`DATABASE_URL` is accepted as a fallback. For persistent configuration, create `~/.gaussdb.toml` (single connection, flat keys):

```toml
host = "127.0.0.1"
port = 5432
user = "gaussdb"
password = "secret"
dbname = "postgres"
```

Or configure multiple named connections:

```toml
default_connection = "dev"

[connections.dev]
host = "127.0.0.1"
port = 5432
user = "gaussdb"
password = "secret"
dbname = "postgres"

[connections.prod]
host = "192.168.1.10"
port = 5432
user = "admin"
password = "keyring"         # read from OS keychain
dbname = "production"
```

When `[connections.<name>]` tables exist, flat fields are ignored. Passwords can be plaintext (auto-migrated to the OS keychain on first successful connection) or the literal `"keyring"`.

## Run your first query {#first-query}

```sh
gaussdb check                                  # 3-pass connectivity diagnostic
gaussdb cli --sql "SELECT version()"           # table output
gaussdb cli --sql "SELECT 1" --format json     # JSON output
gaussdb cli --check-connection -v               # verbose connection details
```

For an interactive session:

```sh
gaussdb cli -i
```

## Passwords and the OS keychain {#passwords-and-keychain}

- Plaintext passwords in config are migrated to the OS keychain on first successful connection; the config entry is rewritten to `password = "keyring"`.
- `gaussdb store-password [--name <conn>]` stores a password interactively (or from a stdin pipe).
- Supported keychains: macOS Keychain, Windows Credential Manager, Linux Secret Service.
- Use `--config <path>` or `--name <conn>` (global flags) to point at a non-default config or connection.

## Next steps {#next-steps}

- [CLI reference]({{< relref "cli-reference" >}}) — every subcommand, flag, and REPL dot command.
- [MCP tools]({{< relref "mcp" >}}) — the 6 tools and how to wire gaussdb into an MCP client.
- [Architecture]({{< relref "architecture" >}}) — the workspace crates behind the binary.
