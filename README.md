# Mateo Cafferata Pardina

I build verification-first AI and backend systems in Python, TypeScript and PostgreSQL. I am currently based in Cordoba, Argentina, hold dual US and EU citizenship (no US sponsorship required), and am relocating full-time to the United States for engineering roles starting January 19, 2027.

[Website and live experiment](https://mateocaff.com) |
[CV (PDF)](https://mateocaff.com/Mateo-Cafferata-CV-en.pdf) |
[LinkedIn](https://www.linkedin.com/in/mateo-cafferata) |
[Email](mailto:mateocafferata4@gmail.com)

## Experience

- **AI Solutions Engineer, Delcon USA** (Remote contract, July 6 to December 2, 2026): Worked with a small product and engineering team on OpenChair, supporting regulated blood-banking donor recruitment and engagement. Built and maintained production AI integrations focused on traceable releases, data integrity and uptime.
- **AI Strategist, Eguia Marcas y Patentes** (Cordoba, January to June 2026): Automated trademark monitoring on internal infrastructure and benchmarked automated search rankings against professional human searches. Automated electronic invoicing, bank reconciliation and a searchable pipeline of 260+ prospective clients from daily public filings.
- **Operations and Market Research Intern, Goodies S.A.** (Cordoba, July to December 2024): Led warehouse reporting digitization and built a Power BI operational dashboard adopted daily and weekly by three managers; tracked cross-retailer pricing and assortment.
- **Process Improvement Intern, Centro de Iniciativa Urbana** (Cordoba, March to June 2024): Mapped cross-team workflows, wrote SOPs and training guides, and automated recurring operational reports in Python.
- **Independent AI Research and Systems Engineering** (2026 to present): Single-B200 Lean 4 post-training and verifier forensics, causal activation-patching experiments, and 29 standalone clean-room repositories for evaluation integrity, fault recovery, PostgreSQL concurrency and outside-context guardrails.

## Selected research findings (with explicit experimental bounds)

### What does a model read vs what does it use?
In a 5-tile synthetic grid, a gate controls movement while a nearby lamp has no effect. Both signals were linearly decodable across all 15 small JEPA models. Swapping the gate activation changed movement predictions in **9,600 of 9,600** trials; swapping the lamp changed **0 of 9,600**; equal-magnitude random perturbations changed **21.5%** on average. Trials reuse states and donors in a synthetic environment.

[Try the gate experiment](https://mateocaff.com/#experiment) |
[Inspect the interventions](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/research/recur-jepa/2026-12-14/reports/JEPA-Gate-Study.html#L33-L68) |
[Download the lab (ZIP)](https://github.com/mateo627/ai-research-pretraining-datasets/raw/refs/heads/main/research/recur-jepa/2026-12-14/packages/JEPA-Gate-Lab.zip)

### Did the Lean 4 prover learn new proofs?
I trained [F01, a Qwen2.5-1.5B Lean 4 prover](https://github.com/mateo627/ai-research-pretraining-datasets), on one NVIDIA B200 (CPT, 1.337B-token SFT and three rounds of expert iteration across 197,448 verified candidates). On 244 miniF2F-v2s problems, solves in up to 4 attempts rose from **2 to 45** (40/45 `mathd_*`, 0 Olympiad), and first-attempt solves rose from **27 to 35** between EI1 and EI3 (with 7 of 9 new first-attempt wins already solved by earlier EI1 sampling). Forensic post-mortems isolated a `by_elab` verifier escape in an experimental checker, 334.58x oversampling, a BF16 cross-entropy summation deadband, and led me to withhold a recurrent improvement claim (`p = 0.1094` NS, plus a `top_k` sampler confounder).

[Recompute the results](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/RECUR_RSI_FEEDBACK.md#L42-L88) |
[Read the training and verification report](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/EXPERIMENTS_REPORT.md)

### When should a prover stop early?
In `RJ-03B/C`, Lean checked 3,744 generated proofs (two per statement). On 384 paired synthetic cases, a recurrent model picked the shorter proof 144 times at step 16 and 384 times with early stopping. A fixed rule and a value-only model also reached 384, leaving the contribution of latent prediction unresolved.

[Run RJ-03B and RJ-03C](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/recur_jepa/rj03bc/README.md) |
[Compare the controls](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/research/recur-jepa/2026-12-14/records/RJ03BC-REPORT.md#L8-L28)

## Education, talks and writing

- **Engineering in Innovation and Development**, Universidad Empresarial Siglo 21, Argentina (completed July 28, 2025; 64 passed subjects).
- **Data Engineering training**, ICARO and Universidad Nacional de Cordoba (2025).
- **Conference paper presentation, UCEMA (April 2026):** [El desplazamiento laboral por AGI](https://ucema.edu.ar/evento/desplazamiento-laboral-por-agi), comparing AI exposure across economies with different mixes of cognitive, physical and hybrid work.
- **Technical review:** [Comparison of Google DeepMind's From AGI to ASI (v1 vs v3)](./research/deepmind-from-agi-to-asi-2606-12683v3-brief.md) with four falsifiable tests for 2027 to 2029.
- **Languages:** Native Spanish and advanced English (Cambridge C1 Advanced, 2019).

## Open-source repositories (30 public code repos)

### Flagship verification, fault-recovery and database repositories
- [ai-research-pretraining-datasets](https://github.com/mateo627/ai-research-pretraining-datasets): Single-B200 Lean 4 training pipeline, audit report and 15-model JEPA causal-swap records.
- [coding-agent-reliability-bench](https://github.com/mateo627/coding-agent-reliability-bench): Compares pass rates (`102/180` tie) against mutation-checked verification (`16` vs `57`) across simulated coding policies.
- [agent-failure-recovery-bench](https://github.com/mateo627/agent-failure-recovery-bench): Compares checkpoint retries (`31/120`) vs verify-before-act recovery (`120/120`) across 24 simulated tool faults.
- [deterministic-mcp-guardrails](https://github.com/mateo627/deterministic-mcp-guardrails): Outside-context SQL/JS checks, quiet-hours enforcement and HMAC-SHA256 approvals.
- [agent-taint-gate](https://github.com/mateo627/agent-taint-gate): Monotonic taint tracking across tool boundaries to stop indirect prompt injection.
- [pg-lockstep](https://github.com/mateo627/pg-lockstep): Reproduces concurrent PostgreSQL transaction schedules via lock-wait barriers without sleeps.

<details>
<summary>All 24 additional clean-room repositories</summary>

- [anti-goodhart-eval-verifier](https://github.com/mateo627/anti-goodhart-eval-verifier): Injects 27 defects into sample code to verify test suite sensitivity.
- [ai-engineering-telemetry-study](https://github.com/mateo627/ai-engineering-telemetry-study): Measures how rework shifts workflow conclusions across 300 synthetic tasks.
- [differential-oracle-bench](https://github.com/mateo627/differential-oracle-bench): Shrinks differential discrepancies into minimal counterexamples.
- [cross-model-adversarial-review](https://github.com/mateo627/cross-model-adversarial-review): Separates implementation and review across model families on pinned revisions.
- [ssrf-pinned-fetch](https://github.com/mateo627/ssrf-pinned-fetch): Pins each HTTP connection to a verified IP across redirects.
- [agent-host-audit-kit](https://github.com/mateo627/agent-host-audit-kit): Checks seven areas of agent host isolation and telemetry privacy.
- [tripwire-ci-baseline](https://github.com/mateo627/tripwire-ci-baseline): Scans GitHub Actions workflows for exposed secrets and build-tool changes.
- [agent-harness-doctor](https://github.com/mateo627/agent-harness-doctor): Validates and repairs agent configurations across OSes with rollback.
- [gmail-mcp-safe-bridge](https://github.com/mateo627/gmail-mcp-safe-bridge): Restricts 11 sensitive outbound Gmail MCP operations in safe mode.
- [claude-model-fallback-hooks](https://github.com/mateo627/claude-model-fallback-hooks): Detects silent model switches in large JSONL agent logs.
- [node-mem-logger](https://github.com/mateo627/node-mem-logger): Tracks Windows commit memory to diagnose off-heap growth in Node.js.
- [scanl-ts](https://github.com/mateo627/scanl-ts): Linear-pass PostgreSQL statement splitter preserving dollar-quoted strings and function bodies.
- [pg-held-client-guard](https://github.com/mateo627/pg-held-client-guard): Handles dropped PostgreSQL connections (verified across 1,000 simulated kills) without crashing Node.
- [authz-under-lock](https://github.com/mateo627/authz-under-lock): Rechecks permissions inside row-locked transactions to prevent stale authorization.
- [pg-grant-lint](https://github.com/mateo627/pg-grant-lint): Flags risky PostgreSQL grants and row-level security policies before migration.
- [pg-history-replay](https://github.com/mateo627/pg-history-replay): Replays migrations in order to reconstruct function configuration drift.
- [mergetree-queue](https://github.com/mateo627/mergetree-queue): Predicts Git merge conflicts without writing to the repository.
- [oidcache](https://github.com/mateo627/oidcache): Caches static analysis results by Git blob OID across commits.
- [gitbatch](https://github.com/mateo627/gitbatch): Reads Git objects through a persistent batch pipe.
- [warmslot](https://github.com/mateo627/warmslot): Leases verified test environments exclusively to parallel workers.
- [seapack](https://github.com/mateo627/seapack): Packages single-binary apps and verifies extracted files before launch.
- [graphile-lifecycle](https://github.com/mateo627/graphile-lifecycle): Coordinates worker shutdown and recovers interrupted jobs across 16 workers.
- [sqs-safe-redrive](https://github.com/mateo627/sqs-safe-redrive): Replays dead-letter queues with deadlines across 5,000 fault-injected messages.
- [pdf-proof](https://github.com/mateo627/pdf-proof): Verifies 12 publication invariants against deliberately altered PDFs.

</details>
