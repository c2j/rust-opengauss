---
title: MCP tools
linkTitle: MCP tools
description: The six gaussdb MCP tools, their parameters, and how to connect an MCP client.
weight: 30
---

The `gaussdb` binary is an MCP server named `gaussdb` (version matches the crate, currently **0.5.5**) speaking JSON-RPC over stdio. Source: `tools/gaussdb-mcp/src/server.rs`.

## Running the server {#running-the-server}

```sh
gaussdb            # default: MCP mode over stdio
gaussdb mcp        # explicit
```

Point any MCP-compatible client at the binary. Example for Claude Desktop / Cursor-style `mcpServers` config:

```json
{
  "mcpServers": {
    "gaussdb": {
      "command": "/path/to/gaussdb",
      "args": ["mcp", "--config", "/path/to/gaussdb.toml"]
    }
  }
}
```

Or pass the connection inline via environment:

```json
{
  "mcpServers": {
    "gaussdb": {
      "command": "/path/to/gaussdb",
      "env": {
        "GAUSSDB_URL": "host=127.0.0.1 user=gaussdb password=secret dbname=postgres"
      }
    }
  }
}
```

## Tools {#tools}

All tools except `list_connections` accept an optional `connection_name` parameter; when omitted, the configured `default_connection` is used.

| Tool | Parameters | Description |
| ---- | ---------- | ----------- |
| `list_connections` | — | List all configured connections with status (`connected` / `connecting` / `pending` / `unavailable`) and the default marker |
| `get_database_info` | `connection_name?` | Database version and server information |
| `list_tables` | `connection_name?` | All user tables and views with schema, type, size, and comments |
| `get_table_metadata` | `table_name`, `schema_name?`, `connection_name?` | Columns (name, type, nullable, default, comment), primary keys, and indexes for a table |
| `execute_query` | `sql`, `timeout_ms?`, `max_rows?`, `connection_name?` | Execute a **read-only** SQL query — SELECT or EXPLAIN only |
| `get_execution_plan` | `sql`, `analyze?`, `format?`, `timeout_ms?`, `connection_name?` | Execution plan via EXPLAIN / EXPLAIN ANALYZE in TEXT, JSON, YAML, or XML format |

Notes on the query tools:

- `execute_query.max_rows` defaults to **1000** and is capped at **10000**; set `0` or omit for the default.
- `execute_query.timeout_ms` and `get_execution_plan.timeout_ms` are per-call statement timeouts in milliseconds that override the connection's configured `statement_timeout` for that query only.
- `get_execution_plan.analyze` toggles `EXPLAIN ANALYZE`; `format` selects the output format.

## Connections and lifecycle {#connections-and-lifecycle}

- Connections are configured in `~/.gaussdb.toml` (named `[connections.<name>]` entries) or via `GAUSSDB_URL` / `DATABASE_URL`.
- Connections open lazily on first use and are cached; `list_connections` reports live status.
- Per-connection timeouts (`statement_timeout`, `connection_max_lifetime`, `timeout_action`) live in config; `execute_query` and `get_execution_plan` additionally accept a per-call `timeout_ms`.
- On TLS downgrade or connection errors the server retries per its configured timeout action (`cancel` default, or `disconnect`).

## Errors {#errors}

Tool errors are reported as MCP errors carrying the SQLSTATE, SQLCODE, severity, detail, hint, and schema/table/column context where available. URLs in messages have passwords redacted.
