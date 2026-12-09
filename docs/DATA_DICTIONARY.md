# Data dictionary — V1.1.1

Scope: the retained V1.1.0 evaluation records and training summaries bundled unchanged with V1.1.1. Numeric codes describe recorded outcomes. These checks do not establish physical contact or identify failure mechanisms. The complete dictionary and matching verification records are included in the [Zenodo supplementary package](https://zenodo.org/records/23912532).

## Episode identity and terminal codes

In [first-episode records](../tables/first_episode_records.csv), the unique key is (policy, suite, evaluation_seed, env_id). env_id identifies an environment within one policy, suite and seed invocation; it is not a shared physical trajectory identifier. task is the descriptor ID (env_id modulo 24), and task_name identifies the fixture or command in [evaluation descriptors](../tables/evaluation_tasks.csv). The dataset contains the first terminal episode per assigned environment, including failures and timeouts. Later resets do not supply replacement outcomes.

| Outcome | Meaning | Count |
|---:|---|---:|
| 1 | Detector-defined obstacle completion | 1,544 |
| 2 | Failure | 1,516 |
| 6 | Timeout | 198 |
| 7 | Ordinary-locomotion horizon outcome | 3,654 |

Reason codes: 6 = fall; 7 = collision; 8 = corridor or tile failure; 9 = unresolved failure subtype in three records; 10 = detector-defined obstacle completion; 11 = stuck; 13 = timeout; 14 = ordinary-locomotion horizon reached. The available retained definitions do not identify reason 9 more precisely.

## Evaluation metrics and aggregation

| Fields | Meaning and units |
|---|---|
| attempted, hind_complete | Recorded Boolean flags for an attempted encounter and completed hind transfer. |
| payout, dwell_s, seconds | Unitless detector payout fraction, qualifying dwell in seconds and observed episode duration in seconds. |
| tracking_axes, vx_mae, vy_mae, yaw_mae | Episode-level command-tracking mean absolute errors; linear axes in m/s and yaw rate in rad/s. |
| tracking | Retained scalar tracking summary. The package does not establish a standalone physical unit or weighting of mixed axes. |
| effort | Mean squared applied torque, in N²·m². This is distinct from energy. |
| smoothness | Mean squared raw action increment, in raw action units squared. This is distinct from joint acceleration, energy and wear. |
| n, success, failure, timeout, retention_horizon | Assigned first episodes and mutually exclusive terminal categories within a report cohort. Ordinary horizon is 1,000 controls and is separate from obstacle success. |

Continuous summaries average over each episode's observed duration first, then give equal weight to each first episode in the cohort. They are not weighted by simulated seconds across episodes. Completion fractions use assigned first episodes as the denominator. Display percentages and percentage-point differences are rounded to one decimal place from unrounded fractions. See [per-fixture summaries](../tables/per_fixture.csv) and [offline reproducibility instructions](REPRODUCIBILITY.md).

## Training exposure and checks

- In [training exposure](../tables/training_exposure.csv), assigned counts actual selections, requested is the requested allocation in expected-assignment units, and exposure_seconds is aggregate simulated environment-time. closed_detector_success counts recorded successful terminal outcomes under the evolving training policy. first_success_seen_by_control_step is the earliest recorded snapshot bound when present, not the exact event time.
- In [snapshot history](../tables/training_snapshot_history.csv), probability is the logged sampling probability at the saved snapshot. Assignment, exposure and cumulative outcome fields are cumulative snapshot values. A control step is one policy-control iteration across active environments; an environment transition is one individual environment's transition within that iteration.
- The successful-record check uses exact identity, Boolean and numeric-code comparisons, requires dwell_s >= 0.30 s without added tolerance, and tests abs(payout - 1) <= 1e-12 with zero relative tolerance. Thirty-two stored payouts are 0.9999999999999999. Data bytes are compared by exact SHA-256.

See the [Zenodo record](https://zenodo.org/records/23912532) for the full V1.1.1 supplementary archive and numerical invariance evidence.
