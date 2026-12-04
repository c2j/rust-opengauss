---
title: 发布
linkTitle: 发布
description: rust-opengauss 的版本与发布方式。
weight: 200
---

## 发布 {#releases}

`gaussdb` 二进制与各驱动 crate 独立版本化。MCP/CLI 工具的版本号在 `tools/gaussdb-mcp/Cargo.toml`（当前 **0.5.5**），GitHub tag 形式为 `gaussdb-mcp-v<version>`。

发布说明与预编译归档发布在 GitHub [releases 页面](https://github.com/c2j/rust-opengauss/releases)——下载对应平台的 zip 并将 `gaussdb` 放入 `PATH` 即可。

## 安装 {#installing}

推荐方式：从 releases 页面下载预编译二进制。也可以从源码构建（需要 Rust 1.85 或更高版本）：

```bash
git clone https://github.com/c2j/rust-opengauss.git
cd rust-opengauss
cargo build -p gaussdb-mcp --release   # 产物：target/release/gaussdb
```

## 库 crate {#library-crates}

workspace 还发布了可嵌入自身程序的 openGauss Rust 客户端 crate——crate 列表与版本见[架构]({{< relref "/docs/architecture.zh.md" >}})。
