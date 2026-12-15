# Mateo Cafferata Pardina

I work remotely as an **AI Solutions Engineer at Delcon USA** on a contract
that began in July 2026. I build and maintain AI integrations for OpenChair,
which helps blood banks recruit and engage donors. My team needs to trace
model decisions, preserve data integrity and keep the platform running
while changes go through validation.

In my independent research, I study **mechanistic interpretability,
recursive self-improvement (RSI) and formal verification**. I train Lean 4
provers and test which internal signals shape a model's decisions.

I work from Córdoba, Argentina, and also live in Italy and the United States.

[Research and consulting](https://mateo627.github.io) /
[LinkedIn](https://www.linkedin.com/in/mateo-cafferata) /
[Email me](mailto:mateocafferata4@gmail.com)

## What does a model use to make a decision?

In a synthetic world, a gate controls movement. A nearby lamp has no
effect. I could decode both signals from all 15 small JEPA models.
Swapping the gate activation changed the movement prediction in
**9,600 of 9,600** trials. For the lamp, the count was **0 of 9,600**.
Random perturbations of the same magnitude changed it 21.5% of the time
on average. The trials reuse states and donors.

[Try the gate experiment](https://mateo627.github.io/#experiment) /
[Inspect the interventions](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/research/recur-jepa/2026-12-14/reports/JEPA-Gate-Study.html#L33-L68) /
[Download the lab](https://github.com/mateo627/ai-research-pretraining-datasets/raw/refs/heads/main/research/recur-jepa/2026-12-14/packages/JEPA-Gate-Lab.zip)

## Did the prover solve new problems?

I trained [F01, a Qwen2.5-1.5B Lean prover](https://github.com/mateo627/ai-research-pretraining-datasets),
on one NVIDIA B200. Between expert iteration rounds EI1 and EI3,
first-attempt solves rose from **27 to 35** on 244 miniF2F-v2s problems.
With up to four attempts, solves rose from **40 to 45**.

EI3 gained nine first-attempt solves and lost one. EI1 had already solved
seven of those nine by sampling. Whether updating the teacher accelerates
learning remains open. I proposed comparing updated and frozen teachers
at the same compute budget.

[Recompute the results](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/docs/RECUR_RSI_FEEDBACK.md#L42-L88) /
[Read the training and verification report](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/EXPERIMENTS_REPORT.md)

## When should a prover choose a branch?

In RECUR-JEPA, Lean checked 3,744 generated proofs, two per statement.
On 384 paired examples, a recurrent model picked the shorter proof
144 times at step 16 and all 384 times with early stopping. A fixed
rule and a value-only model also reached 384. The contribution of
latent prediction remains unresolved.

[Run RJ-03B and RJ-03C](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/recur_jepa/rj03bc/README.md) /
[Compare the controls](https://github.com/mateo627/ai-research-pretraining-datasets/blob/main/research/recur-jepa/2026-12-14/records/RJ03BC-REPORT.md#L8-L28)

## Background

Engineering in Innovation and Development, Universidad Siglo 21 (2025).
Dual US and EU citizen.

In April 2026, I presented a paper at UCEMA on employability and advanced
AI. I compared how exposed different economies are to AI depending on
how much they rely on cognitive, physical or hybrid work.

I [advise engineering teams](https://mateo627.github.io/#advisory) on
agent reliability, evaluation design and inference performance. My systems
work includes TensorRT speech inference, compiler testing and tracking
down an 88.6 GB memory failure in Node.js.

I also wrote [a technical review of Google DeepMind's From AGI to ASI](./research/deepmind-from-agi-to-asi-2606-12683v3-brief.md)
with four predictions to test over 2027–2029.

## Open-source engineering

<details>
<summary>Agent evaluation and reliability</summary>

- [Coding agent reliability](https://github.com/mateo627/coding-agent-reliability-bench) compares pass rates and mutation checks across 12 simulated coding tasks.
- [Agent failure recovery](https://github.com/mateo627/agent-failure-recovery-bench) tests retries, checkpoints and compensation under 24 simulated faults.
- [Engineering telemetry](https://github.com/mateo627/ai-engineering-telemetry-study) measures how rework changes conclusions in a synthetic study.
- [Evaluation verifier](https://github.com/mateo627/anti-goodhart-eval-verifier) checks whether deliberately weakening tests changes what they catch.
- [Differential oracle](https://github.com/mateo627/differential-oracle-bench) reduces disagreements to small counterexamples.

</details>

<details>
<summary>Agent security and developer tools</summary>

- [Agent taint gate](https://github.com/mateo627/agent-taint-gate) tracks untrusted input across tool calls.
- [MCP guardrails](https://github.com/mateo627/deterministic-mcp-guardrails) enforce approvals outside the model.
- [Cross-model review](https://github.com/mateo627/cross-model-adversarial-review) separates implementation and review across model families.
- [Pinned fetch](https://github.com/mateo627/ssrf-pinned-fetch) checks network destinations on each redirect.
- [Host audit kit](https://github.com/mateo627/agent-host-audit-kit) tests agent isolation and telemetry privacy.
- [CI tripwires](https://github.com/mateo627/tripwire-ci-baseline) check build dependencies and workflow changes.
- [Harness doctor](https://github.com/mateo627/agent-harness-doctor) validates agent configurations across operating systems.
- [Gmail MCP bridge](https://github.com/mateo627/gmail-mcp-safe-bridge) restricts outbound actions.
- [Fallback hooks](https://github.com/mateo627/claude-model-fallback-hooks) detect silent model changes.
- [Memory logger](https://github.com/mateo627/node-mem-logger) records Windows memory pressure.

</details>

<details>
<summary>PostgreSQL and concurrency</summary>

- [SQL lexer](https://github.com/mateo627/scanl-ts) splits statements and decodes literals.
- [Client guard](https://github.com/mateo627/pg-held-client-guard) handles connection and lock loss.
- [PostgreSQL lockstep](https://github.com/mateo627/pg-lockstep) reproduces transaction schedules without sleeps.
- [Authorization under lock](https://github.com/mateo627/authz-under-lock) rechecks permissions within a transaction.
- [Grant linter](https://github.com/mateo627/pg-grant-lint) flags risky database permissions.
- [Migration replay](https://github.com/mateo627/pg-history-replay) reconstructs function changes across migrations.

</details>

<details>
<summary>Git, workers and release tooling</summary>

- [Merge queue](https://github.com/mateo627/mergetree-queue) previews conflicts without modifying the source repository.
- [Object cache](https://github.com/mateo627/oidcache) reuses lint results across commits.
- [Git batch](https://github.com/mateo627/gitbatch) reads objects through a persistent process.
- [Warm slots](https://github.com/mateo627/warmslot) lease test environments to parallel workers.
- [Seapack](https://github.com/mateo627/seapack) bundles and supervises single-binary applications.
- [Graphile lifecycle](https://github.com/mateo627/graphile-lifecycle) recovers interrupted jobs.
- [SQS redrive](https://github.com/mateo627/sqs-safe-redrive) replays dead-letter queues with cancellation and dry runs.
- [PDF proof](https://github.com/mateo627/pdf-proof) checks publication invariants against deliberately damaged PDFs.

</details>
