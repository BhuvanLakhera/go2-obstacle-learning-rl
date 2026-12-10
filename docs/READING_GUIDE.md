# Read the report and check its analysis

The [current technical report (V1.1.1)](https://doi.org/10.5281/zenodo.23912532) explains the training comparison. The [V1.1.0 Markdown](../TECHNICAL_REPORT.md) is the preserved predecessor; use the Zenodo supplement for the complete V1.1.1 companion material.
Read the completion, task-exposure and ordinary-locomotion figures together to
understand where climbing improved and where walking changed. The tables also
show results for individual terrains.

## What can be reproduced here

The repository packages numerical tables and plotting code. With Python 3.10+,
NumPy and Matplotlib, regenerate the figures into a fresh directory:

```bash
F02B_FIGURES=$(mktemp -d)
PYTHONDONTWRITEBYTECODE=1 python3 scripts/render_figures.py \
  --tables tables --output "$F02B_FIGURES/figures"
```

This reads tables and draws figures on CPU. It does not run PPO, policy inference
or a simulator. Different plotting-library versions may produce different image
bytes even when the data agree. See the original
[analysis reproduction notes](REPRODUCIBILITY.md) for units and aggregation.

<a id="verify-the-unchanged-scientific-assets"></a>

## Reproduce the numerical analysis

From the repository root:

```bash
python3 -B scripts/verify_current.py
python3 -B -m unittest discover -s tests -v
```

The verifier checks the scientific files and reconstructs 639 summary rows
from the published terminal records. See [setup and scope](REPRODUCIBILITY.md)
and [reduction rules](REDUCTION_RULES.md) for the analysis method.

## Reading the results

There are two evaluation seeds, 173 and 271, with 16 first episodes per fixture and
seed. Each nominal frontier fixture therefore contributes 32 episodes, and the
four 16–18 cm fixtures contribute 128. These evaluation seeds do not add independent
PPO training replications.

Ordinary velocity errors are in m/s, yaw-rate error is in rad/s, mean squared
torque is in Nm², and squared raw-action increments use raw action units².
Episode means are averaged equally; exposure time is environment-time, not wall
clock time. Cumulative training outcomes are not held-out learning curves.

This repository provides the report, terminal records and analysis tools.
Trained policies, raw experiment logs and the training implementation are not
included.
