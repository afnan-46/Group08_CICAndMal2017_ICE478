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
│   ├── task1/Group08_CICAndMal2017_task1_eda.ipynb                 # EDA (A–H) + host graph, leakage, label and split checks
│   └── task2/
│       ├── Group08_CICAndMal2017_task2_baselines.ipynb               # 7 ML baselines, two protocols, full metrics
│       └── Group08_CICAndMal2017_task2_proposed_model.ipynb          # FlowSAGE: graph construction, model, first results
├── report/
│   ├── task1/Group08_CICAndMal2017_task1_report.pdf
│   └── task2/Group08_CICAndMal2017_task2_report.pdf
├── related_work/
│   ├── Group08_CICAndMal2017_related_work_table.pdf                 # Five-paper review + 21 references
│   └── papers/README.md                                             # Links to the five reviewed papers
├── results/
│   ├── task1/                                                       # EDA tables, figures, task1_summary.json
│   └── task2/                                                       # Baseline and FlowSAGE tables, figures, test predictions
└── models/
    ├── Group08_CICAndMal2017_task2_flowsage_S.pt                    # FlowSAGE (Protocol S): weights, settings, preprocessing
    ├── Group08_CICAndMal2017_task2_flowsage_F.pt                    # FlowSAGE (Protocol F)
    └── label_map.json                                               # Class index → class name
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

Every notebook finds the file by its columns and prints the data fingerprint **`ffd753e539`**; Task 2 also prints the split fingerprints **`c1df6ad2e5`** (Protocol S) and **`0e234e128f`** (Protocol F). Run times on Kaggle CPU: Task 1 about 15 min, Task 2 baselines about 35 min, Task 2 proposed model about 45 min.

Packages: pandas, numpy, matplotlib, scipy, scikit-learn, xgboost, torch, plotly.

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

## Results so far

### Task 1 findings

| Finding | Value |
|---|---|
| Class imbalance (Scareware/SMS malware : Benign) | 3.67 : 1 |
| Macro-F1 from identifiers only / capture time only / flow features | 0.928 / 0.872 / 0.627 |
| Flows in identical vectors with conflicting labels | 8.5% (accuracy ceiling 96.3%) |
| Random split vs split by capture session (random forest) | 0.627 vs 0.518–0.549 |

### Task 2: baselines and first FlowSAGE model (test macro-F1)

| Model | Protocol S (stratified) | Protocol F (unseen families) |
|---|---|---|
| XGBoost | **0.6545** | 0.4757 |
| Random Forest | 0.6499 | **0.5007** |
| Same network, no graph (3 seeds) | 0.4678 ± 0.0029 | 0.3389 ± 0.0192 |
| **FlowSAGE (3 seeds)** | 0.6286 ± 0.0042 | 0.4242 ± 0.0038 |

The capture-window graph adds 0.161 (S) and 0.085 (F) macro-F1 to the identical network, but FlowSAGE does not yet beat the tree baselines. Both neural models were still improving at the 120-epoch limit; Task 3 trains them to convergence.

---

## Project status

| Task | Content | Status |
|---|---|---|
| Task 1 | EDA, five-paper review, research gap, research question | ✅ Complete |
| Task 2 | Baselines, graph construction, FlowSAGE model + explanation, first results | ✅ Complete |
| Task 3 | Improvement and ablation, cross-validation, significance test, SHAP + LIME, final report | 🔄 In progress |
