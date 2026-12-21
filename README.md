# AICOF V6.4 — Final Reviewer-Corrected Simulation Package

V6.4 is the final corrected continuation of V6.3.1. It retains checkpointed/resumable execution and fixes the remaining learned-baseline issues.

## Key corrections
1. MLP and GNN use **independent historical synthetic traffic realizations** for features and targets; current evaluation traffic is never used as a predictor input.
2. Historical node-load is included as a legitimate historical feature, preventing structural symmetry from collapsing MLP/GNN predictions on regular topologies.
3. MLP and GNN remain architecturally distinct: MLP uses node-wise features; GNN performs neighborhood aggregation over the graph.
4. Learned baselines are destination-safe: when a shortest-path-progress neighbor exists, only such candidates are considered; the learned score then ranks them. This prevents routing loops without artificially increasing hop limits.
5. MLP and GNN use different learned-score weights and produce distinct predictions/routing behavior where topology permits.
6. AICOF fusion remains MLP + GNN + PPO + progress/congestion/load/fault terms.
7. Checkpointing/resume remains enabled; completed scenarios are skipped.
8. Fat-Tree requested processors, host/traffic nodes, infrastructure nodes and total graph nodes remain separately reported.
9. Throughput remains the normalized routing-throughput proxy used by the simulation, not physical packets/second.
10. Mean, sample SD, 95% t-based CI, paired t-test, Wilcoxon test and Holm correction remain available.

## Final main experiment
```powershell
python run_v64.py --full --reps 30 --packets 600 --sizes 64,128,256,512 --traffic uniform,hotspot,transpose --failures 0,0.02,0.05,0.10 --out results_v64
```
For safer execution, use `--max-scenarios 50` and repeat with `--resume`.

## Diagnostic
```powershell
python diagnose_v64.py --sizes 64,256
```

## Ablation
```powershell
python run_ablation_v64.py --reps 30 --packets 600 --node-size 256 --failure 0.05 --traffic uniform --out results_v64_ablation
```
