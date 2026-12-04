# Mateo Cafferata Pardina

**AI Verification Systems | Adversarial Agent Security | Deterministic MCP Guardrails | GPU & Runtime Performance Engineering**

Dual US/EU citizen based in Cordoba, Argentina (`UTC-3`, full US business-hour overlap with SF, NYC, Austin, and Boston). Independent technical advisor and systems engineer working with frontier AI labs, security/eval teams, and regulated startups across the USA and Argentina.

[Portfolio & Advisory Site](https://mateo627.github.io) · [LinkedIn](https://www.linkedin.com/in/mateo-cafferata) · [Email: mateocafferata4@gmail.com](mailto:mateocafferata4@gmail.com)

---

## Core Architecture Philosophy

- **Failure-Modes-First Specs:** Enumerate bypass vectors, crash states, silent downgrades, and fail-closed invariants before writing implementation code.
- **Deterministic Zero-LLM Core + Thin MCP Boundary:** Enforce static AST/SQL policy checks, compliance windows, HMAC-SHA256 human approvals, and SHA-256 receipt ledgers outside the model context window.
- **Cross-Model Separation of Duties:** Isolate generator and adversarial reviewer contexts with SHA-pinned review bundles and zero-egress sandboxes until verified convergence.
- **Anti-Goodharting Mutation Proof:** Treat test suites and LLM evals as adversarial targets; validate assertions with AST vacuous-test scanners, mutation/meta-mutation matrices, and runtime canary oracles.

---

## Open-Source Clean-Room Reference Implementations

All seven repositories below are standalone, clean-room implementations with zero proprietary client code.

| Repository | Technical Stack | What It Proves |
|---|---|---|
| [`deterministic-mcp-guardrails`](https://github.com/mateo627/deterministic-mcp-guardrails) | Stdio MCP / Zero-LLM SQL & JS Rules / HMAC-SHA256 | Sub-50 ms static SQL/JS policy gates, TCPA quiet-hours engine, timing-safe HMAC-SHA256 `PreToolUse` approvals, and append-only SHA-256 receipt ledger. |
| [`anti-goodhart-eval-verifier`](https://github.com/mateo627/anti-goodhart-eval-verifier) | AST Scanner / Mutation Engine / Runtime Canary | Detects vacuous assertions and mock drift via AST scanning, mutation + meta-mutation verification, and a 6/6 vs 1/6 runtime canary PII oracle. |
| [`cross-model-adversarial-review`](https://github.com/mateo627/cross-model-adversarial-review) | SHA-Pinned Bundles / Linux `unshare` / Windows Denybin | Cross-model separation-of-duties convergence gate paired with Linux zero-egress and Windows denybin execution sandboxes. |
| [`differential-oracle-bench`](https://github.com/mateo627/differential-oracle-bench) | Seeded Synthetic Oracle / Shrinker / Bench Harness | 50,000-case deterministic differential oracle with automatic counterexample shrinking and reproducible parity benchmarking. |
| [`gmail-mcp-safe-bridge`](https://github.com/mateo627/gmail-mcp-safe-bridge) | Zero-Dep Node.js / OAuth2 PKCE / Stdio-to-HTTP MCP | Least-privilege bridge for Official Google Gmail MCP with PKCE OAuth2 and `--mode=safe` hard-blocking 11 outbound and destructive tools. |
| [`claude-model-fallback-hooks`](https://github.com/mateo627/claude-model-fallback-hooks) | Runtime Hooks / Sub-Second Tail-Read Parser | Catches silent LLM overload model downgrades in sub-second time across 512+ MB agent transcripts without full-file scans. |
| [`node-mem-logger`](https://github.com/mateo627/node-mem-logger) | Headless Windows Telemetry Daemon | Failure-modes-first commit-memory logger that isolated an 88.6 GB Node 24 off-heap OOM bug in production-like workloads. |

---

## Verified Clean-Room Engineering Highlights

- **Adversarial AI Agent Security:** Delivered 51 security findings / 28 disclosed vulnerabilities on an open-source AI agent orchestrator, alongside least-privilege PKCE OAuth2 MCP boundary hardening.
- **GPU & TensorRT Speech Inference:** Built a native TensorRT 11.1 `W8A8` SmoothQuant Whisper pipeline achieving **225x-723x real-time** throughput (`46 ms` per 10s audio clip; `19/19` numerics guards, `236/236` E2E verification).
- **Runtime Off-Heap Memory Forensics:** Root-caused an **88.6 GB Node 24 off-heap commit-memory OOM** bug via headless Windows telemetry, driving peak memory from `53-89 GB` down to `<6 GB`.
- **Compiler Parity & Differential Benchmarking:** Executed **22x-29x Rust TypeScript checker parity** benchmarking backed by seeded synthetic differential oracles and counterexample shrinking.

---

## Technical Research

- **[Forensic Dissection: Google DeepMind *From AGI to ASI* (`arXiv:2606.12683v3`)](./research/deepmind-from-agi-to-asi-2606-12683v3-brief.md)** - Complete line-verified analysis of the 61-page v3 technical report (226 citations), forensic v1-to-v3 diff, 7-pillar research agenda, recovered Appendix B glossary, 6 first-principles structural critiques, and 4 empirical 2027-2029 falsification tests.

---

## Advisory & Contact

- **Live Portfolio & 1-Page Briefs (EN / ES):** [https://mateo627.github.io](https://mateo627.github.io)
- **LinkedIn:** [https://www.linkedin.com/in/mateo-cafferata](https://www.linkedin.com/in/mateo-cafferata)
- **Direct Email:** `mateocafferata4@gmail.com`
