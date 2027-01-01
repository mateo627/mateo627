# Mateo Cafferata Pardina

I train language models and build systems in Python, TypeScript and PostgreSQL. Here you can [compare proofs from my Lean 4 prover](https://mateocaff.com/notes/four-loops.html) or [try to recover a failed payment](https://mateocaff.com/notes/checkout.html) without charging the customer twice.

I’m moving from Córdoba, Argentina, to the US and available for full-time roles from January 19, 2027. I’m a US and EU citizen and can work in the US without sponsorship.

[Portfolio](https://mateocaff.com/) · [RESUME (PDF)](https://mateocaff.com/Mateo-Cafferata-CV-en.pdf) · [LinkedIn](https://www.linkedin.com/in/mateo-cafferata) · [Email](mailto:mateocafferata4@gmail.com)

## Why I turned down a higher score

I tested 1,891 ways to score answers from EI3, my 1.5B-parameter model. I chose one using 2,067 development questions. On 12,428 evaluation questions, it got **19 more right** than the previous rule. That small gain hid 2,665 changed answers.

[![One mark per changed answer. The new rule corrected 840 mistakes, switched between wrong options 1,004 times and lost 821 correct answers. Open the track tables.](./research/ei3.svg)](https://github.com/mateo627/ai-research-pretraining-datasets/blob/bda2369f9c22b8d31354a3049913f8af84cf95e1/docs/ei3/TRACKS.md)

I kept the simpler rule. It needed fewer model calls and the net change went from −16 on one split to +35 on the other.

Try [college physics](https://mateocaff.com/notes/ei3.html#pair=prior%3Aselected&split=all&track=mmlu_college_physics). Both rules scored 28 out of 68. Can you account for the 20 answers that changed?

[Try the interactive plot](https://mateocaff.com/notes/ei3.html) · [Compare all 54 tracks](https://github.com/mateo627/ai-research-pretraining-datasets/blob/bda2369f9c22b8d31354a3049913f8af84cf95e1/docs/ei3/TRACKS.md) · [Read the study](https://github.com/mateo627/ai-research-pretraining-datasets/tree/bda2369f9c22b8d31354a3049913f8af84cf95e1/docs/ei3)

<details>
<summary>Download the data and check the result</summary>

[Offline HTML file](https://github.com/mateo627/ai-research-pretraining-datasets/blob/bda2369f9c22b8d31354a3049913f8af84cf95e1/docs/ei3/index.html) · [Paired counts](https://github.com/mateo627/ai-research-pretraining-datasets/blob/bda2369f9c22b8d31354a3049913f8af84cf95e1/docs/ei3/choices.csv) · [Recompute the results](https://github.com/mateo627/ai-research-pretraining-datasets/blob/bda2369f9c22b8d31354a3049913f8af84cf95e1/scripts/check_ei3.py)

</details>

## Experiments you can try

### Models and proofs

- [Compare two samplers](https://mateocaff.com/notes/sampler.html). The same prover solved four problems in one run and seven in another. Only two wins carried over. [Check the counts](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/SAMPLER_AUDIT.md) or [see the tests](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/f02_recurrent/tests/test_sampling_parity.py).
- [Compare Lean proofs](https://mateocaff.com/notes/four-loops.html). Four loops led 37 to 36 on the first try. With up to four attempts, two loops led 51 to 47. [Reproduce it](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/FOUR_LOOPS.md).
- [Swap a model signal](https://mateocaff.com/#experiment). The model could read both the gate and the lamp. Only the gate changed its decision.

### Systems under stress

- [Retry a payment](https://mateocaff.com/notes/checkout.html). With duplicate protection off, checking first recovered all 120 simulations. Retrying from a checkpoint recovered 31. [Replay the faults in code](https://github.com/mateo627/agent-failure-recovery-bench).
- [Count two page views](https://mateocaff.com/notes/counter.html). Both transactions commit, but only one view counts. Move the lock to the read or [try both schedules in PostgreSQL](https://github.com/mateo627/pg-lockstep/blob/main/docs/counter.md) with [pg-lockstep](https://github.com/mateo627/pg-lockstep).
- [Test an agent’s code](https://mateocaff.com/notes/weak-test.html). Two policies each passed 102 of 180 simulations. Stricter checks accepted 16 and 57. [Run the benchmark](https://github.com/mateo627/coding-agent-reliability-bench).

<details>
<summary>Read the sampler, gate and Lean studies</summary>

### How many proofs carried over?

[![The same frozen model solved four problems in one run and seven in another. Two problems overlapped. Inspect all nine Lean problems.](./research/sampler.svg)](https://mateocaff.com/notes/sampler.html)

The same frozen model solved 4 of 327 problems in one run and 7 in another. Only two wins carried over. I found differences in sampling, batch size and seeding. Both evaluation paths now use a shared sampler.

### What can a model read, and what does it use?

[![In a five-tile model, the gate swap changed 9,600 of 9,600 movement predictions. The lamp swap changed none. Open the interactive experiment.](./research/gate.svg)](https://mateocaff.com/#experiment)

In this five-tile world, a gate controls movement. The lamp has no effect. I could recover both signals with a linear probe in all 15 small RECUR models. Swapping each signal inside a frozen model showed which one controlled the prediction.

The gate changed every decision. The lamp changed none. Random perturbations of the same size changed 21.5% on average. These synthetic trials reuse scenes and donors, so the 9,600 swaps per signal describe coverage.

[Replay the prediction](https://mateocaff.com/#experiment) · [Inspect the interventions](https://mateocaff.com/notes/gate.html#play) · [Download the lab (ZIP)](https://github.com/mateo627/ai-research-pretraining-datasets/raw/refs/heads/main/research/recur/2026-12-14/packages/RECUR-Gate-Lab.zip)

### Did the Lean 4 prover learn new proofs?

I trained [F01, a Qwen2.5-1.5B prover](https://github.com/mateo627/ai-research-pretraining-datasets), on one NVIDIA B200. The pipeline included continued pretraining, 1.337 billion supervised fine-tuning tokens and three rounds of expert iteration over 197,448 verified candidates.

| miniF2F-v2s, 244 statements | First attempt | Up to four attempts |
|---|---:|---:|
| First iteration | 27 | 40 |
| Second iteration | 32 | 42 |
| Third iteration | 35 | 45 |

Across training, the four-attempt count rose from **2 to 45**. Of the 45, 40 were `mathd_*` problems and none were Olympiad problems. The [first-try comparison](https://mateocaff.com/notes/results.html#from=ei1&to=ei3&scope=changed&mode=greedy) shows nine gains and one loss between the first and third iterations. Seven gains had already appeared in the first round’s samples.

I also found a `by_elab` verifier escape in an experimental checker, 334.58× oversampling and a BF16 cross-entropy summation deadband. I withheld the recurrent improvement claim because the sampling settings differed and the comparison was inconclusive (`p = 0.1094`).

[Check all nine runs offline](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/LEAN_EVALUATION.md) · [Download the evaluation](https://github.com/mateo627/ai-research-pretraining-datasets/releases/tag/lean-eval-v1.0.0) · [Read the training and verification report](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/EXPERIMENTS_REPORT.md)

### When should a prover stop?

Lean checked 3,744 generated proofs for RJ-03B/C, two per statement. The task was to pick the shorter proof. On a 384-case synthetic panel, the recurrent model picked it 144 times after exactly 16 steps and 384 times with early stopping. A fixed rule and a value-only model also scored 384. That leaves the contribution of latent prediction unresolved.

[Explore the earlier loop audit](https://mateocaff.com/notes/loops.html) · [Run RJ-03B and RJ-03C](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/recur/rj03bc/README.md) · [Compare the controls](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/research/recur/2026-12-14/records/RJ03BC-REPORT.md#L8-L28)

</details>

## Open-source work

- [Acme invoice review](https://github.com/mateo627/acme-invoice-review) reconciles duplicate invoices, checks inventory and records mock payments offline.
- [OLED Engine](https://github.com/mateo627/OLED-Engine) lets Windows users dim idle regions independently across multiple monitors.
- [My research lab](https://github.com/mateo627/ai-research-pretraining-datasets) includes Lean 4 training runs, causal interventions in 15 small models and the EI3 results.

<details>
<summary>Evaluation and reproducibility (5)</summary>

- [anti-goodhart-eval-verifier](https://github.com/mateo627/anti-goodhart-eval-verifier) injects 27 defects into sample code to verify test suite sensitivity.
- [ai-engineering-telemetry-study](https://github.com/mateo627/ai-engineering-telemetry-study) measures how rework shifts workflow conclusions across 300 synthetic tasks.
- [differential-oracle-bench](https://github.com/mateo627/differential-oracle-bench) shrinks differential discrepancies into minimal counterexamples.
- [cross-model-adversarial-review](https://github.com/mateo627/cross-model-adversarial-review) separates implementation and review across model families on pinned revisions.
- [pdf-proof](https://github.com/mateo627/pdf-proof) verifies 12 publication invariants against deliberately altered PDFs.

</details>

<details>
<summary>Agent controls and security (8)</summary>

- [deterministic-mcp-guardrails](https://github.com/mateo627/deterministic-mcp-guardrails) checks SQL and JavaScript outside the model, enforces quiet hours and verifies approvals with HMAC-SHA256.
- [agent-taint-gate](https://github.com/mateo627/agent-taint-gate) tracks untrusted input across tool calls to block indirect prompt injection.
- [ssrf-pinned-fetch](https://github.com/mateo627/ssrf-pinned-fetch) pins each HTTP connection to a verified IP across redirects.
- [agent-host-audit-kit](https://github.com/mateo627/agent-host-audit-kit) checks seven areas of agent host isolation and telemetry privacy.
- [tripwire-ci-baseline](https://github.com/mateo627/tripwire-ci-baseline) scans GitHub Actions workflows for exposed secrets and build-tool changes.
- [agent-harness-doctor](https://github.com/mateo627/agent-harness-doctor) validates and repairs agent configurations across OSes with rollback.
- [gmail-mcp-safe-bridge](https://github.com/mateo627/gmail-mcp-safe-bridge) restricts 11 sensitive outbound Gmail MCP operations in safe mode.
- [claude-model-fallback-hooks](https://github.com/mateo627/claude-model-fallback-hooks) detects silent model switches in large JSONL agent logs.

</details>

<details>
<summary>PostgreSQL and concurrent jobs (7)</summary>

- [scanl-ts](https://github.com/mateo627/scanl-ts) splits PostgreSQL statements in one pass while preserving dollar-quoted strings and function bodies.
- [pg-held-client-guard](https://github.com/mateo627/pg-held-client-guard) handles dropped PostgreSQL connections (verified across 1,000 simulated kills) without crashing Node.
- [authz-under-lock](https://github.com/mateo627/authz-under-lock) rechecks permissions inside row-locked transactions to prevent stale authorization.
- [pg-grant-lint](https://github.com/mateo627/pg-grant-lint) flags risky PostgreSQL grants and row-level security policies before migration.
- [pg-history-replay](https://github.com/mateo627/pg-history-replay) replays migrations in order to reconstruct function configuration drift.
- [graphile-lifecycle](https://github.com/mateo627/graphile-lifecycle) coordinates worker shutdown and recovers interrupted jobs across 16 workers.
- [sqs-safe-redrive](https://github.com/mateo627/sqs-safe-redrive) replays dead-letter queues with deadlines across 5,000 fault-injected messages.

</details>

<details>
<summary>Git, build tools and runtime diagnostics (6)</summary>

- [node-mem-logger](https://github.com/mateo627/node-mem-logger) tracks Windows commit memory to diagnose off-heap growth in Node.js.
- [mergetree-queue](https://github.com/mateo627/mergetree-queue) predicts Git merge conflicts without writing to the repository.
- [oidcache](https://github.com/mateo627/oidcache) caches static analysis results by Git blob OID across commits.
- [gitbatch](https://github.com/mateo627/gitbatch) reads Git objects through a persistent batch pipe.
- [warmslot](https://github.com/mateo627/warmslot) leases verified test environments exclusively to parallel workers.
- [seapack](https://github.com/mateo627/seapack) packages single-binary apps and verifies extracted files before launch.

</details>

[Research](https://mateocaff.com/#projects=research) · [Security](https://mateocaff.com/#projects=security) · [Databases](https://mateocaff.com/#projects=postgres) · [Infrastructure](https://mateocaff.com/#projects=infra) · [Tools](https://mateocaff.com/#projects=tooling) · [32 projects on my site](https://mateocaff.com/#projects=all&show=all)

## Experience

**Independent AI research and systems engineering** · 2026 to present

I train and audit Lean 4 provers. My other projects cover evaluation, fault recovery, PostgreSQL concurrency and agent controls.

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
