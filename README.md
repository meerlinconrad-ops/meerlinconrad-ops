# Merlin Conrad

**Formal Verification (Lean 4) · Memory-Safe Rust (`#![forbid(unsafe_code)]`) · Local-AI & MLX LoRA Post-Training**

Building machine-checked security primitives that eliminate classic C/C++ vulnerability classes (CWE-120, CWE-125, CWE-190, CWE-208, CWE-244, CWE-323, CWE-835) at compile time — paired with local Apple Silicon (M1 Max 64GB) compiler-verified LoRA post-training pipelines.

---

### Flagship Open-Source Projects (100% CI Verified)

| Project | Focus | Highlights |
|---|---|---|
| 🛡️ **[`agent-audit`](https://github.com/meerlinconrad-ops/agent-audit)** | **AI Agent & MCP Security Scanner (Rust CLI)** | Zero-dependency `#![forbid(unsafe_code)]` binary auditing MCP configs, `SKILL.md` prompt injection / Unicode smuggling, leaked secrets & local AI ports (`11434`, `8080`, `5678`) with **SARIF 2.1.0** CI output |
| 🌐 **[`verified-dns-rs`](https://github.com/meerlinconrad-ops/verified-dns-rs)** | **Formal Verification (Lean 4) + Rust/WASM** | 11 pure Lean 4 proofs eliminating DNS compression-pointer loops (**CWE-835**) & OOB reads (**CWE-125**) + **[Live 18KB WASM Playground](https://meerlinconrad-ops.github.io/verified-dns-rs/)** |
| 🔏 **[`verified-asn1-rs`](https://github.com/meerlinconrad-ops/verified-asn1-rs)** | **Formal Verification (Lean 4) + Safe Rust** | 7 universal pure Lean 4 proofs eliminating **CWE-190** length overflow, **CWE-125** OOB reads & DER malleability |
| 🔐 **[`otp-verification`](https://github.com/meerlinconrad-ops/otp-verification)** | **Lean 4 Crypto + MLX LoRA Flywheel** | Shannon Perfect Secrecy, Two-Time Pad & Encrypt-then-MAC proofs + **[`v0.2.0` MLX LoRA Weights & 259-pair Verified Dataset](https://github.com/meerlinconrad-ops/otp-verification/releases/tag/v0.2.0)** |

---

### Stack
`Lean 4` · `Mathlib` · `Rust` · `WebAssembly` · `MLX (Apple Silicon)` · `LoRA / QLoRA` · `GitHub Actions`
