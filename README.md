# Merlin Conrad

**Formal Verification (Lean 4) · Memory-Safe Rust (`#![forbid(unsafe_code)]`) · Local-AI & MLX LoRA Post-Training**

Building machine-checked security primitives that eliminate classic C/C++ vulnerability classes (CWE-120, CWE-125, CWE-190, CWE-208, CWE-244, CWE-323, CWE-835) at compile time — paired with local Apple Silicon (M1 Max 64GB) compiler-verified LoRA post-training pipelines.

---

### Flagship Open-Source Projects (100% CI Verified, 0 `sorry`)

| Project | Formal Verification (Lean 4) | Safe Rust & Live Demo |
|---|---|---|
| 🌐 **[`verified-dns-rs`](https://github.com/meerlinconrad-ops/verified-dns-rs)** | 11 pure Lean 4 proofs eliminating DNS compression-pointer infinite loops (**CWE-835**) & OOB reads (**CWE-125**) | `#![forbid(unsafe_code)]` RFC 1035 parser + **[Live 18KB WASM Playground](https://meerlinconrad-ops.github.io/verified-dns-rs/)** |
| 🔏 **[`verified-asn1-rs`](https://github.com/meerlinconrad-ops/verified-asn1-rs)** | 7 universal pure Lean 4 proofs eliminating **CWE-190** length overflow, **CWE-125** OOB reads & DER malleability | `#![forbid(unsafe_code)]` canonical ASN.1 DER TLV parser |
| 🔐 **[`otp-verification`](https://github.com/meerlinconrad-ops/otp-verification)** | Lean 4 + Mathlib v4.35 proofs of Shannon Perfect Secrecy, Two-Time Pad attacks, Malleability & Encrypt-then-MAC | Affine single-use `OneTimeKey<L>` Rust crate + **[`v0.2.0` MLX LoRA Weights & 259-pair Verified Dataset](https://github.com/meerlinconrad-ops/otp-verification/releases/tag/v0.2.0)** |

---

### Stack
`Lean 4` · `Mathlib` · `Rust` · `WebAssembly` · `MLX (Apple Silicon)` · `LoRA / QLoRA` · `GitHub Actions`
