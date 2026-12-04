---
title: Releases
linkTitle: Releases
description: How rust-opengauss is versioned and released.
weight: 200
---

## Releases {#releases}

The `gaussdb` binary and the driver crates are versioned independently. The MCP/CLI tool version lives in `tools/gaussdb-mcp/Cargo.toml` (currently **0.5.5**) and is tagged on GitHub as `gaussdb-mcp-v<version>`.

Release notes and pre-built archives are published on the GitHub [releases page](https://github.com/c2j/rust-opengauss/releases) — download the zip for your platform and place `gaussdb` on your `PATH`.

## Installing {#installing}

Preferred: download the pre-built binary from the releases page. Alternatively, build from source (Rust 1.85 or later):

```bash
git clone https://github.com/c2j/rust-opengauss.git
cd rust-opengauss
cargo build -p gaussdb-mcp --release   # binary: target/release/gaussdb
```

## Library crates {#library-crates}

The workspace also publishes Rust client crates for embedding openGauss access in your own programs — see [Architecture]({{< relref "/docs/architecture.md" >}}) for the crate map and versions.
