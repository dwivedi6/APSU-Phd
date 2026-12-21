# AICOF V6.4.3 — Processor Interconnection Network Routing

**AICOF: Artificial Intelligence Framework for Connectivity Optimization and Adaptive Routing in Processor Interconnection Networks**

This repository contains the reproducible simulation source, completed V6.4 experimental results, ablation results, figures, and IEEE manuscript source associated with the V6.4.3 research revision.

## Research scope

The study evaluates a topology-aware multi-objective routing framework combining:

- MLP-based traffic-state estimation
- GNN-based topology representation
- PPO-style reinforcement learning for adaptive next-hop selection
- congestion and fault-related routing penalties
- score fusion and feasible next-hop selection

The evaluation covers:

| Dimension | V6.4 design |
|---|---:|
| Topology families | 5 |
| Requested sizes | 64, 128, 256, 512 |
| Traffic patterns | Uniform, hotspot, transpose |
| Failure ratios | 0%, 2%, 5%, 10% |
| Repetitions | 30 |
| Packets/repetition | 600 |
| Main methods | 6 |
| Main scenarios | 7,200 |
| Main method-level rows | 43,200 |
| Ablation variants | 6 |
| Ablation method-level rows | 43,200 |

Topologies are Hypercube, Torus, Fat-Tree, Dragonfly-style, and Perfect Difference Network (PDN).

## Important scientific notes

1. **Connectivity ratio is structural connectivity**, defined from the largest connected component. It is not presented as probabilistic all-terminal reliability.
2. **Throughput is a simulator-defined routing-throughput proxy**, not physical packets/second or cycle-accurate hardware throughput.
3. **Energy is a simulator-defined proxy**, not a physical power measurement.
4. The MLP and GNN are genuinely implemented with PyTorch in V6.4 and trained from independent historical/synthetic features. Current evaluation traffic is not injected as an oracle predictor input.
5. The RL component is a PPO-style actor-critic implementation trained in the simulation environment.
6. The Dragonfly implementation is explicitly described as **Dragonfly-style**, not a claim of reproducing a specific commercial Dragonfly implementation.
7. Fat-Tree and PDN use topology-specific valid-size resolution; requested size does not always equal total graph-node count.
8. The full-model and no-fault-awareness ablation currently produce identical results. The repository therefore does **not** claim an independent causal benefit from the fault-awareness switch.

## Repository layout

```text
AICOF_V6_4_3_GitLab_Repository/
├── README.md
├── LICENSE
├── CITATION.cff
├── requirements.txt
├── .gitignore
├── .gitattributes
│
├── simulation/
│   ├── run_v64.py
│   ├── run_ablation_v64.py
│   ├── models_v64.py
│   ├── sim_v64.py
│   ├── topologies_v62.py
│   ├── traffic_v62.py
│   ├── stats_v64.py
│   ├── config.py
│   ├── diagnose_v64.py
│   ├── requirements_v62.txt
│   ├── README_V64.md
│   ├── FINAL_VALIDATION.md
│   └── V6_4_CHANGELOG.md
│
├── results/
│   ├── main_v64/
│   │   ├── all_results.csv
│   │   ├── summary_mean_sd_ci.csv
│   │   ├── aicof_vs_rl_paired_tests.csv
│   │   └── topology_structural_v64.csv
│   ├── ablation_v64/
│   │   ├── ablation_raw_v64.csv
│   │   ├── ablation_mean_sd_ci.csv
│   │   ├── ablation_paired_tests.csv
│   │   └── ABLATION_SCOPE.json
│   └── smoke_test/
│
├── paper/
│   ├── AICOF_V6_4_3_IEEE_Revised.tex
│   ├── AICOF_V6_4_3_IEEE_Revised.pdf
│   ├── Response_to_Reviewers_AICOF_V6_4_3.md
│   ├── ablation_overall_mean_sd_ci95.csv
│   └── images/
│
├── figures/
└── docs/
    ├── REPRODUCIBILITY.md
    └── RESULTS.md
```

## Installation

Recommended: Python 3.11 or newer.

Create a virtual environment:

### Windows PowerShell

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### Linux/macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Verify the environment:

```bash
python -c "import numpy, pandas, networkx, scipy, torch; print('AICOF environment OK'); print('torch:', torch.__version__)"
```

## Quick validation

From the repository root:

```bash
python simulation/run_v64.py --quick --max-scenarios 1 --out results_quick
```

The command should create `all_results.csv`, summary statistics, paired-test output, and topology structural output.

For a small ablation smoke test:

```bash
python simulation/run_ablation_v64.py --quick --max-scenarios 1 --out results_ablation_quick
```

## Reproduce the main V6.4 experiment

The completed design contains:

```text
5 topologies × 4 requested sizes × 3 traffic patterns ×
4 failure ratios × 30 repetitions = 7,200 scenarios
```

Each scenario evaluates six methods:

```text
shortest_path
static_adaptive
mlp
gnn
rl
aicof
```

Run:

```bash
python simulation/run_v64.py --full \
  --reps 30 \
  --packets 600 \
  --sizes 64,128,256,512 \
  --traffic uniform,hotspot,transpose \
  --failures 0,0.02,0.05,0.10 \
  --resume \
  --out results_v64
```

On Windows PowerShell, the same command can be entered as one line if preferred.

### Resuming

The main runner is checkpointed. If the process stops, rerun the same command with `--resume`. Completed scenario IDs are preserved and incomplete scenarios are not treated as complete.

## Reproduce the full ablation

The ablation contains six variants:

```text
AICOF-Full
AICOF w/o RL
AICOF w/o GNN
AICOF w/o MLP
AICOF w/o Congestion
AICOF w/o Fault-Awareness
```

Full command:

```bash
python simulation/run_ablation_v64.py --full \
  --reps 30 \
  --packets 600 \
  --sizes 64,128,256,512 \
  --traffic uniform,hotspot,transpose \
  --failures 0,0.02,0.05,0.10 \
  --resume \
  --out results_v64_ablation
```

This produces:

```text
7,200 scenarios × 6 variants = 43,200 method-level rows
```

The ablation runner writes to a separate output directory and refuses to mix ablation records with the main experiment.

## Results included in this repository

The repository includes the completed V6.4 main and ablation results used for the manuscript. These are provided as CSV files so that reported tables and figures can be independently inspected.

The raw main experiment contains 43,200 method-level rows. The raw ablation experiment also contains 43,200 method-level rows.

See [`docs/RESULTS.md`](docs/RESULTS.md) for the result-file map and scientific interpretation.

## IEEE manuscript

The `paper/` directory contains the V6.4.3 IEEE manuscript source and compiled PDF. The figure PDFs are stored under `paper/images/` and referenced by the LaTeX source.

The manuscript deliberately avoids claiming universal superiority. In particular, the aggregate results show that static-adaptive routing and PPO-RL can obtain higher throughput than AICOF, while AICOF provides a different multi-objective trade-off. The fault-awareness ablation is explicitly reported as inconclusive.

## Reproducibility principle

The numerical source of truth should be the generated CSV results:

```text
simulation
   ↓
raw CSV
   ↓
summary/statistical analysis
   ↓
figures/tables
   ↓
manuscript
```

Do not manually change numerical values in the manuscript after rerunning the simulation without regenerating the corresponding tables and figures.

## Citation

If this repository supports a paper, cite the associated manuscript and repository using the metadata in `CITATION.cff`.

## License

The simulation source is released under the MIT License. See `LICENSE`.
