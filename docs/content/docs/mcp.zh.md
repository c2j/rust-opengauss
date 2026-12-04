---
title: MCP 工具
linkTitle: MCP 工具
description: gaussdb 的六个 MCP 工具、参数与客户端接入方式。
weight: 30
---

`gaussdb` 二进制是一个名为 `gaussdb` 的 MCP 服务(版本与 crate 一致,当前 **0.5.5**),通过 stdio 传输 JSON-RPC。源码:`tools/gaussdb-mcp/src/server.rs`。

## 启动服务 {#running-the-server}

```sh
gaussdb            # 默认:MCP 模式,stdio 传输
gaussdb mcp        # 显式指定
```

把二进制路径配置给任意 MCP 兼容客户端。Claude Desktop / Cursor 风格的 `mcpServers` 配置示例:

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

也可以通过环境变量内联连接信息:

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

## 工具清单 {#tools}

除 `list_connections` 外,所有工具都接受可选的 `connection_name` 参数;省略时使用配置的 `default_connection`。

| 工具 | 参数 | 说明 |
| ---- | ---- | ---- |
| `list_connections` | — | 列出所有已配置连接及状态(`connected` / `connecting` / `pending` / `unavailable`)与默认连接标记 |
| `get_database_info` | `connection_name?` | 数据库版本与服务器信息 |
| `list_tables` | `connection_name?` | 全部用户表与视图,含 schema、类型、大小与注释 |
| `get_table_metadata` | `table_name`、`schema_name?`、`connection_name?` | 指定表的列(名称、类型、可空、默认值、注释)、主键与索引 |
| `execute_query` | `sql`、`timeout_ms?`、`max_rows?`、`connection_name?` | 执行**只读** SQL 查询——仅 SELECT 或 EXPLAIN |
| `get_execution_plan` | `sql`、`analyze?`、`format?`、`timeout_ms?`、`connection_name?` | 通过 EXPLAIN / EXPLAIN ANALYZE 获取执行计划,支持 TEXT、JSON、YAML、XML 格式 |

查询类工具的说明:

- `execute_query.max_rows` 默认 **1000**,上限 **10000**;设为 `0` 或省略时取默认值。
- `execute_query.timeout_ms` 与 `get_execution_plan.timeout_ms` 是按调用的语句超时(毫秒),仅对该次查询覆盖连接的 `statement_timeout` 配置。
- `get_execution_plan.analyze` 切换 `EXPLAIN ANALYZE`;`format` 选择输出格式。

## 连接与生命周期 {#connections-and-lifecycle}

- 连接在 `~/.gaussdb.toml`(命名 `[connections.<name>]` 条目)或 `GAUSSDB_URL` / `DATABASE_URL` 中配置。
- 连接在首次使用时惰性建立并缓存;`list_connections` 报告实时状态。
- 每连接超时(`statement_timeout`、`connection_max_lifetime`、`timeout_action`)在配置中设置;`execute_query` 与 `get_execution_plan` 另支持按调用的 `timeout_ms`。
- 遇到 TLS 降级或连接错误时,服务按配置的超时动作重试(`cancel` 为默认,或 `disconnect`)。

## 错误 {#errors}

工具错误以 MCP error 返回,携带 SQLSTATE、SQLCODE、严重级别、detail、hint,以及可用的 schema/table/column 上下文。消息中的 URL 会对密码脱敏。
