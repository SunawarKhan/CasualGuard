# CausalGuard: Counterfactual Intervention Learning for Autonomous IoT Network Defense

**Author:** Sunawar Khan

CausalGuard combines causal discovery, a Structural Causal Model (SCM) and reinforcement learning to choose defensive actions against attacks in IoT networks. Experiments use the TON_IoT network dataset (211,043 flows).

## Pipeline

1. Load TON_IoT flows and build 7 causal variables
2. Train detection baselines
3. Discover a causal graph with NOTEARS, implemented from scratch
4. Fit a linear SCM and estimate counterfactuals (abduction, action, prediction)
5. Train DQN, PPO-style and CausalGuard agents in an offline defense environment
6. Test robustness to causal-graph corruption
7. Test unseen-attack generalization and TCP/UDP distribution shift
8. Run ablation, residual and sensitivity analyses

**Causal variables:** `DeviceActivity`, `ConnFreq`, `PacketRate`, `ByteVolume`, `Congestion`, `QoSDegradation`, `AttackImpact`

**Defense actions:** `ignore`, `rate_limit`, `block`, `reroute`, `isolate`

**Reward:** `R = -(1.0 × AttackImpact + 0.5 × QoSLoss + 0.3 × EnergyCost)`

## Getting Started

```bash
git clone https://github.com/SunawarKhan/CasualGuard.git
cd CasualGuard
pip install numpy pandas scipy scikit-learn xgboost matplotlib networkx jupyter
jupyter notebook CausalGuard_1.ipynb
```

Download the TON_IoT network dataset and place `train_test_network.csv` next to the notebook, or change `DATA_PATH` in the first code cell. Run the cells in order. Figures are saved to `figures/` and metrics to `results/`.

## Results

These values come from the saved notebook outputs. Read the limitations below before using the agent results.

### Attack detection (70/30 stratified split)

| Model | Accuracy | F1 | AUC |
|---|---|---|---|
| Random Forest | 0.9988 | 0.9992 | 1.0000 |
| XGBoost | 0.9989 | 0.9993 | 1.0000 |
| Linear SVM (SGD) | 0.9324 | 0.9560 | 0.9766 |
| MLP, 1 layer | 0.9767 | 0.9849 | 0.9969 |
| MLP, 2 layers | 0.9775 | 0.9854 | 0.9974 |
| MLP, 3 layers | 0.9776 | 0.9855 | 0.9973 |

### Defense agents

| Agent | Attack reduction | Neutralised rate | QoS loss | Energy | Mean reward |
|---|---|---|---|---|---|
| DQN | 0.857 | 0.824 | 0.188 | 0.083 | -0.191 |
| PPO-style | 0.793 | 0.748 | 0.168 | 0.071 | -0.209 |
| CausalGuard | 0.961 | 0.939 | 0.220 | 0.110 | -0.162 |

### Other findings

- **Causal graph:** edge precision, recall and F1 are 0.455 against the expert-defined graph (structural Hamming distance 10).
- **Graph corruption:** attack reduction moves from 0.942 (no corruption) to 0.922 (75% corruption).
- **Unseen attacks:** causal features give high recall on ransomware (1.000), scanning (0.997) and DDoS (0.933), but low recall on injection (0.227) and password attacks (0.266).
- **Distribution shift:** all detectors degrade sharply between TCP and UDP traffic.

## Limitations

- **Label leakage in the agent observation:** the SCM look-ahead uses the true `AttackImpact` label during abduction, including at evaluation. The CausalGuard results, ablation and related sensitivity results are therefore likely optimistic.
- The PPO agent is a simplified REINFORCE with a baseline, not full PPO.
- The defense environment is offline, and action effects and costs are design assumptions.
- The linear SCM does not capture all nonlinear relationships.

## How to Cite

**APA**

> Khan, S. (2026). *CausalGuard: Counterfactual intervention learning for autonomous IoT network defense* [Computer software]. GitHub. https://github.com/SunawarKhan/CasualGuard

**IEEE**

> S. Khan, "CausalGuard: Counterfactual intervention learning for autonomous IoT network defense," GitHub repository, 2026. [Online]. Available: https://github.com/SunawarKhan/CasualGuard

**BibTeX**

```bibtex
@misc{khan2026causalguard,
  author       = {Khan, Sunawar},
  title        = {{CausalGuard}: Counterfactual Intervention Learning for Autonomous {IoT} Network Defense},
  year         = {2026},
  howpublished = {GitHub repository},
  url          = {https://github.com/SunawarKhan/CasualGuard}
}
```

## References

1. Sunawar Khan. *CausalGuard: Counterfactual Intervention Learning for Autonomous IoT Network Defense*. GitHub repository: [SunawarKhan/CasualGuard](https://github.com/SunawarKhan/CasualGuard)

