# Graph Neural Networks for Android Malware Detection on CIC-AndMal2017

**ICE478 Machine Learning · Group 08 (ML-GRP-8) · East West University · Fall 2026**
**Track 1: Graph Neural Network**: each network flow is a node, flows from the same phone within a short time window are linked, and the model classifies every flow into one of five classes.

| Member | Student ID |
|---|---|
| Sofikul Islam Suvo | 2023-1-50-009 |
| Sk Faysal Mahamud | 2021-2-50-007 |
| HasnaHena | 2022-3-50-007 |

Course teacher: Dr. Raihan Ul Islam

---

## The idea

A traffic-based malware detector usually judges each network flow on its own, which means a few seconds of one connection. The other flows an app opens around the same moment carry more context: same phone, related servers, the same rhythm. We link those flows into a graph and let a graph neural network classify each flow together with its neighbours.

## Research question

> Does linking each flow to other flows from the same device within a short capture window improve macro-F1 over the same model without the graph, under the same split and training budget, and does any gain hold on malware families unseen during training?

None of the five GNN papers we reviewed tests on unseen malware families, and none classifies single flows. Task 1 showed why both matter on this file: capture time alone predicts the class with 0.872 macro-F1, so a fair test must keep capture sessions and families apart.

---

## Repository layout

```
Group08_CICAndMal2017_ICE478/
├── README.md
├── code/
│   ├── task1/Group08_CICAndMal2017_task1_eda.ipynb                     # EDA (A–H) + host graph, leakage, label and split checks
│   ├── task2/
│   │   ├── Group08_CICAndMal2017_task2_baselines.ipynb                   # 7 ML baselines, two protocols, full metrics
│   │   └── Group08_CICAndMal2017_task2_proposed_model.ipynb              # FlowSAGE: graph construction, model, first results
│   └── task3/
│       ├── Group08_CICAndMal2017_task3_improvement_ablation.ipynb        # FlowSAGE v2, ablation, 3 seeds, McNemar, CV, final model
│       └── Group08_CICAndMal2017_task3_explainability.ipynb              # SHAP + LIME, one correct and one wrong prediction
├── report/
│   ├── task1/Group08_CICAndMal2017_task1_report.pdf
│   ├── task2/Group08_CICAndMal2017_task2_report.pdf
│   └── task3/Group08_CICAndMal2017_task3_report.pdf                    # Final report
├── related_work/
│   ├── Group08_CICAndMal2017_related_work_table.pdf                     # Five-paper review + 21 references
│   └── papers/README.md                                                 # Links to the five reviewed papers
├── results/                                                             # Tables, figures, predictions and summaries of every task
└── models/
    ├── Group08_CICAndMal2017_best_S.pth                                 # Final FlowSAGE v2 (Protocol S): weights, graph and training settings, preprocessing
    ├── Group08_CICAndMal2017_best_F.pth                                 # Final FlowSAGE v2 (Protocol F)
    ├── Group08_CICAndMal2017_task2_flowsage_S.pt / _F.pt                # Task 2 FlowSAGE (first model)
    └── label_map.json                                                   # Class index → class name
```
---

## Dataset

**CIC-AndMal2017**, Canadian Institute for Cybersecurity (Lashkari et al., 2018), in the preprocessed flow file of the Mendeley package *Android Malware Analysis* (Mukta et al., 2026, doi:10.17632/bpkksc9v5s.7, CC BY 4.0). We use `CIC-AndMal2017_preprocess.csv`: **202,500 flows, 87 columns, 5 classes** (Adware, Ransomware, Scareware, SMS malware, Benign), with 42 malware families and three yearly benign sets of 4,500 flows each.

- Source: https://data.mendeley.com/datasets/bpkksc9v5s/7
- The data is not stored in this repository.

The package also holds CIC-AndMal2017 v2, CIC-MalDroid-2020 and Drebin. Only the CIC-AndMal2017 file keeps the IP addresses and timestamps needed to build a real graph, so it is our dataset (Task 1 report, §4.5).

---

## How to run

All notebooks are written for Kaggle and run on **CPU** (Accelerator: None).

1. On Kaggle: **Create → New Notebook → File → Import Notebook**, and upload a notebook from `code/`.
2. **+ Add Input** and add a dataset containing `CIC-AndMal2017_preprocess.csv` (upload it from the Mendeley link as a private dataset if needed).
3. **Save Version → Save & Run All**.

Every notebook finds the file by its columns and prints the data fingerprint **`ffd753e539`**; Task 2 also prints the split fingerprints **`c1df6ad2e5`** (Protocol S) and **`0e234e128f`** (Protocol F). Run times on Kaggle CPU: Task 1 about 15 min, Task 2 baselines about 35 min, Task 2 proposed model about 45 min, Task 3 ablation about 140 min, Task 3 explainability about 10 min.

Packages: pandas, numpy, matplotlib, scipy, scikit-learn, xgboost, torch, plotly, shap, lime (lime is installed automatically if missing).

---

## Rules every experiment follows

