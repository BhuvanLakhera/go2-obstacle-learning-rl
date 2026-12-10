# Experience Allocation and Acquisition–Retention Trade-offs in Blind Quadruped Obstacle Learning

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23912532.svg)](https://doi.org/10.5281/zenodo.23912532)

**Bhuvan Lakhera and Deepan Muthirayan**
Technical report · v1.1.1 · 2026

[Research overview and figures](https://bhuvanlakhera.github.io/projects/quadruped/evaluation.html) · [Latest report PDF and supplement (Zenodo)](https://zenodo.org/records/23912532) · [V1.1.0 predecessor Markdown](TECHNICAL_REPORT.md)

**How should a blind quadruped divide its practice between walking and difficult
climbs?** We compared two ways to sample training tasks and measured how each
affected obstacle traversal and ordinary locomotion.

## High-obstacle results

<img src="figures/01_high_completion.png" width="900" alt="Historical nominal 16–18 cm completions: Fixed-Mixture Policy 117/128, Adaptive-Frontier Policy 47/128, Pretrained Reference 1/128">

*Simulated obstacle completions scored by an automated traversal detector. The pretrained reference did not receive the additional training budget.*

| Nominal simulated 16–18 cm evaluation | Completed traversals (automated detector) |
|---|---:|
| Fixed-Mixture Policy | **117/128 · 91.4%** |
| Adaptive-Frontier Policy | **47/128 · 36.7%** |
| Pretrained Reference | **1/128 · 0.8%** |

The fixed-sampling policy completed **31/32 isolated 18 cm steps** and **25/32
three-riser 18 cm staircases**. Each approach used one training seed and two
evaluation seeds.

## What we compared

Both approaches started from the same pretrained policy, used the same task bank
and reward, and received **131,072,000 environment transitions**. Fixed sampling
kept preset practice shares for walking and climbing. The competence-frontier
adaptive sampler changed those shares using estimated task competence. We compare
these two strategies under the same training conditions.

The fixed run received approximately **13.1× as many assignments** and **17.1× as
much environment-time** on the two hardest explicit training tasks. This allocation accompanied better climbing performance overall, but the study
does not establish that extra exposure caused the improvement. Adaptive sampling
also performed better on some terrains.

## Learning harder climbs while retaining walking

A policy that learns harder climbs should still be able to walk on ordinary
terrain. All three policies lasted for the full test duration in 416/416 nominal
ordinary-task episodes, but their tracking and motion-related metrics differed:

| Ordinary-task episode means | Pretrained Reference | Fixed-Mixture Policy | Adaptive-Frontier Policy |
|---|---:|---:|---:|
| Forward-velocity absolute error (m/s) | 0.04445 | 0.04824 | 0.05257 |
| Mean squared raw action increment | 0.11027 | 0.13066 | 0.11859 |
| Mean squared applied torque (Nm²) | 21.61225 | 22.58649 | 19.05370 |

The fixed-sampling policy had about 18.5% higher mean squared action increments
than the pretrained reference, and ordinary-task performance on slippery terrain
also changed. Squared torque and action increments describe simulated effort and
action variation; they do not measure electrical energy or hardware wear. We
therefore evaluate new obstacle skills alongside previously learned locomotion.

## Watch the behavior

| Blind high-obstacle locomotion policy · simulation | Pretrained reference attempt |
|---|---|
| [![Blind high-obstacle locomotion policy climbing stairs in simulation](media/fixed-mixture-stair-climb.gif)](media/fixed-mixture-stair-climb.mp4) | [![Historical reference attempting stairs in simulation](media/pretrained-reference-stair-attempt.gif)](media/pretrained-reference-stair-attempt.mp4) |

Click either preview to watch the full video. The staircase scenes are configured
at 28 cm; these qualitative demonstrations are distinct from the 16–18 cm
benchmark. The right-hand video shows the pretrained reference, not the adaptive
policy.
[Recording details](media/README.md).

## Read the report and verify the published analysis

- [Current technical report PDF and supplementary archive (V1.1.1)](https://doi.org/10.5281/zenodo.23912532).
- [Historical V1.1.0 Markdown](TECHNICAL_REPORT.md).
- [Reader's guide and CPU analysis checks](docs/READING_GUIDE.md).
- [Original per-task results and figures](#figures).
- [Policy identities](docs/POLICY_IDENTITY_MAPPING.md) and [related work](references.bib).

The analysis scripts reconstruct the numerical results from published terminal
records and regenerate the figures on CPU. For the original training and hardware
workflow, the
[Go2 RL Locomotion](https://github.com/BhuvanLakhera/go2-rl-locomotion)
covers the wider locomotion pipeline and physical robot experiments.

## Figures

| Question | Figure |
|---|---|
| Which obstacles were completed? | [High-obstacle completion](figures/01_high_completion.png) |
| Which tasks received training time? | [Training-task exposure](figures/02_training_exposure.png) |
| How did allocation change? | [Sampling probabilities](figures/03_allocation_probabilities.png) |
| What accumulated during training? | [Training outcomes](figures/04_training_outcomes.png) |
| What happened to ordinary locomotion? | [Acquisition–retention](figures/05_acquisition_retention.png) |
| Where did the aggregate ranking reverse? | [Per-fixture counterexamples](figures/06_fixture_counterexamples.png) |

## Experimental scope and citation

The traversal detector scores completion in simulation. Independent contact or
visual validation was unavailable, and additional training seeds are needed to
measure learning reliability. A reward-OFF ablation and hardware-transfer
evaluation remain open research questions. See the V1.1.1 report and complete companion package on [Zenodo](https://zenodo.org/records/23912532) for the full methods.

**Bhuvan Lakhera and Deepan Muthirayan (2026).** *Experience Allocation and
Acquisition–Retention Trade-offs in Blind Quadruped Obstacle Learning.*
Technical report v1.1.1; not a peer-reviewed conference publication. DOI: [10.5281/zenodo.23912532](https://doi.org/10.5281/zenodo.23912532).
[Zenodo record and files](https://zenodo.org/records/23912532) · [Frozen V1.1.0 predecessor](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/releases/tag/v1.1.0) ·
[CITATION.cff](CITATION.cff).

The report, figures and numerical tables are available under **CC BY 4.0**; the
analysis and plotting code is available under **MIT**. [File-scoped licensing](LICENSE.md).

## Inspect and reproduce the analysis

The public [record reducer](scripts/reduce_records.py),
[current verifier](scripts/verify_current.py) and [tests](tests/test_analysis.py)
reconstruct the reported results and verify the scientific files. The repository
contains analysis code and data, rather than the PPO training implementation or
a simulator.

```bash
python -B scripts/verify_current.py
python -B -m unittest discover -s tests -v
```

[Installation and figure command](docs/REPRODUCIBILITY.md) ·
[Reduction rules and limits](docs/REDUCTION_RULES.md) ·
[Automated CPU analysis checks](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/actions/workflows/cpu-analysis.yml) · [Passing run](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/actions/runs/48140277787) on commit `cb40bd4`.
