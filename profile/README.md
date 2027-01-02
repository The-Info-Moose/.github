# InfoMoose — Rust Systems & Infrastructure Engineering

I build audited, single-binary Rust tools, zero-trust networking utilities, and Linux/Windows infrastructure automation for technical teams that want deterministic software without agency overhead.

Background: Senior Linux/Windows systems and network administration paired with Rust systems programming (QUIC/mTLS, Wayland/Win32 OS integration, CLI/TUI tooling, and Model Context Protocol servers).

**Contact:** [contact@theinfomoose.com](mailto:contact@theinfomoose.com) · **Code:** [github.com/TheInfoMoose](https://github.com/TheInfoMoose)

---

## Engagement Focus

All work is scoped in writing before code starts, with explicit acceptance criteria, verification gates, and milestone pricing.

### 1. Audited Rust CLIs, Daemons & MCP Servers
Purpose-built internal CLIs, background services, and Model Context Protocol (MCP) servers with strict input validation, atomic state handling, `--locked` builds, and cross-platform CI.

### 2. Zero-Trust Networking & Linux/Windows Automation
Fail-closed VPN/WireGuard service tooling, privilege-separated `systemd` units, Win32/SCM service wrappers, and repeatable OS packaging (`.deb`, `.rpm`, `.msi`).

### 3. Legacy Script / C# / Python → Safe Rust Migrations
Replace slow, fragile, or dependency-heavy operational utilities with a compiled, memory-safe Rust binary, parity test suite, and clean deployment docs.

---

## Pricing & Scope Boundaries

- **Single-component fixed-scope sprints start at `$3,500`** (typically 1–2 weeks for one well-defined CLI, daemon, MCP server, packaging pipeline, or utility migration with clear inputs and outputs).
- **Larger or multi-component systems** are priced per milestone after a written technical scoping phase—not crammed into a flat sprint rate.
- **Part-time monthly retainers** (starting at `$3,000/mo`) are available after an initial scoped delivery.
- **Not a fit:** General web/CRM/ERP platforms, full-stack marketing sites, or ongoing helpdesk/managed IT support.

---

## Standards Every Deliverable Ships With

- **Reproducible builds:** Pinned `Cargo.lock`, verified with `cargo --locked`.
- **Clean verification gates:** `cargo fmt --all -- --check`, `cargo clippy --workspace --all-targets -- -D warnings`, and automated tests running in CI.
- **Supply-chain hygiene:** `cargo audit` and `cargo deny` checks blocking known CVEs and avoiding unmaintained crates.
- **Clean handoff:** Full source ownership, documented build/test commands, and zero vendor lock-in.

---

## Selected Public Work

- [**Perigee**](https://github.com/TheInfoMoose/Perigee) *(active development, GPL-3.0-only)* — Direct P2P remote desktop over QUIC (`quinn` + `rustls`), Ed25519 mutual TLS, fail-closed VPN binding, privilege-separated Linux Wayland capture, `wgpu` viewer, and Windows DXGI/Media Foundation backend in progress.
- [**Nebulous**](https://github.com/TheInfoMoose/Nebulous) *(MIT)* — Cross-platform Rust project tracker and MCP (`2025-11-25`) server with 24 strictly validated tools, `.tracker/.lock` atomic commits/rollback, and hardened secret handling.
- [**Orrery**](https://github.com/TheInfoMoose/Orrery) *(MIT / Apache-2.0)* — Multi-stage Rust workflow orchestrator coordinating local `llama.cpp` servers, frontier models, and MCP tool servers via layered TOML configs.
- [**Rocket-Bench**](https://github.com/TheInfoMoose/Rocket-Bench) *(MIT)* — `ratatui` TUI and CLI for declarative component architecture staging and spec auditing.
- [**Scriptui**](https://github.com/TheInfoMoose/Scriptui) *(MIT)* — `ratatui` terminal text editor and GFM Markdown viewer with Hunspell spellcheck.

---

## How to Start

Email [contact@theinfomoose.com](mailto:contact@theinfomoose.com) with:
1. What you want built or replaced (one paragraph is enough).
2. Target OS/environment and hard constraints.
3. Desired timeline.

You will get a direct technical reply—either a written scope/milestone estimate or a plain answer if it's outside my wheelhouse.
