# RTAB-Map benchmark results

### 📈 Charts: **https://matlabbe.github.io/rtabmap-benchmark-results/**

Benchmark results of [RTAB-Map](https://github.com/introlab/rtabmap) (loop closure
detection and visual SLAM), run on macOS (Apple Silicon) with the same
dependencies as RTAB-Map's macOS CI. This repository only contains the
published results, it is updated automatically.

## When are benchmarks run?

| Trigger | What | Published |
|---|---|---|
| Weekly (Sundays) | All suites on `introlab/rtabmap` master | Results, baseline and charts |
| On demand, for a pull request | Selected suites on the PR's head commit | Results, plus a comment and a `benchmark/macos` status on the PR, compared with the latest master baseline |
| On demand, for a branch, tag or commit | Selected suites, optionally with extra RTAB-Map parameters | Results (compared with the baseline) |

Only master runs with default parameters update the baseline and the charts.

## What is measured?

| Suite | Datasets | Tool | Metrics |
|---|---|---|---|
| `loop-closure` | NewCollege, CityCentre, UdeS_1Hz | `rtabmap-console -gt` (loop closure detection only, against a ground truth matrix) | Recall at 100% precision (higher is better) |
| `kitti` | [KITTI odometry](https://www.cvlibs.net/datasets/kitti/eval_odometry.php) sequences with ground truth | `rtabmap-kitti_dataset` (stereo) | KITTI translational error `t_err` (%), rotational error `r_err` (deg/m), translational RMSE (m) |
| `euroc` | [EuRoC MAV](https://projects.asl.ethz.ch/datasets/doku.php?id=kmavvisualinertialdatasets) sequences | `rtabmap-euroc_dataset` (stereo) | Translational RMSE (m), rotational RMSE (deg) |
| `tum` | [TUM RGB-D](https://cvg.cit.tum.de/data/datasets/rgbd-dataset) sequences | `rtabmap-rgbd_dataset` | Translational RMSE (m), rotational RMSE (deg) |

Every run also records the processing time of each sequence. Errors and times
are lower-is-better. RTAB-Map runs with its default parameters, unless a run
lists extra `parameters`.

## Reading the results

- In PR comments, ⚠️ / ✅ mark a metric worse / better than the master baseline
  by more than 5%.
- Results of a same commit can vary slightly between runs (multi-threading and
  timing), and processing times depend on the machine's load: look at trends
  over several runs rather than a single value.
- Results are only comparable with other results from this repository (same
  machine and setup), not with numbers from papers or other hardware.

## Repository layout

```
runs/<date>_<commit>_<label>_<run>/   one folder per benchmark run
    summary.md                        results table (what is posted on PRs)
    summary.json                      same results, machine-readable
baseline/master.json                  latest master results per suite/sequence (used for comparisons)
history/master.json                   all master results (used by the charts)
index.html                            charts page (GitHub Pages)
```

`<label>` is `master`, `master-custom` (master with extra parameters),
`pr<number>`, or a branch, tag or commit.
