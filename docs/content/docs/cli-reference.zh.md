---
title: CLI 参考
linkTitle: CLI 参考
description: gaussdb 的全部子命令、参数、输出格式与 REPL dot 命令。
weight: 20
---

以下内容均取自 `tools/gaussdb-mcp/src/main.rs` 与 `cli.rs` 中的 clap 定义。

## 用法概要 {#synopsis}

```text
gaussdb [OPTIONS] [COMMAND]

COMMANDS:
    mcp             以 MCP 服务运行(不带子命令时的默认行为)
    check           测试数据库连通性后退出
    store-password  将密码存入操作系统钥匙串
    cli             从命令行执行 SQL

全局参数(对所有命令生效):
    --config <PATH>   配置文件路径(默认:~/.gaussdb.toml)
    --name <NAME>     目标连接名
```

## mcp {#mcp}

通过 stdio 运行 MCP 服务。不带子命令时即为此模式。

```sh
gaussdb            # MCP 模式,stdio 传输
gaussdb mcp        # 显式指定
gaussdb mcp --config ./prod.toml
```

## check {#check}

测试连通性并退出。执行三段式诊断:明文 TCP(NoTls)、跳过证书校验的 TLS、完整校验的 TLS。报告钥匙串状态;加 `-v` 后输出服务器版本、协议版本、GUC 参数(`max_connections`、`shared_buffers`、`work_mem`、`TimeZone`、`data_directory`)、TLS 证书详情与耗时。

```sh
gaussdb check
gaussdb check --name prod --config ~/.gaussdb.toml
gaussdb check --verbose
```

`gaussdb cli --check-connection [-v]` 在 `cli` 子命令内执行同样的检查。

## store-password {#store-password}

将密码存入操作系统钥匙串。TTY 下交互式提示(需二次确认);管道输入时从 stdin 读取一行。

```sh
gaussdb store-password --config ~/.gaussdb.toml
gaussdb store-password --name prod --config ~/.gaussdb.toml
printf '%s\n' "$PW" | gaussdb store-password --name prod --config ~/.gaussdb.toml
```

## cli {#cli}

通过 `--sql`、`--file` 或 stdin(两者都不给时)执行 SQL。

| 参数 | 说明 |
| ---- | ---- |
| `-s, --sql <SQL>` | 要执行的 SQL 语句 |
| `-f, --file <FILE>` | 从文件读取 SQL |
| `-i, --interactive` | 进入交互式 REPL |
| `--check-connection` | 仅测试连通性,不执行 SQL |
| `-v, --verbose` | 详细连接信息(配合 `--check-connection`) |
| `--format <FMT>` | 输出格式:`table`(默认)、`json`、`vertical`、`csv` |
| `--statement-timeout` | 语句超时,如 `"30s"`、`"5min"`,覆盖配置 |
| `--connection-max-lifetime` | 连接回收周期,如 `"10min"` |
| `--timeout-action` | `"cancel"`(默认)或 `"disconnect"` |
| `--no-history` | 不读写按连接持久化的 SQL 历史(REPL) |

示例:

```sh
gaussdb cli --sql "SELECT * FROM users LIMIT 5"
gaussdb cli --sql "SELECT * FROM users LIMIT 5" --format json
gaussdb cli --sql "SELECT * FROM users LIMIT 5" --format vertical
gaussdb cli --sql "SELECT * FROM users" --format csv > users.csv
echo "SELECT count(*) FROM users" | gaussdb cli
gaussdb cli --name prod --sql "SELECT count(*) FROM orders"
gaussdb cli --sql "INSERT INTO logs VALUES (1, 'hello')"   # 支持 DML/DDL
```

大批量 CSV 导出建议在服务端把 NUMERIC 列转成 text,跳过客户端小数解析。

## 交互式 REPL {#interactive-repl}

```sh
gaussdb cli -i
gaussdb cli -i --name prod
gaussdb cli -i --format json
```

- 语句在引号/注释之外遇到 `;` 才执行;支持多行输入。
- 按连接持久化的历史保存在应用数据目录(Linux:`$XDG_DATA_HOME/gaussdb/history/<name>`;macOS:`~/Library/Application Support/gaussdb/history/<name>`)。`--no-history` 可关闭。历史以明文存储。
- 若服务器断开空闲连接,运行 `.connect` 重建或切换连接。

Dot 命令(必须是新提示符上的第一个 token):

| 命令 | 作用 |
| ---- | ---- |
| `.help` 或 `?` | 显示帮助 |
| `.exit` / `.quit` | 退出 REPL |
| `.connect [<name>]` | 重连,或切换到连接 `<name>` |
| `.history` | 显示本会话 SQL 历史 |
| `.clear` / `.cls` | 清屏 |
| `.output <file>` | 将后续 SQL 输出重定向到 `file`(追加);裸 `.output` 恢复 stdout |
| `.save <file> [format]` | 把最近一次结果保存到 `file`(format 可选,默认取 `--format`) |

按键包括 `Ctrl-C` 中止、`Ctrl-D` 空行退出、`Ctrl-U`/`Ctrl-K` 行编辑、`↑`/`↓` 历史导航。
