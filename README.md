# Fraud Detection — Rule Mining Framework

A reproducible framework for **discovering, selecting, and monitoring fraud-prevention rules** on top of an ML score, inspired by Alipay's PORS (Pareto-Optimal Rule Sets, KDD 2024).

The framework takes a payment dataset and an existing ML fraud score, and produces a deployable set of interpretable IF-THEN rules — with a clear economic rationale for each rule and a monitoring plan for production.

---

## Why this exists

In most fintech fraud teams, an ML model produces a risk score, and analysts hand-write heuristic rules on top of it to catch what the model misses or to add interpretable, auditable decisions. Writing those rules manually does not scale.

This project replaces manual rule writing with a **structured, replicable pipeline**:

1. **Mine** a pool of candidate rules from the data
2. **Evaluate** them honestly on unseen data
3. **Combine** them into a rule set via Pareto-optimal selection
4. **Select** the optimal stopping point using business economics
5. **Backtest** on future months
6. **Monitor** with statistically-grounded exit rules
7. **Quantify** the savings in euros

The goal is not to replace the ML model — it is to build a transparent, business-driven rule layer on top of it.

---

## The framework

| Stage | Purpose | Key idea |
|-------|---------|----------|
| **1 — Pool Generation** | Mine candidate rules | Cost-sensitive decision trees: train on resampled distributions to find cuts, evaluate on the real distribution to measure true precision |
| **2 — Pool Evaluation** | Honest metrics | Re-evaluate every rule on an unseen validation month; flag overfitting |
| **3 — Rule Set Construction** | Combine rules | Greedy forward selection — coverage is additive (OR logic), with diminishing returns |
| **4 — Optimal Selection** | Where to stop | Net Value derived from the cost matrix; β = √(cost_FN / cost_FP) |
| **5 — Backtesting** | Temporal validation | Apply the fixed set to future months never used in tuning |
| **6 — Monitoring** | Exit rules | Wilson confidence intervals scale alarm sensitivity to sample size, avoiding false alarms on low-volume rules |
| **7 — Cost Matrix** | Savings in € | Per-rule marginal Net Value (leave-one-out); kill is an economic decision, not a statistical one |
| **8 — Deployment** | Executive summary | Decision map: deploy / shadow / kill, with block vs approve+alert aggression |

---

## Key methodological points

**Why Random Forest leaf extraction fails here.** With a 3% fraud rate, Gini impurity stays near zero everywhere — trees optimize global classification, not local fraud concentration, so leaves are too sparse to yield meaningful rules. The fix: cost-sensitive sampling with shallow decision trees, where the resampled distribution finds the cut points and the real distribution measures true precision.

**Net Value and F_β are the same thing.** The optimal point on the Pareto front is chosen via Net Value, where the implied β is derived from the business cost matrix rather than picked arbitrarily: `β² = cost_FN / cost_FP`. This grounds rule selection in economics, not statistical convention.

**Kill decisions are economic, not statistical.** A low-precision rule (e.g. 30%) can still be net-positive when the cost of a missed fraud far exceeds the cost of a false positive. Stage 7 verifies this per rule before retiring anything — a rule flagged by statistical monitoring may still earn its place economically.

**Monitoring respects sample size.** Wilson confidence intervals widen on low-volume rules, so an alarm fires only when even the best plausible precision is below threshold — preventing alert fatigue from statistical noise.

---

## Repository structure

```
Fraud-Detection-Rule-Design/
├── notebooks/
│   └── fraud_detection_rule_design.ipynb   # the full pipeline, stages 1–8
├── data/
│   └── synthetic_fraud_dataset.csv         # generated, 100k transactions
├── images/                                 # exported plots
├── requirements.txt
└── README.md
```

---

## The dataset

A synthetic dataset of **100,000 P2P payment transactions** over 12 months, with a 3% fraud rate, designed to encode realistic domain structure:

- **Four fraud typologies** with distinct behavioral signatures: card testing (multi-BIN, micro-amounts), stolen card cash-out (high amount, immediate transfer), account takeover (old account, device change), money muling (fan-in anomaly).
- **Intentional structural false positives**: legitimate new users, unusual-but-legitimate amounts, and legitimate device changes — so the problem is not trivially separable.
- **A bimodal ML score** calibrated per typology to reflect detection difficulty, producing a realistic ~20% borderline zone (score 0.3–0.7).

The generator is fully reproducible (`seed=42`).

> **Note:** because the dataset is synthetic and relatively clean, the euro figures and precision values are higher than they would be on real production data. The *framework and decision logic* are what transfer — not the specific numbers.

---

## How to run

```bash
pip install -r requirements.txt
jupyter notebook notebooks/fraud_detection_rule_design.ipynb
```

Run all cells top to bottom. The dataset is generated in Section 1; every downstream stage depends on the temporal split (train: months 1–8, validation: month 9, test: months 10–12).

---

## References

- Wen et al., *On Finding Bi-objective Pareto-optimal Fraud Prevention Rule Sets for Fintech Applications* (PORS), KDD 2024 — [arXiv:2311.00964](https://arxiv.org/abs/2311.00964)
- Liu & Mazumder, *FIRE: Fast Interpretable Rule Extraction*, KDD 2023 — [arXiv:2306.07432](https://arxiv.org/pdf/2306.07432)

---

## License

MIT