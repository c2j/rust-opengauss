---
title: 贡献指南
linkTitle: 贡献指南
description: 如何构建、测试并为 rust-opengauss 做贡献。
weight: 50
---

## 前置要求 {#prerequisites}

- Rust **1.85+**(stable toolchain;仓库没有 `rust-toolchain.toml` 固定版本)
- 数据库集成测试需要:Docker,并在仓库根目录执行 `docker compose up -d`(启动测试数据库)

## 常用命令 {#common-commands}

```bash
# 构建 gaussdb 二进制
cargo build -p gaussdb-mcp --release

# MCP 工具单测(无需数据库)
cargo test -p gaussdb-mcp

# workspace 门禁(与 CI 一致)
cargo fmt --all -- --check
RUSTFLAGS="-Dwarnings" cargo clippy --all --all-targets
cargo test --all
cargo test --all --all-features

# 数据库集成测试(需先 docker compose up -d)
cargo test -p tokio-opengauss --features integration

# tokio-opengauss js 后端的 wasm32 兼容性检查
cargo check --target wasm32-unknown-unknown \
  --manifest-path crates/tokio-opengauss/Cargo.toml --no-default-features --features js
```

`cargo test --all`(默认 feature)**不需要**数据库——tokio-opengauss 的集成测试由 `integration` feature 门控。

## 贡献者视角的仓库布局 {#repo-layout}

- `crates/`——驱动 crate(`opengauss`、`tokio-opengauss`、protocol/types/derive/TLS crate、`gaussdb` 门面)
- `tools/gaussdb-mcp`——`gaussdb` 二进制(MCP 服务 + CLI + REPL);`tools/codegen`——代码生成
- `tests/`——`opengauss-derive-test` 与 `regress` 测试 crate
- `docker/` + `docker-compose.yml`——测试数据库 fixture
- `docs/`——本文档站(Hugo/Oink);`docs/plans/` 存放设计笔记

## 约定 {#conventions}

- 提交风格:语义化、仅英文——如 `feat(mcp): ...`、`fix(gaussdb-mcp): ...`、`docs: ...`
- 完整 TDD 工作流与提交前检查清单见 `AGENTS.md`。
- 许可证:MIT OR Apache-2.0 双许可证——贡献按同等条款接受。

## 延伸阅读 {#next}

- [架构]({{< relref "architecture.zh.md" >}})——crate 图与模块布局。
- [CLI 参考]({{< relref "cli-reference.zh.md" >}})——你正在文档化的接口面。
