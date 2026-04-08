# MAKUBEX Code

<p align="center">
  <strong>MAKUBEX Code</strong><br />
  A branded fork of the Rust `claw` agent CLI with session UX and provider updates.
</p>

<p align="center">
  <a href="./USAGE.md">Usage</a>
  |
  <a href="./rust/README.md">Rust Workspace</a>
  |
  <a href="./PARITY.md">Parity</a>
  |
  <a href="./ROADMAP.md">Roadmap</a>
  |
  <a href="./PHILOSOPHY.md">Philosophy</a>
</p>

## Overview

MAKUBEX Code is the working fork of the `claw` CLI in this repository.

This fork keeps the Rust workspace under [`rust/`](./rust) as the main runtime surface and includes local MAKUBEX-facing changes such as:

- MAKUBEX startup branding
- session chooser improvements
- session rename support
- session history replay on resume
- updated prompt/input framing
- OpenAI-compatible provider work, including local Z.ai / `glm-5.1` usage

## Repository layout

- [`rust/`](./rust) - canonical Rust workspace and CLI implementation
- [`USAGE.md`](./USAGE.md) - practical CLI, auth, config, and session usage
- [`PARITY.md`](./PARITY.md) - Rust-port parity and tracking notes
- [`ROADMAP.md`](./ROADMAP.md) - active backlog and follow-up work
- [`PHILOSOPHY.md`](./PHILOSOPHY.md) - project intent and operating model
- [`docs/`](./docs) - supporting workflow and container docs

## Quick start

```bash
cd rust
cargo build --workspace
./target/debug/claw
```

Recommended first check inside the REPL:

```text
/doctor
```

One-shot prompt mode:

```bash
cd rust
./target/debug/claw prompt "summarize this repository"
```

Resume the newest saved session:

```bash
cd rust
./target/debug/claw --resume latest
```

## Authentication and model setup

You can use either direct provider credentials or the built-in login flow, depending on your configuration.

Examples:

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

or:

```bash
cd rust
./target/debug/claw login
```

This fork also supports OpenAI-compatible provider setups used locally in this workspace.

## Session workflow

Saved REPL sessions live under `.claw/sessions/`.

Current session UX in this fork includes:

- `claw --resume latest` opening the resumed REPL directly
- `/resume` showing saved sessions interactively
- `/rename <name>` for naming sessions
- restored history printing when a session is resumed

## Build and test

```bash
cd rust
cargo test --workspace
```

If you only need the CLI binary:

```bash
cd rust
cargo install --path crates/rusty-claude-cli --force
```

## Notes

- This repository is an actively customized fork, not a stock upstream checkout.
- Upstream history originally came from `ultraworkers/claw-code`.
- The current working identity of this fork is MAKUBEX Code.
