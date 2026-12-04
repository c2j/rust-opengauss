---
title: 架构
linkTitle: 架构
description: rust-opengauss workspace——驱动 crate、gaussdb 二进制及其协作方式。
weight: 40
---

## Workspace 布局 {#workspace-layout}

rust-opengauss 是一个 Cargo workspace(`resolver = "2"`)。根 `Cargo.toml` 中的成员:

| Crate | 路径 | 角色 |
| ----- | ---- | ---- |
| `opengauss` | `crates/opengauss` | 核心同步客户端/驱动(v0.19.13) |
| `tokio-opengauss` | `crates/tokio-opengauss` | 基于 tokio 的异步封装(v0.7.17),含 wasm32/js 后端 |
| `opengauss-protocol` | `crates/opengauss-protocol` | 线协议实现(v0.6.11) |
| `opengauss-types` | `crates/opengauss-types` | 类型系统 / `ToSql` / `FromSql` 支持(v0.2.13) |
| `opengauss-derive` | `crates/opengauss-derive` | 过程宏(v0.4.8) |
| `opengauss-native-tls` | `crates/opengauss-native-tls` | 基于 `native-tls` 的 TLS 连接器(v0.5.3) |
| `opengauss-openssl` | `crates/opengauss-openssl` | 基于 OpenSSL 的 TLS 连接器(v0.5.3) |
| `gaussdb` | `crates/gaussdb` | MCP 工具使用的高层客户端门面(v0.1.0)——`gaussdb::Client`、`gaussdb::connect`、配置解析 |
| `gaussdb-mcp` | `tools/gaussdb-mcp` | `gaussdb` 二进制:MCP 服务 + CLI + REPL(v0.5.5) |
| `codegen` | `tools/codegen` | 代码生成工具 |

集成测试位于 `tests/`(`opengauss-derive-test`、`regress`)。

## `gaussdb` 二进制 {#the-gaussdb-binary}

`tools/gaussdb-mcp` 是一个 clap 应用。`src/main.rs` 定义四个子命令——`mcp`(默认)、`cli`、`check`、`store-password`——以及全局参数 `--config` / `--name`。模块划分:

- `server.rs`——基于 rmcp 的 MCP 服务(`#[tool_router]` 共 6 个工具,stdio 传输)
- `cli.rs`——SQL 执行、输出格式化(table/json/vertical/csv)、超时处理
- `interactive.rs`——REPL(crossterm raw 模式、历史、dot 命令)
- `config.rs`——封装 `gaussdb::config`:`~/.gaussdb.toml` 探测、环境变量、惰性多连接解析、操作系统钥匙串密码源
- `connection.rs`、`queries.rs`、`output.rs`——连接生命周期、系统目录 SQL、结果渲染

## 协议与认证 {#protocol-and-auth}

驱动直接实现 openGauss/PostgreSQL 线协议 v3.0+,不依赖 libpq。支持的认证方式包括 SHA256、MD5+SHA256、SM3、SCRAM-SHA-256 与 MD5。TLS 通过 `sslmode`(`disable` / `require` / `verify-full`)协商,可使用 `native-tls` 或 `openssl` 连接器 crate。

## 配置解析流程 {#configuration-flow}

1. `GAUSSDB_URL` / `DATABASE_URL` 环境变量优先,产生单个 `default` 连接。
2. 否则解析 `~/.gaussdb.toml`(或 `--config <path>`)为 `MultiConfig`:扁平键包装为单个 `"default"` 连接;`[connections.<name>]` 表定义命名连接,`default_connection` 为兜底。
3. 密码来源:明文(首次成功连接时自动迁移到操作系统钥匙串)或字面量 `"keyring"`(连接时从钥匙串读取)。
4. 连接惰性建立并由 MCP 服务缓存;`check` 依次执行 NoTls → 跳过校验的 TLS → 完整校验的 TLS。

## 许可证 {#license}

MIT OR Apache-2.0 双许可证(见 `license/`)。
