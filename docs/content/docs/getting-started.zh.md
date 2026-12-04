---
title: 快速上手
linkTitle: 快速上手
description: 安装 gaussdb 二进制、配置连接并运行第一个查询。
weight: 10
---

## gaussdb 是什么 {#what-gaussdb-is}

`gaussdb` 是本 workspace 中 `gaussdb-mcp` crate 发布的单一二进制。它在 Rust 中原生实现 openGauss/PostgreSQL 线协议(v3.0+),**零 FFI 依赖**——不依赖 libpq 或任何 C 库。共三种运行模式:

- **MCP 服务**(默认):stdio JSON-RPC 服务,向 MCP 兼容的 AI 助手暴露 6 个数据库内省工具。
- **CLI**:通过 `--sql`、`--file` 或 stdin 一次性执行 SQL。
- **交互式 REPL**:通过 `gaussdb cli -i` 进入 readline 风格的 SQL 外壳。

## 安装 {#install}

**预编译二进制(推荐):** 从 [GitHub Releases](https://github.com/c2j/rust-opengauss/releases) 下载对应平台的 zip,解压后将 `gaussdb` 放入 `PATH`。

**源码构建** —— 需要 Rust 1.85 或更高版本:

```bash
git clone https://github.com/c2j/rust-opengauss.git
cd rust-opengauss
cargo build -p gaussdb-mcp --release
# 产物:target/release/gaussdb
```

## 配置连接 {#configure-a-connection}

最快的方式是环境变量:

```sh
export GAUSSDB_URL="host=127.0.0.1 user=gaussdb password=secret dbname=postgres"
gaussdb check
```

`DATABASE_URL` 作为备选。持久化配置可创建 `~/.gaussdb.toml`(单连接、扁平键):

```toml
host = "127.0.0.1"
port = 5432
user = "gaussdb"
password = "secret"
dbname = "postgres"
```

也可以配置多个命名连接:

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
password = "keyring"         # 从操作系统钥匙串读取
dbname = "production"
```

存在 `[connections.<name>]` 表时,扁平字段会被忽略。密码可以是明文(首次成功连接时自动迁移到操作系统钥匙串),也可以是字面量 `"keyring"`。

## 运行第一个查询 {#first-query}

```sh
gaussdb check                                  # 三段式连通性诊断
gaussdb cli --sql "SELECT version()"           # 表格输出
gaussdb cli --sql "SELECT 1" --format json     # JSON 输出
gaussdb cli --check-connection -v               # 详细连接信息
```

交互式会话:

```sh
gaussdb cli -i
```

## 密码与操作系统钥匙串 {#passwords-and-keychain}

- 配置中的明文密码会在首次成功连接时迁移到操作系统钥匙串,配置项被改写为 `password = "keyring"`。
- `gaussdb store-password [--name <conn>]` 交互式(或从 stdin 管道)存储密码。
- 支持的钥匙串:macOS 钥匙串、Windows 凭据管理器、Linux Secret Service。
- 使用全局参数 `--config <path>` 或 `--name <conn>` 指定非默认配置或连接。

## 下一步 {#next-steps}

- [CLI 参考]({{< relref "cli-reference" >}})——所有子命令、参数与 REPL dot 命令。
- [MCP 工具]({{< relref "mcp" >}})——6 个工具及如何接入 MCP 客户端。
- [架构]({{< relref "architecture" >}})——二进制背后的 workspace crate。