1. **Two evaluation protocols.** Protocol S is a stratified flow-level 70/15/15 split, comparable with published work. Protocol F keeps whole malware families apart (Adware and Ransomware 7/1/2 families, SMS malware and Scareware 8/1/2, Benign 2015/2016/2017), so every test family is unseen.
2. **No identifiers as features.** Flow ID, IP addresses, source port and timestamp are never inputs; Task 1 showed they predict the class with 0.928 macro-F1. The target-derived `Label` and `family` columns are excluded too.
3. **The graph is built inside each split part.** No edge joins a training flow to a test flow, and time only decides which flows are linked.
4. **Everything is fitted on training data only**: log transform, imputation and scaling.
5. **Duplicates are removed before splitting** (8,795 rows), and the 96.3% accuracy ceiling caused by identical flows with different labels is reported next to results.
6. **Macro-F1 and per-class recall** are the headline metrics; accuracy is reported for comparison with published work.

---

## Related work

Five GNN papers from 2022–2026 that report results on CIC-AndMal2017 (full review with 21 references in `related_work/`):

| Paper | Role in our review |
|---|---|
| MateGraph (Ge et al., 2022) | First traffic-graph GIN; F1 96.57% |
| NT-GNN (Liu et al., 2023) | App-level traffic graph; binary accuracy 0.97 with same-protocol baselines |
| FAGnet (Wang et al., 2024) | Static call graphs; category 83.45%, family 72.76% |
| Bui et al. (2025) | GIN on traffic windows; comparison target, category accuracy 98.94% |
| He et al. (2026) | Multi-graph GCN; family F1 75.36% |

---

## Results

### Final model: FlowSAGE v2 (Task 3)

For every flow, the mean features of its neighbours in the capture-window graph (same phone, within 300 s, up to 5 neighbours on each side) are computed over one and two hops. The flow's own features and the two neighbour means each get their own encoder (Linear → LayerNorm → ReLU), and a small MLP head classifies the flow. Training uses mini-batches, which fixed the under-training of the Task 2 model.

| Model | Protocol S macro-F1 | Protocol S accuracy | Protocol F macro-F1 (unseen families) |
|---|---|---|---|
| XGBoost (best baseline, S) | 0.6545 | 0.6400 | 0.4757 |
| Random Forest (best baseline, F) | 0.6499 | 0.6369 | 0.5007 |
| Same network, no graph (3 seeds) | 0.5182 ± 0.0029 | 0.5028 | 0.4294 ± 0.0124 |
| Task 2 FlowSAGE (first model) | 0.6286 ± 0.0042 | 0.6029 | 0.4242 ± 0.0038 |
| **FlowSAGE v2 (final, 3 seeds)** | **0.7386 ± 0.0040** | **0.7055** | **0.6394 ± 0.0172** |
| Bui et al. (2025), GIN on traffic windows | – | 0.9894 | – |

### Ablation (Protocol S, test macro-F1)

| Change | Test macro-F1 |
|---|---|
| Same network, no graph | 0.5200 |
| + capture-window graph (60 s, 2 hops) | 0.6627 |
| 1 hop / 3 hops | 0.6672 / 0.6650 |
| Window 30 s / 120 s | 0.6224 / 0.7077 |
| **Window 300 s (final)** | **0.7348** |
| k-NN feature-similarity graph instead | 0.5278 |
| XGBoost + the same neighbour features | 0.6700 |

The capture-window graph is the source of the gain, and the window length matters most. A graph that links flows with similar features adds nothing (0.528 vs 0.520), so the gain comes from real capture context. Both parts of the research question are answered positively.

### Cross-validation and significance

| | Best baseline | FlowSAGE v2 |
|---|---|---|
| 5-fold CV, Protocol S (macro-F1) | 0.6576 ± 0.0038 (XGBoost) | 0.7532 ± 0.0030 |
| 5 family-disjoint repeats, Protocol F (macro-F1) | 0.4996 ± 0.0619 (Random Forest) | 0.5911 ± 0.0987 |

McNemar's test, FlowSAGE v2 vs the best baseline: Protocol S χ² = 336.1, p = 4.5 × 10⁻⁷⁵; Protocol F χ² = 1378.8, p = 8.4 × 10⁻³⁰² (both significant, α = 0.05). Paired t-tests on the fold scores: p = 1.0 × 10⁻⁷ (S) and p = 0.027 (F).

### Explainability

SHAP attributes about 70% of decisions to the neighbourhood means and 30% to the flow's own features; the most important inputs are packet-size statistics of the 2-hop neighbourhood. The most confident error (an Ewind Adware flow predicted as Scareware) has neighbours that are all Adware, but the whole run's packet profile resembles Scareware, so the neighbourhood reinforces the mistake. SHAP and LIME were computed for FlowSAGE v2 with the 60-second window (same architecture and inputs as the final model).

### Task 1 findings

| Finding | Value |
|---|---|
| Class imbalance (Scareware/SMS malware : Benign) | 3.67 : 1 |
| Macro-F1 from identifiers only / capture time only / flow features | 0.928 / 0.872 / 0.627 |
| Flows in identical vectors with conflicting labels | 8.5% (accuracy ceiling 96.3%) |
| Random split vs split by capture session (random forest) | 0.627 vs 0.518–0.549 |

---

## Project status

| Task | Content | Status |
|---|---|---|
| Task 1 | EDA, five-paper review, research gap, research question | ✅ Complete |
| Task 2 | Baselines, graph construction, FlowSAGE model + explanation, first results | ✅ Complete |
| Task 3 | Improvement and ablation, cross-validation, significance test, SHAP + LIME, final report | ✅ Complete |
