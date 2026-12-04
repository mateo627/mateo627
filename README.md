# Mateo Cafferata Pardina

**Applied AI Research Engineering | AI Verification & Eval Systems | Adversarial Agent Security | Deterministic Systems Infrastructure**

Dual US/EU citizen based in Cordoba, Argentina (`UTC-3`, full US business-hour overlap with SF, NYC, Austin, and Boston). Applied AI research engineer, verification architect, and independent technical advisor focused on agent reliability, evaluation validity, adversarial security, and deterministic systems infrastructure.

[Portfolio & Advisory Site](https://mateo627.github.io) | [LinkedIn](https://www.linkedin.com/in/mateo-cafferata) | [Email: mateocafferata4@gmail.com](mailto:mateocafferata4@gmail.com)

---

## Core Engineering & Research Philosophy

- **Failure-Modes-First Specifications:** Enumerate bypass vectors, race schedules, crash states, silent model downgrades, and fail-closed invariants in `FAILURE_MODES.md` before writing implementation code.
- **Deterministic Zero-LLM Core + Thin Agent Boundary:** Keep static AST/SQL policy checks, taint tracking, compliance windows, HMAC-SHA256 human approvals, and SHA-256 receipt ledgers strictly outside the model context window.
- **Cross-Model Separation of Duties:** Isolate builder and adversarial reviewer model families with SHA-pinned review bundles and zero-egress sandboxes until verified convergence.
- **Anti-Goodharting Mutation Proof:** Treat test suites and LLM evals as adversarial targets; prove every guard with AST vacuous-test scanners, mutation/meta-mutation matrices, differential oracles, and reproducible statistical bounds.

---

## Open-Source Clean-Room Portfolio (29 Repositories, Zero External Runtime Deps)

Every repository below is a standalone, clean-room implementation built on public specifications and open-source/synthetic fixtures with automated tests, mutation proofs, `FAILURE_MODES.md`, and GitHub Actions CI.

### 1. Applied AI Research Benchmarks & Empirical Studies (Python)
| Repository | Focus | Reproducible Proof Bar |
|---|---|---|
| [`coding-agent-reliability-bench`](https://github.com/mateo627/coding-agent-reliability-bench) | Coding Agent Reliability & Evaluation Validity | 12 deterministic software tasks, mutation-verified graders, Pass@k, Wilson 95% CIs, paired McNemar tests, and technical paper (`PAPER.md`). |
| [`agent-failure-recovery-bench`](https://github.com/mateo627/agent-failure-recovery-bench) | Agentic Tool Faults & Idempotent Recovery | 24 deterministic fault scenarios across 6 failure classes (`timeout_after_commit`, mid-workflow crash, stale replay), 0 duplicate actions under checkpointed/saga policies + `PAPER.md`. |
| [`ai-engineering-telemetry-study`](https://github.com/mateo627/ai-engineering-telemetry-study) | Empirical AI Engineering Methodology | Seeded 300-task synthetic study across 3 regimes with Mann-Whitney U, bootstrap 95% CIs, rework sensitivity analysis, and technical paper (`PAPER.md`). |

### 2. AI Agent Security, Taint Tracking & Verification Harnesses
| Repository | Stack | What It Proves |
|---|---|---|
| [`agent-taint-gate`](https://github.com/mateo627/agent-taint-gate) | Node.js ESM | Per-turn monotonic taint tracking + argument-aware sink gate blocking indirect prompt injection (36 attacks: 100% -> 0% gated, 336-row truth table, 26/26 mutants). |
| [`deterministic-mcp-guardrails`](https://github.com/mateo627/deterministic-mcp-guardrails) | Node.js ESM / MCP | Zero-LLM SQL/JS static rules, TCPA quiet-hours DST engine, HMAC-SHA256 replay-protected `PreToolUse` approvals, hash-chained SHA-256 ledger, stdio MCP (22/22 mutants). |
| [`anti-goodhart-eval-verifier`](https://github.com/mateo627/anti-goodhart-eval-verifier) | Python Stdlib | AST vacuous-test scanner, mutation + meta-mutation verifier (27/27 -> 0/27 collapse proof), and runtime canary PII oracle (6/6 vs 1/6 for regex). |
| [`cross-model-adversarial-review`](https://github.com/mateo627/cross-model-adversarial-review) | Python / Shell / PS1 | SHA-pinned review bundles, cross-model family separation gate, failure-modes traceability validator, Linux `unshare`/`setpriv` zero-egress + Windows denybin. |
| [`ssrf-pinned-fetch`](https://github.com/mateo627/ssrf-pinned-fetch) | Node.js ESM | 128-bit BigInt RFC 6890 CIDR matcher (40 special ranges) + per-hop pinned DNS killing DNS-rebinding TOCTOU (451 vectors, 100k property checks, 0/50 vs 50/50 rebinding, 83/83 mutants). |
| [`agent-host-audit-kit`](https://github.com/mateo627/agent-host-audit-kit) | Python Stdlib | 7-surface STRIDE + OWASP LLM Top 10 threat-modeling kit, toy vulnerable host (7/7 recall), and dual-parser synthetic telemetry linkability analyzer (40/40 personas, 0 false links). |
| [`tripwire-ci-baseline`](https://github.com/mateo627/tripwire-ci-baseline) | Python / Actions | Reusable supply-chain CI gate catching gitignored tracked actions, merge-commit secrets, `-dev` binary spoofs, unpinned `uses:`, and prod test seams (8/8 red-team attacks caught). |

### 3. PostgreSQL, SQL Lexing, Concurrency & Database Safety
| Repository | Stack | What It Proves |
|---|---|---|
| [`scanl-ts`](https://github.com/mateo627/scanl-ts) | Node.js ESM | Single-pass linear (`/y`) SQL lexer, statement splitter, literal decoder (`E''`, `U&`, `$tag$`), and fail-closed `DO` analyzer modeled on PostgreSQL `scan.l` (83/83 tests, 36/36 mutants, O(N) on 5 MB hostile inputs). |
| [`pg-held-client-guard`](https://github.com/mateo627/pg-held-client-guard) | Node.js ESM | Guards checked-out `node-postgres` clients against unhandled `'error'` crashes on backend loss + lock-loss-safe advisory-lock migrator (5/5 red->green chaos scenarios, 10k kills, 0 exits). |
| [`pg-lockstep`](https://github.com/mateo627/pg-lockstep) | Node.js ESM | Deterministic lock-step concurrency & isolation harness (`RC`, `RR`, `SERIALIZABLE`) synchronized on lock-wait barriers with zero sleeps (180,000 runs, 0 flakes, 10/10 mutants). |
| [`authz-under-lock`](https://github.com/mateo627/authz-under-lock) | Node.js ESM | Eliminates TOCTOU in authorization by re-verifying live caller permissions under transaction locks (exhaustive 3-way race search: 0 violations vs 1,709 naive leaks). |
| [`pg-grant-lint`](https://github.com/mateo627/pg-grant-lint) | Node.js ESM / SARIF | Static PostgreSQL migration RLS, `GRANT`, `security_invoker`, and `SECURITY DEFINER` `search_path` linter emitting SARIF 2.1.0 (247/247 tests, 80/80 mutants). |
| [`pg-history-replay`](https://github.com/mateo627/pg-history-replay) | Node.js ESM | Replays `CREATE`, `ALTER FUNCTION ... SET`, and `DROP` across ordered migration folders with fail-closed `DO`-block / `EXECUTE` refusal reporting (88/88 tests, 72/72 mutants). |

### 4. Git Plumbing, Reliable Workers, Benchmarks & Packaging Infra
| Repository | Stack | What It Proves |
|---|---|---|
| [`mergetree-queue`](https://github.com/mateo627/mergetree-queue) | Node.js ESM / Git | Read-only isolated bare-repo `git merge-tree --stdin -z` conflict planner, `O(changed)` landing attestor, and `casref` atomic CAS store (0 bytes written to source repo, hostile canary neutralized, 25/25 mutants). |
| [`oidcache`](https://github.com/mateo627/oidcache) | Node.js ESM / Git | Two-tier (LRU RAM + atomic `0o600` disk) Git blob-OID linter cache scanning historical commits via `git ls-tree` with zero checkouts (650 -> 45 -> 0 lint calls, 15/15 mutants). |
| [`gitbatch`](https://github.com/mateo627/gitbatch) | Python Stdlib / Git | Persistent two-way `git cat-file --batch` pipeline + SHA-1/SHA-256 commit/tree parser + `changelog-turbo` keeping Git spawns constant (`1` vs `26` naive, 4,000 fuzz cases). |
| [`differential-oracle-bench`](https://github.com/mateo627/differential-oracle-bench) | Node.js ESM | 60,000-case seeded synthetic differential oracle with delta-debugging counterexample shrinker + SHA-256-sealed reproducible benchmark driver (4.2x / 3.7x speedup, 0 divergences). |
| [`warmslot`](https://github.com/mateo627/warmslot) | Python Stdlib | Warm test-stack snapshotter with per-file SHA-256 manifest verification + parallel N-slot atomic lease manager (50 identical cycles, 32-worker crash race, 15/15 mutants). |
| [`seapack`](https://github.com/mateo627/seapack) | Node.js ESM | Reproducible single-binary app bundle builder + multi-process supervisor with SHA-256 verified extraction, port refusal, and zero-orphan shutdown (17/17 mutants). |
| [`graphile-lifecycle`](https://github.com/mateo627/graphile-lifecycle) | Node.js ESM | Bounded graceful shutdown, 16-worker exactly-once interrupted-run reaper, schema-install refusal, and 2,000-case error-sanitization fuzz guard for Postgres job queues (24/24 mutants). |
| [`sqs-safe-redrive`](https://github.com/mateo627/sqs-safe-redrive) | Node.js ESM | Bounded SQS DLQ safe redrive with per-call `AbortSignal` deadlines, dry-run visibility restoration in `finally`, and 5,000-message fault-injection harness (0 lost, 18/18 mutants). |
| [`pdf-proof`](https://github.com/mateo627/pdf-proof) | Python Stdlib | 12-invariant PDF publication verifier + pure-Python tagged PDF fixture builder with 12-for-12 targeted mutation matrix and Playwright/veraPDF hooks. |

### 5. Personal Agent Runtime & Systems Tooling
| Repository | Stack | What It Proves |
|---|---|---|
| [`agent-harness-doctor`](https://github.com/mateo627/agent-harness-doctor) | Python Stdlib | Cross-OS (Win/macOS/Linux) multi-agent rules/skills installer & `doctor --json --fix` with atomic swap/rollback, inode-verified locking, and anti-TOCTOU symlink refusal (9/9 mutants). |
| [`gmail-mcp-safe-bridge`](https://github.com/mateo627/gmail-mcp-safe-bridge) | Node.js ESM / Python | Zero-dep stdio-to-HTTP Official Google Gmail MCP (`2025-03-26`) bridge with PKCE OAuth2 and `--mode=safe` hard-blocking 11 outbound/destructive tools. |
| [`claude-model-fallback-hooks`](https://github.com/mateo627/claude-model-fallback-hooks) | Node.js ESM | Sub-second tail-read runtime hooks (`Stop`/`SubagentStop`/`PostModelSwitch`) catching silent LLM overload downgrades in 512+ MB transcripts (23/23 E2E). |
| [`node-mem-logger`](https://github.com/mateo627/node-mem-logger) | PowerShell 5.1 | Failure-modes-first headless Windows commit-memory daemon (13 documented failure modes) that isolated an 88.6 GB Node 24 off-heap OOM bug (11/11 E2E). |

---

## Verified Clean-Room Engineering Highlights

- **Adversarial AI Agent Security:** Delivered 51 security findings / 28 disclosed vulnerabilities on an open-source AI agent orchestrator, alongside least-privilege PKCE OAuth2 MCP boundary hardening.
- **GPU & TensorRT Speech Inference:** Built a native TensorRT 11.1 `W8A8` SmoothQuant Whisper pipeline achieving **225x-723x real-time** throughput (`46 ms` per 10s audio clip; `19/19` numerics guards, `236/236` E2E verification).
- **Runtime Off-Heap Memory Forensics:** Root-caused an **88.6 GB Node 24 off-heap commit-memory OOM** bug via headless Windows telemetry, driving peak memory from `53-89 GB` down to `<6 GB`.
- **Compiler Parity & Differential Benchmarking:** Executed **22x-29x Rust TypeScript checker parity** benchmarking backed by seeded synthetic differential oracles and counterexample shrinking.

---

## Technical Research Notes

- **[Forensic Dissection: Google DeepMind *From AGI to ASI* (`arXiv:2606.12683v3`)](./research/deepmind-from-agi-to-asi-2606-12683v3-brief.md)** - Complete line-verified analysis of the 61-page v3 technical report (226 citations), forensic v1-to-v3 diff, 7-pillar research agenda, recovered Appendix B glossary, 6 first-principles structural critiques, and 4 empirical 2027-2029 falsification tests.

---

## Advisory & Contact

- **Live Portfolio & 1-Page Briefs (EN / ES):** [https://mateo627.github.io](https://mateo627.github.io)
- **LinkedIn:** [https://www.linkedin.com/in/mateo-cafferata](https://www.linkedin.com/in/mateo-cafferata)
- **Direct Email:** `mateocafferata4@gmail.com`
