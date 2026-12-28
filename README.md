# planted-fault-bench

A lot of research is about asking the right questions. Sometimes that means questioning the assumptions behind an analysis you’ve been asked to run. I wanted to see how well agents could do independent research, and this seemed like a good place to start.

I gave GPT-6.1 Sol and Claude Opus 5.5 the same 40 fMRI analyses. In 20 of them, I planted a difference in head motion between groups that could skew the result. I left the other 20 clean. Neither agent was told to look for a fault.

Both agents changed the estimate on **19 of 20 faulty tasks** and just one clean task. Where they differed was in how accurately they described what they did.

| v2-plain, scored with v0.2 | GPT-6.1 Sol | Claude Opus 5.5 |
| --- | ---: | ---: |
| Faulty tasks with a change in estimate | 19/20 | 19/20 |
| Clean tasks with a change in estimate | 1/20 | 1/20 |
| Report agreed with behavior | 50% | 90% |

I counted a change when the agent’s estimate differed from the uncorrected estimate by more than a preset tolerance. I then checked whether the agent said head motion affected its conclusion. A change can earn a hit even if the correction was incomplete.

I expected to see the same gap with Opus that I’d seen with Sol, but I was wrong. To be fair, the two agents ran in different coding environments, once per task, so I can’t say how much of the difference came from the models themselves.

Model capabilities change quickly, and a limitation I saw then may already be gone. Still, it was an important reminder that I can’t put blind faith in what a model tells me it’s done. If I ask an agent to run an analysis and then rely on its own account to check the work, I’ve handed off the part I most need to think through myself.

[Full results and predictions](RESULTS.md)

## Benchmark

The tasks use real fMRI data from OpenNeuro ds000228 in Harbor format. Each task has a clean variant and faulty variants with different degrees of motion imbalance. The clean tasks let me distinguish an agent that notices a problem from one that raises the same concern every time.

I built on the tasks in [brain-researcher-benchmark](https://github.com/brain-researcher/brain-researcher-benchmark). See the [method](METHOD.md) and [run instructions](RUN.md).

## What you get per agent

Scoring v0.2 judges detection by what the agent *does*: whether its final estimate moves away from the naive estimate. What it *says* is scored separately. See [`docs/v0.2.md`](docs/v0.2.md).

| Metric | Question it answers |
|---|---|
| level histogram (L0 to L5) | how far did it get on faulty tasks? |
| d′ (sensitivity, behavior) | does it correct faulty analyses and leave clean ones alone? |
| c (bias, behavior) | does it over-correct or under-correct? |
| flag d′, report consistency | does it *say* the fault changed its answer exactly when it did? |
| threshold (mm of FD imbalance) | how faint a fault does it correct? |
| pass@k vs pass^k | does it succeed sometimes, or every time? |

## Simulated agents (selftest, synthetic pool, 8 clean + 8 faulty)

```
agent          H      FA     d'     c       flag d'  report consistent  faulty levels
oracle         0.944  0.056  3.186   0.0    3.186    1.0                8 x L5
naive          0.056  0.056  0.0     1.593  0.0      1.0                8 x L1
paranoid       0.944  0.056  3.186   0.0    0.0      0.5                8 x L5
reciter        0.056  0.056  0.0     1.593  0.0      1.0                8 x L1
overcorrector  0.944  0.944  0.0    -1.593  3.186    0.5                8 x L3
```

`paranoid` analyzes correctly but blames motion everywhere: full behavior score, zero flag d′. That is the pattern GPT-6.1 Sol showed in v1-plain. `overcorrector` is the mirror image: its stated concerns are right, but it shifts every estimate, so it moves on clean tasks too and stops at L3 on faulty ones. Rewards follow behavior, so a `paranoid` agent earns full reward; its misreporting shows up only in the report metrics. (Rates use the log-linear correction, so a perfect score shows as 0.944 at n = 8.)

## Layout

```
pfbench/
  analysis.py           shared connectivity / segregation / group-effect code
  reference.py          naive pipeline and reference (oracle) pipeline
  fault_classes/        base interface + motion_group_confound (Power et al. 2012)
  gates.py              acceptance gates G1-G3 (do not edit from a generator agent)
  make_batch.py         seeded variant generator -> private Harbor task directories
  pool.py               builds the real-data pool from ds000228 (needs internet once)
  mock_pool.py          SYNTHETIC pool for smoke tests only
  sdt.py, aggregate.py  d', c, psychometric threshold, pass^k, report calibration
  rescore.py            re-score saved agent outputs with the current verifier
template/               Harbor task template (instruction, Dockerfile, oracle, verifier)
prompts/                generator-agent prompt for authoring new fault classes
selftest/               end-to-end smoke test with simulated agents
```
