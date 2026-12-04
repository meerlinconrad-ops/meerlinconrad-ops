# Merlin Conrad

**Formal Verification (Lean 4) · Memory-Safe Rust (`#![forbid(unsafe_code)]`) · Self-Hosted AI Infrastructure**

🌐 **[Interactive Portfolio Hub (`meerlinconrad-ops.github.io`)](https://meerlinconrad-ops.github.io/)** · 🍺 `brew install meerlinconrad-ops/tap/agent-audit`

Building machine-checked security primitives that eliminate classic C/C++ vulnerability classes (CWE-120, CWE-125, CWE-190, CWE-208, CWE-244, CWE-250, CWE-321, CWE-323, CWE-835, CVE-2021-42574) at compile time — alongside ultra-lean Pure-Rust & local-LLM production systems running on Apple Silicon (M1 Max 64GB) and <20 €/month VPS infrastructure.

---

### 5 Interactive Browser Security & Quant Playgrounds (Rust → WebAssembly)

Try the compiled Rust engines directly in your browser (100% client-side, zero network calls):

- 🛡️ **[`agent-audit` Live WASM Playground](https://meerlinconrad-ops.github.io/agent-audit/)** — Audit `SKILL.md`, `AGENTS.md`, `mcp.json`, and `.env` payloads for prompt injections, Unicode tag & Trojan Source smuggling, leaked secrets, and SARIF 2.1.0 output
- 🌐 **[`verified-dns-rs` Live WASM Playground](https://meerlinconrad-ops.github.io/verified-dns-rs/)** — Test RFC 1035 DNS compression-pointer loops (**CWE-835**) & OOB reads (**CWE-125**) side-by-side against legacy C
- 🔏 **[`verified-asn1-rs` Live WASM Playground](https://meerlinconrad-ops.github.io/verified-asn1-rs/)** — Test X.509 / ASN.1 DER length overflows (**CWE-190**) & BER malleability side-by-side against legacy C
- 🔐 **[`otp-verification` Live WASM Playground](https://meerlinconrad-ops.github.io/otp-verification/)** — Test Two-Time Pad Key-Reuse Attacks (**CWE-323**) & Bit-Flipping Malleability vs. Constant-Time Encrypt-then-MAC (**CWE-208**)
- 📈 **[`quant-rs` Live WASM Backtester](https://meerlinconrad-ops.github.io/quant-rs/)** — Run deterministic crypto backtests (`EmaRsiTrigger` / `TrendFilteredTrigger`, stop-loss, Binance fees) with live SVG equity curves & GRPO/LoRA JSONL export

---

### Security, Formal Verification & Quantitative Rust

| Project | Focus | Highlights |
|---|---|---|
| 🛡️ **[`agent-audit`](https://github.com/meerlinconrad-ops/agent-audit)** | **AI Agent & MCP Security Scanner (Rust CLI + GitHub Action)** | Zero-dependency `#![forbid(unsafe_code)]` binary (`v0.3.1` Homebrew + pre-built binaries, **[Reusable GitHub Action](https://github.com/meerlinconrad-ops/agent-audit/blob/main/action.yml)**, **SARIF 2.1.0**) + **[Live 60KB WASM Playground](https://meerlinconrad-ops.github.io/agent-audit/)** |
| 🌐 **[`verified-dns-rs`](https://github.com/meerlinconrad-ops/verified-dns-rs)** | **Formal Verification (Lean 4) + Rust/WASM** | 11 pure Lean 4 proofs eliminating DNS compression-pointer loops (**CWE-835**) & OOB reads (**CWE-125**) + **[Live 18KB WASM Playground](https://meerlinconrad-ops.github.io/verified-dns-rs/)** |
| 🔏 **[`verified-asn1-rs`](https://github.com/meerlinconrad-ops/verified-asn1-rs)** | **Formal Verification (Lean 4) + Rust/WASM** | 7 universal pure Lean 4 proofs eliminating **CWE-190** length overflow, **CWE-125** OOB reads & DER malleability + **[Live 17KB WASM Playground](https://meerlinconrad-ops.github.io/verified-asn1-rs/)** |
| 🔐 **[`otp-verification`](https://github.com/meerlinconrad-ops/otp-verification)** | **Lean 4 Crypto + Rust/WASM + MLX LoRA** | Shannon Perfect Secrecy, Two-Time Pad & Encrypt-then-MAC proofs + **[Live 22KB WASM Playground](https://meerlinconrad-ops.github.io/otp-verification/)** + **[`v0.2.0` MLX LoRA Weights](https://github.com/meerlinconrad-ops/otp-verification/releases/tag/v0.2.0)** |
| 📈 **[`quant-rs`](https://github.com/meerlinconrad-ops/quant-rs)** | **Deterministic Backtester & WASM Playground** | Zero-dependency `#![forbid(unsafe_code)]` `Strategy → Trigger → Action` engine with Binance fees/slippage, intrabar hard stop-loss, GRPO/LoRA trajectory export & **[Live 70KB WASM Backtester](https://meerlinconrad-ops.github.io/quant-rs/)** |

---

### Production Self-Hosted AI & Systems Engineering

| Project | Focus | Highlights |
|---|---|---|
| 🦀 **[`conrad-company-os`](https://github.com/meerlinconrad-ops/conrad-company-os)** | **Pure-Rust CRM & Workflow Engine** | 1:1 Twenty CRM + n8n DAG engine in Pure Rust (`~21 MB` RAM, SQLite WAL, GraphQL) + local Ollama Tiny-AI (`0.6B`/`270M`/`1.2B`/`1.7B`) |
| ⚡ **[`conrad-ki-4gb-showcase`](https://github.com/meerlinconrad-ops/conrad-ki-4gb-showcase)** | **4-GB-RAM Self-Hosted AI Blueprint** | Production stack with `4.3 MiB` Rust relays, Ollama `q8_0` KV-cache tuning, Qdrant RAG & n8n |
| 🔒 **[`n8n-local-ai-stack`](https://github.com/meerlinconrad-ops/n8n-local-ai-stack)** | **Zero-Egress Automation + Custom Node** | Self-hosted n8n + LiteLLM/vLLM/Ollama gateway with a dependency-free TypeScript custom node (`redactSecrets`, auth-safe retries) |

---

### Open-Source Contributions

- 🐧 **[`trifectatechfoundation/sudo-rs#1746`](https://github.com/trifectatechfoundation/sudo-rs/pull/1746)** — Example PAM configuration files for Debian/Ubuntu, Fedora, and Arch Linux (memory-safe `sudo`/`su` in Rust)

---

### Tech Stack
`Lean 4` · `Mathlib` · `Rust (#![forbid(unsafe_code)])` · `WebAssembly` · `MLX (Apple Silicon)` · `LoRA / GRPO` · `SQLite WAL` · `n8n` · `Docker` · `GitHub Actions`

🌐 [conrad-ki.com](https://conrad-ki.com)
