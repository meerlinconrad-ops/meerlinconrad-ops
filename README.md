# Merlin Conrad

**Formal Verification (Lean 4) · Memory-Safe Rust (`#![forbid(unsafe_code)]`) · Self-Hosted AI Infrastructure**

Building machine-checked security primitives that eliminate classic C/C++ vulnerability classes (CWE-120, CWE-125, CWE-190, CWE-208, CWE-244, CWE-323, CWE-835) at compile time — alongside ultra-lean Pure-Rust & local-LLM production systems running on Apple Silicon (M1 Max 64GB) and <20 €/month VPS infrastructure.

---

### Security, Formal Verification & Quantitative Rust

| Project | Focus | Highlights |
|---|---|---|
| 🛡️ **[`agent-audit`](https://github.com/meerlinconrad-ops/agent-audit)** | **AI Agent & MCP Security Scanner (Rust CLI)** | Zero-dependency `#![forbid(unsafe_code)]` binary auditing MCP configs, `SKILL.md` prompt injection / Unicode smuggling, leaked secrets & local AI ports (`11434`, `8080`, `5678`) with **SARIF 2.1.0** CI output |
| 🌐 **[`verified-dns-rs`](https://github.com/meerlinconrad-ops/verified-dns-rs)** | **Formal Verification (Lean 4) + Rust/WASM** | 11 pure Lean 4 proofs eliminating DNS compression-pointer loops (**CWE-835**) & OOB reads (**CWE-125**) + **[Live 18KB WASM Playground](https://meerlinconrad-ops.github.io/verified-dns-rs/)** |
| 🔏 **[`verified-asn1-rs`](https://github.com/meerlinconrad-ops/verified-asn1-rs)** | **Formal Verification (Lean 4) + Safe Rust** | 7 universal pure Lean 4 proofs eliminating **CWE-190** length overflow, **CWE-125** OOB reads & DER malleability |
| 🔐 **[`otp-verification`](https://github.com/meerlinconrad-ops/otp-verification)** | **Lean 4 Crypto + MLX LoRA Flywheel** | Shannon Perfect Secrecy, Two-Time Pad & Encrypt-then-MAC proofs + **[`v0.2.0` MLX LoRA Weights & 259-pair Verified Dataset](https://github.com/meerlinconrad-ops/otp-verification/releases/tag/v0.2.0)** |
| 📈 **[`quant-rs`](https://github.com/meerlinconrad-ops/quant-rs)** | **Deterministic Backtester & Regime Bridge** | Zero-dependency `#![forbid(unsafe_code)]` `Strategy → Trigger → Action` engine with Binance fees/slippage, intrabar hard stop-loss & GRPO/LoRA trajectory export |

---

### Production Self-Hosted AI & Systems Engineering

| Project | Focus | Highlights |
|---|---|---|
| 🦀 **[`conrad-company-os`](https://github.com/meerlinconrad-ops/conrad-company-os)** | **Pure-Rust CRM & Workflow Engine** | 1:1 Twenty CRM + n8n DAG engine in Pure Rust (`~21 MB` RAM, SQLite WAL, GraphQL) + local Ollama Tiny-AI (`0.6B`/`270M`/`1.2B`/`1.7B`) |
| ⚡ **[`conrad-ki-4gb-showcase`](https://github.com/meerlinconrad-ops/conrad-ki-4gb-showcase)** | **4-GB-RAM Self-Hosted AI Blueprint** | Production stack with `4.3 MiB` Rust relays, Ollama `q8_0` KV-cache tuning, Qdrant RAG & n8n |
| 🔒 **[`n8n-local-ai-stack`](https://github.com/meerlinconrad-ops/n8n-local-ai-stack)** | **Zero-Egress Automation + Custom Node** | Self-hosted n8n + LiteLLM/vLLM/Ollama gateway with a dependency-free TypeScript custom node (`redactSecrets`, auth-safe retries) |

---

### Tech Stack
`Lean 4` · `Mathlib` · `Rust (#![forbid(unsafe_code)])` · `WebAssembly` · `MLX (Apple Silicon)` · `LoRA / GRPO` · `SQLite WAL` · `n8n` · `Docker` · `GitHub Actions`

🌐 [conrad-ki.com](https://conrad-ki.com)
