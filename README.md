# Mateo Cafferata Pardina

I build AI and backend systems in Python, TypeScript and PostgreSQL. I trained a Lean 4 prover on one NVIDIA B200 and built tools to check which gains held up.

I’m moving from Córdoba, Argentina, to the US and available for full-time roles from January 19, 2027. I’m a US and EU citizen and can work in the US without sponsorship.

[Portfolio](https://mateocaff.com/) &nbsp; / &nbsp; [CV (PDF)](https://mateocaff.com/Mateo-Cafferata-CV-en.pdf) &nbsp; / &nbsp; [LinkedIn](https://www.linkedin.com/in/mateo-cafferata) &nbsp; / &nbsp; [Email](mailto:mateocafferata4@gmail.com)

## [Did the model improve?](https://mateocaff.com/notes/sampler.html)

[![The same frozen model solved four problems in one run and seven in another. Two problems overlapped. Inspect all nine Lean problems.](./research/sampler.svg)](https://mateocaff.com/notes/sampler.html)

The same frozen model solved 4 of 327 problems in one run and 7 in another. Only two wins carried over. I found differences in sampling, batch size and seeding. Both evaluation paths now use a shared sampler.

[Try it](https://mateocaff.com/notes/sampler.html) &nbsp; / &nbsp; [Check the counts](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/SAMPLER_AUDIT.md) &nbsp; / &nbsp; [See the tests](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/f02_recurrent/tests/test_sampling_parity.py)

## More demos

- [Compare Lean proofs](https://mateocaff.com/notes/four-loops.html). Four loops led 37 to 36 on the first try. With up to four attempts, two loops led 51 to 47. [Reproduce it](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/FOUR_LOOPS.md).
- [Swap a model signal](https://mateocaff.com/#experiment). The model could read both the gate and the lamp. Only the gate changed its decision.
- [Test an agent’s code](https://mateocaff.com/notes/weak-test.html). Two policies each passed 102 of 180 simulations. Stricter checks accepted 16 and 57.
- [Count two page views](https://mateocaff.com/notes/counter.html). Both transactions commit. Moving the lock to the read changes the count from 1 to 2.
- [Retry a payment](https://mateocaff.com/notes/checkout.html). Without duplicate protection, retries recovered in 31 of 120 simulations. Checking first worked in all 120.

<details>
<summary>Research findings and limitations from the gate, Lean 4 and early stopping experiments</summary>

## What can a model read, and what does it use?

[![In a five-tile model, the gate swap changed 9,600 of 9,600 movement predictions. The lamp swap changed none. Open the interactive experiment.](./research/gate.svg)](https://mateocaff.com/#experiment)

In this five-tile world, a gate controls movement. The lamp has no effect. I could recover both signals with a linear probe in all 15 small RECUR models. Swapping each signal inside a frozen model showed which one controlled the prediction.

The gate changed every decision. The lamp changed none. Random perturbations of the same size changed 21.5% on average. These synthetic trials reuse scenes and donors, so the 9,600 swaps per signal describe coverage.

[Replay the prediction](https://mateocaff.com/#experiment) &nbsp; / &nbsp; [Inspect the interventions](https://mateocaff.com/notes/gate.html#play) &nbsp; / &nbsp; [Download the lab (ZIP)](https://github.com/mateo627/ai-research-pretraining-datasets/raw/refs/heads/main/research/recur/2026-12-14/packages/RECUR-Gate-Lab.zip)

## Did the Lean 4 prover learn new proofs?

I trained [F01, a Qwen2.5-1.5B prover](https://github.com/mateo627/ai-research-pretraining-datasets), on one NVIDIA B200. The pipeline included continued pretraining, 1.337 billion supervised fine-tuning tokens and three rounds of expert iteration over 197,448 verified candidates.

| miniF2F-v2s, 244 statements | First attempt | Up to four attempts |
|---|---:|---:|
| First iteration | 27 | 40 |
| Second iteration | 32 | 42 |
| Third iteration | 35 | 45 |

Across training, the four-attempt count rose from **2 to 45**. Of the 45, 40 were `mathd_*` problems and none were Olympiad problems. The [first-try comparison](https://mateocaff.com/notes/results.html#from=ei1&to=ei3&scope=changed&mode=greedy) shows nine gains and one loss between the first and third iterations. Seven gains had already appeared in the first round’s samples.

I also found a `by_elab` verifier escape in an experimental checker, 334.58× oversampling and a BF16 cross-entropy summation deadband. I withheld the recurrent improvement claim because the sampling settings differed and the comparison was inconclusive (`p = 0.1094`).

[Check all nine runs offline](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/LEAN_EVALUATION.md) &nbsp; / &nbsp; [Download the evaluation](https://github.com/mateo627/ai-research-pretraining-datasets/releases/tag/lean-eval-v1.0.0) &nbsp; / &nbsp; [Read the training and verification report](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/EXPERIMENTS_REPORT.md)

## When should a prover stop?

Lean checked 3,744 generated proofs for RJ-03B/C, two per statement. The task was to pick the shorter proof. On a 384-case synthetic panel, the recurrent model picked it 144 times after exactly 16 steps and 384 times with early stopping. A fixed rule and a value-only model also scored 384. That leaves the contribution of latent prediction unresolved.

[Explore the earlier loop audit](https://mateocaff.com/notes/loops.html) &nbsp; / &nbsp; [Run RJ-03B and RJ-03C](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/recur/rj03bc/README.md) &nbsp; / &nbsp; [Compare the controls](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/research/recur/2026-12-14/records/RJ03BC-REPORT.md#L8-L28)

</details>

## Open-source work

[Research](https://mateocaff.com/#projects=research) &nbsp; / &nbsp; [Security](https://mateocaff.com/#projects=security) &nbsp; / &nbsp; [Databases](https://mateocaff.com/#projects=postgres) &nbsp; / &nbsp; [Infrastructure](https://mateocaff.com/#projects=infra) &nbsp; / &nbsp; [Tools](https://mateocaff.com/#projects=tooling) &nbsp; / &nbsp; [All 30 projects](https://mateocaff.com/#projects=all&show=all)

- [ai-research-pretraining-datasets](https://github.com/mateo627/ai-research-pretraining-datasets) — Single-B200 Lean 4 training pipeline, audit report and 15-model RECUR causal-swap records.
- [pg-lockstep](https://github.com/mateo627/pg-lockstep) — [Step through a lost update](https://mateocaff.com/notes/counter.html) or [try both schedules in PostgreSQL](https://github.com/mateo627/pg-lockstep/blob/main/docs/counter.md).
- [coding-agent-reliability-bench](https://github.com/mateo627/coding-agent-reliability-bench) — Measures which bugs survive a passing test suite.
- [agent-failure-recovery-bench](https://github.com/mateo627/agent-failure-recovery-bench) — Replays payment faults and tracks duplicate charges and recovery costs.
- [deterministic-mcp-guardrails](https://github.com/mateo627/deterministic-mcp-guardrails) — Outside-context SQL/JS checks, quiet-hours enforcement and HMAC-SHA256 approvals.
- [agent-taint-gate](https://github.com/mateo627/agent-taint-gate) — Monotonic taint tracking across tool boundaries to stop indirect prompt injection.

<details>
<summary>Browse 24 more repositories</summary>

- [anti-goodhart-eval-verifier](https://github.com/mateo627/anti-goodhart-eval-verifier) — Injects 27 defects into sample code to verify test suite sensitivity.
- [ai-engineering-telemetry-study](https://github.com/mateo627/ai-engineering-telemetry-study) — Measures how rework shifts workflow conclusions across 300 synthetic tasks.
- [differential-oracle-bench](https://github.com/mateo627/differential-oracle-bench) — Shrinks differential discrepancies into minimal counterexamples.
- [cross-model-adversarial-review](https://github.com/mateo627/cross-model-adversarial-review) — Separates implementation and review across model families on pinned revisions.
- [ssrf-pinned-fetch](https://github.com/mateo627/ssrf-pinned-fetch) — Pins each HTTP connection to a verified IP across redirects.
- [agent-host-audit-kit](https://github.com/mateo627/agent-host-audit-kit) — Checks seven areas of agent host isolation and telemetry privacy.
- [tripwire-ci-baseline](https://github.com/mateo627/tripwire-ci-baseline) — Scans GitHub Actions workflows for exposed secrets and build-tool changes.
- [agent-harness-doctor](https://github.com/mateo627/agent-harness-doctor) — Validates and repairs agent configurations across OSes with rollback.
- [gmail-mcp-safe-bridge](https://github.com/mateo627/gmail-mcp-safe-bridge) — Restricts 11 sensitive outbound Gmail MCP operations in safe mode.
- [claude-model-fallback-hooks](https://github.com/mateo627/claude-model-fallback-hooks) — Detects silent model switches in large JSONL agent logs.
- [node-mem-logger](https://github.com/mateo627/node-mem-logger) — Tracks Windows commit memory to diagnose off-heap growth in Node.js.
- [scanl-ts](https://github.com/mateo627/scanl-ts) — Linear-pass PostgreSQL statement splitter preserving dollar-quoted strings and function bodies.
- [pg-held-client-guard](https://github.com/mateo627/pg-held-client-guard) — Handles dropped PostgreSQL connections (verified across 1,000 simulated kills) without crashing Node.
- [authz-under-lock](https://github.com/mateo627/authz-under-lock) — Rechecks permissions inside row-locked transactions to prevent stale authorization.
- [pg-grant-lint](https://github.com/mateo627/pg-grant-lint) — Flags risky PostgreSQL grants and row-level security policies before migration.
- [pg-history-replay](https://github.com/mateo627/pg-history-replay) — Replays migrations in order to reconstruct function configuration drift.
- [mergetree-queue](https://github.com/mateo627/mergetree-queue) — Predicts Git merge conflicts without writing to the repository.
- [oidcache](https://github.com/mateo627/oidcache) — Caches static analysis results by Git blob OID across commits.
- [gitbatch](https://github.com/mateo627/gitbatch) — Reads Git objects through a persistent batch pipe.
- [warmslot](https://github.com/mateo627/warmslot) — Leases verified test environments exclusively to parallel workers.
- [seapack](https://github.com/mateo627/seapack) — Packages single-binary apps and verifies extracted files before launch.
- [graphile-lifecycle](https://github.com/mateo627/graphile-lifecycle) — Coordinates worker shutdown and recovers interrupted jobs across 16 workers.
- [sqs-safe-redrive](https://github.com/mateo627/sqs-safe-redrive) — Replays dead-letter queues with deadlines across 5,000 fault-injected messages.
- [pdf-proof](https://github.com/mateo627/pdf-proof) — Verifies 12 publication invariants against deliberately altered PDFs.

</details>

## Experience

**Independent AI research and systems engineering** · 2026 to present

I train and audit Lean 4 provers and maintain 29 other projects on evaluation, fault recovery, PostgreSQL concurrency and agent controls.

**AI Solutions Engineer at Delcon USA** · Remote contract, July 6 to December 2, 2026

I built and maintained production AI integrations for donor recruitment and engagement on the OpenChair team. My work covered traceable releases, data integrity checks and uptime in regulated blood banking.

<details>
<summary>Earlier roles at Eguia, Goodies and Centro de Iniciativa Urbana</summary>

**AI Strategist at Eguia Marcas y Patentes**  
Córdoba, January to June 2026

I automated trademark monitoring on internal infrastructure and compared search rankings with professional searches. I also automated electronic invoicing, bank reconciliation and a searchable pipeline of over 260 prospective clients from daily public filings.

**Operations and Market Research Intern at Goodies S.A.**  
Córdoba, July to December 2024

I digitized warehouse reporting and built a Power BI dashboard that three managers used for daily and weekly reviews. I also tracked pricing and assortment across retailers.

**Process Improvement Intern at Centro de Iniciativa Urbana**  
Córdoba, March to June 2024

I mapped workflows across teams, wrote operating procedures and training guides, and automated recurring reports in Python.

</details>

<details>
<summary>Education, talks, writing and languages</summary>

- I completed **Engineering in Innovation and Development** at Universidad Empresarial Siglo 21 in Argentina on July 28, 2025, with 64 subjects passed. I also trained in data engineering at ICARO and Universidad Nacional de Córdoba in 2025.
- In April 2026, I presented [El desplazamiento laboral por AGI](https://ucema.edu.ar/evento/desplazamiento-laboral-por-agi) at UCEMA. The paper compares AI exposure in economies with different mixes of cognitive, physical and hybrid work.
- I [compared two versions of Google DeepMind’s *From AGI to ASI*](./research/deepmind-from-agi-to-asi-2606-12683v3-brief.md) and proposed four tests for 2027 to 2029.
- I speak native Spanish and advanced English (Cambridge C1 Advanced, 2019).

</details>
