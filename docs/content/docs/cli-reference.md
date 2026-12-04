---
title: CLI reference
linkTitle: CLI reference
description: Every gaussdb subcommand, flag, output format, and REPL dot command.
weight: 20
---

All facts below are taken from the clap definitions in `tools/gaussdb-mcp/src/main.rs` and `cli.rs`.

## Synopsis {#synopsis}

```text
gaussdb [OPTIONS] [COMMAND]

COMMANDS:
    mcp             Run as MCP server (default when no subcommand given)
    check           Test database connectivity and exit
    store-password  Store password in OS keychain
    cli             Execute SQL from command line

GLOBAL OPTIONS (apply to all commands):
    --config <PATH>   Path to config file (default: ~/.gaussdb.toml)
    --name <NAME>     Target connection name
```

## mcp {#mcp}

Runs the MCP server over stdio. This is also the default when no subcommand is given.

```sh
gaussdb            # MCP mode, stdio transport
gaussdb mcp        # explicit
gaussdb mcp --config ./prod.toml
```

## check {#check}

Tests connectivity and exits. Performs a three-pass diagnostic: plain TCP (NoTls), TLS with certificate verification skipped, then TLS with full verification. Reports keychain status; with `-v` adds server version, protocol version, GUC parameters (`max_connections`, `shared_buffers`, `work_mem`, `TimeZone`, `data_directory`), TLS certificate details, and timing.

```sh
gaussdb check
gaussdb check --name prod --config ~/.gaussdb.toml
gaussdb check --verbose
```

`gaussdb cli --check-connection [-v]` performs the same check inside the `cli` subcommand.

## store-password {#store-password}

Stores a password in the OS keychain. Prompts interactively on a TTY (with confirmation); reads a single line from stdin when piped.

```sh
gaussdb store-password --config ~/.gaussdb.toml
gaussdb store-password --name prod --config ~/.gaussdb.toml
printf '%s\n' "$PW" | gaussdb store-password --name prod --config ~/.gaussdb.toml
```

## cli {#cli}

Executes SQL from `--sql`, `--file`, or stdin (when neither is given).

| Flag | Meaning |
| ---- | ------- |
| `-s, --sql <SQL>` | SQL statement to execute |
| `-f, --file <FILE>` | Read SQL from file |
| `-i, --interactive` | Enter interactive REPL mode |
| `--check-connection` | Test connectivity without executing SQL |
| `-v, --verbose` | Detailed connection info (with `--check-connection`) |
| `--format <FMT>` | Output format: `table` (default), `json`, `vertical`, `csv` |
| `--statement-timeout` | Statement timeout, e.g. `"30s"`, `"5min"` — overrides config |
| `--connection-max-lifetime` | Recycle connections after e.g. `"10min"` |
| `--timeout-action` | `"cancel"` (default) or `"disconnect"` |
| `--no-history` | Do not read/write persistent per-connection SQL history (REPL) |

Examples:

```sh
gaussdb cli --sql "SELECT * FROM users LIMIT 5"
gaussdb cli --sql "SELECT * FROM users LIMIT 5" --format json
gaussdb cli --sql "SELECT * FROM users LIMIT 5" --format vertical
gaussdb cli --sql "SELECT * FROM users" --format csv > users.csv
echo "SELECT count(*) FROM users" | gaussdb cli
gaussdb cli --name prod --sql "SELECT count(*) FROM orders"
gaussdb cli --sql "INSERT INTO logs VALUES (1, 'hello')"   # DML/DDL supported
```

For very large CSV exports, cast NUMERIC columns to text server-side to skip client-side decimal decoding.

## Interactive REPL {#interactive-repl}

```sh
gaussdb cli -i
gaussdb cli -i --name prod
gaussdb cli -i --format json
```

- Statements execute only on `;` outside quotes/comments; multi-line input is supported.
- Persistent per-connection history lives under the app data dir (`$XDG_DATA_HOME/gaussdb/history/<name>` on Linux, `~/Library/Application Support/gaussdb/history/<name>` on macOS). `--no-history` opts out. History is plaintext.
- If the server drops an idle connection, run `.connect` to re-establish or switch connections.

Dot commands (first token on a fresh prompt):

| Command | Action |
| ------- | ------ |
| `.help` or `?` | Show help |
| `.exit` / `.quit` | Exit the REPL |
| `.connect [<name>]` | Reconnect, or switch to connection `<name>` |
| `.history` | Show this session's SQL history |
| `.clear` / `.cls` | Clear screen |
| `.output <file>` | Redirect subsequent SQL output to `file` (append); bare `.output` resets to stdout |
| `.save <file> [format]` | Save the most recent result to `file` (format optional, defaults to `--format`) |

Key bindings include `Ctrl-C` abort, `Ctrl-D` exit on empty line, `Ctrl-U`/`Ctrl-K` line editing, and `↑`/`↓` history navigation.
