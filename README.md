## CloudGuardian: Bounded, Explainable Decision Support for Cloud Incidents

A vendor-neutral, simulation-based operational reasoning framework and interactive visual dashboard that organizes cloud incident response into seven inspectable stages—combining telemetry evidence, bounded dependency context, recovery readiness, business impact, and hard policy constraints to produce explainable recommendations.

**Live Interactive Dashboard:** https://cloudguardian-ai.streamlit.app/  
**Core Source Repository:** https://github.com/vikamuhan-reddy/cloudguardian

---

## About

Cloud services emit metrics, logs, traces, configuration states, and events across interdependent resources. Existing monitoring and anomaly-detection tools excel at flagging abnormal signals, yet deciding *how* to respond—scale, restart, fail over, roll back, monitor, or escalate—also requires weighing downstream dependencies, recovery safety, business impact, and organizational policy.

**CloudGuardian** addresses this decision-support gap with a deterministic, resource-centric, seven-stage pipeline (`g1`–`g7`):

1. **g1 · Evidence Extraction** — normalizes target and bounded `k`-hop neighbor telemetry, declared status, distances, edges, and events.
2. **g2 · Situation Assessment** — classifies target severity (`NORMAL`, `WARNING`, `DEGRADED`, `CRITICAL`) from configured thresholds and effective status.
3. **g3 · Root-Cause Candidate Ranking** — ranks stressed observations heuristically using stress, status bonus, graph proximity, and a `0.65×` target-symptom discount.
4. **g4 · Recovery Readiness** — computes weighted safety score `Q` over standby availability, replication health, migration safety, and failover policy.
5. **g5 · Business Impact** — computes weighted stakes score `B` from criticality, affected-user fraction, transaction importance, and SLA severity.
6. **g6 · Policy-Constrained Decision** — enforces hard admissibility filtering before ordered deterministic action rules.
7. **g7 · Explanation Generation** — renders a transparent template explanation of the already-selected action without altering or executing it.

> **Scope note:** CloudGuardian is a deterministic proof-of-concept evaluated in a seeded Python/NetworkX simulator (`seed 42` main, `seed 1,000,045` holdout). It makes no cloud API calls and performs no autonomous remediation.

---

## Features

- **Bounded seven-stage reasoning pipeline (`g1`–`g7`)** with strict data boundaries (ground-truth labels are held outside the pipeline).
- **Hard policy & recovery gating** ensuring unsafe or forbidden actions (e.g., failover without standby, healthy replication, or policy permission) are rejected *before* action selection (`0.0%` policy violations across default and perturbed runs).
- **Seeded multi-topology simulator** covering 8 scenario families across chain, branching, and fan-out graphs (6–14 resources, fault depths 0–4, Gaussian telemetry noise).
- **Transparent baselines** (`Target-only`, `Anomaly-only`, `Fixed-rule`) and an independent feasibility-checked evaluation oracle (`0/500` infeasible labels on both seeds).
- **Reproducible experiment suite (`RQ1`–`RQ4`, Stage Ablation, and `±10%` Cutoff Sensitivity)** with 31 passing `pytest` unit and regression tests.
- **Interactive 5-view Streamlit visual explainer dashboard** (*Start Here*, *Live Walkthrough* with interactive SVG dependency map, *What-If Lab*, *Research Results*, and *How It Works*).
- **Finalized 6-page IEEE LaTeX manuscript** (`code/CloudGuardian_IEEE_6Page.tex`) with 14 sequential verified references and pure-TikZ diagrams.

---

## Requirements

- **Operating System:** 64-bit OS (Windows 10/11, macOS, or Ubuntu/Linux).
- **Development Environment:** Python 3.10 or newer (verified on Python 3.14.5).
- **Core Libraries (`code/requirements.txt`):**
  - `numpy>=1.24`
  - `pandas>=2.0`
  - `networkx>=3.0` (directed dependency graph & bounded `k`-hop traversal)
  - `matplotlib>=3.7` (experiment figure generation)
  - `altair>=5.0` (interactive dashboard charts)
  - `streamlit>=1.50` (interactive web dashboard)
  - `pytest>=7.0` (unit & regression testing)
  - `tabulate>=0.9` (Markdown experiment reports)
- **Version Control & IDE:** Git and VS Code (or any Python IDE).
- **Hosting (Live Demo):** Streamlit Community Cloud (deployed directly from GitHub `main` → `app.py`).

### Quick Start

```bash
cd code
python -m venv .venv
# Windows: .\.venv\Scripts\Activate.ps1   |   macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pytest -q
python -m experiments.run_all --seed 42 --scenario-count 500 --rq4-repetitions 30 --rq4-warmups 5
streamlit run app.py
```

---

## System Architecture

![CloudGuardian Seven-Stage System Architecture](./img/system_architecture.png)

---

## Output

#### Output1 - Interactive Dashboard Landing Page (Start Here)

![CloudGuardian Dashboard Start Here](./img/output1_dashboard_home.png)

#### Output2 - Live Walkthrough: Interactive Dependency Map & Bounded Search Zone (`k = 2`)

![CloudGuardian Live Dependency Map](./img/output2_dependency_map.png)

#### Output3 - Research Results: Stage Ablation & ±10% Threshold Cutoff Sensitivity

![CloudGuardian Ablation and Sensitivity](./img/output3_ablation_sensitivity.png)

#### Output4 - Experiment Summary Figure (Ablation & Cutoff Sensitivity)

![RQ5 Ablation and Sensitivity Figure](./img/rq5_ablation_sensitivity.png)

### Key Measured Metrics (Simulation-Based)

| Evaluation | Measured Result | Notes |
|---|---|---|
| **RQ1 · Top-1 Cause Identification (`k = 0 / 1 / 2`)** | **14.2% / 61.4% / 74.2%** | `n = 438` labeled cases (`seed 42`); `100%` inside `k`, `0%` beyond `k` |
| **RQ2 · Controlled Context Checks** | **6 / 6 matched** (`0` violations) | Single-factor toggles (`standby`, `impact`, `policy`, `replication`, `migration`) |
| **RQ3 · Synthetic-Rubric Agreement (`n = 500`, holdout `1,000,045`)** | **82.4%** (`412/500`, **0.0%** viol.) | vs. Fixed-rule **9.8%** (`8.4%` viol.); Anomaly-only alert detection **100.0%** (separate task) |
| **RQ4 · Local Runtime at 500 Nodes (`k = 2`)** | **4.160 ± 0.936 ms** (`p95 6.244 ms`) | Traversal mean **0.0102 ms** (local single-host chain timing) |
| **Stage Ablation (w/o `g6` filter / w/o `g4+g5+g6`)** | **14.8% / 37.0%** policy violations | Full pipeline maintains **0.0%** violations |
| **±10% Cutoff Sensitivity (11 perturbations)** | **79.2%–84.8%** (**0.0%** violations) | Max swing `±3.2 pp`, driven by `low_impact` vs. categorical rubric |
| **Automated Test Suite (`pytest`)** | **31 / 31 passed** | Includes `0/500` infeasible oracle-label regression tests on both seeds |

*Note: All metrics are controlled, simulator-specific proof-of-concept measurements, not claims of real-world cloud accuracy, causal proof, or production scalability.*

---

## Results and Impact

CloudGuardian demonstrates that cloud incident decision support can be decomposed into transparent, independently inspectable stages where policy and recovery prerequisites act as hard safety gates before any recommendation is produced:

- **Reduced misattribution within bounded context:** Expanding dependency visibility from `k = 0` to `k = 2` lifts synthetic top-1 cause recovery from `14.2%` to `74.2%`, avoiding false attribution to symptomatic front-end services.
- **Zero modeled policy violations:** Hard admissibility filtering in `g6` eliminates all observed policy and prerequisite violations across 500 holdout scenarios and all 11 `±10%` cutoff perturbations (whereas removing the filter introduces `14.8%` violations).
- **Accessible explainability for everyone:** The deployed dashboard ([cloudguardian-ai.streamlit.app](https://cloudguardian-ai.streamlit.app/)) lets both technical and non-technical stakeholders explore live dependency maps, flip operational assumptions in the *What-If Lab*, and audit every score and rule firing.
- **Foundation for future validation:** The repository establishes a clean, reproducible baseline (`code/`) ready for future extensions with independently authored expert-annotated incidents, learned temporal anomaly/log detectors, graded readiness scores, and provider-specific cloud adapters.

---

## Articles published / References

**Project Paper Draft:** `code/CloudGuardian_IEEE_6Page.tex` — *CloudGuardian: Bounded, Explainable Decision Support for Cloud Incidents* (Shobana M, Praveen KP, Vikamuhan Reddy, and Pavithra S; Saveetha Engineering College, Chennai, India).

1. M. Armbrust *et al.*, “A view of cloud computing,” *Commun. ACM*, vol. 53, no. 4, pp. 50–58, Apr. 2010, doi: 10.1145/1721654.1721672.
2. A. N. Toosi, R. N. Calheiros, and R. Buyya, “Interconnected cloud computing environments: Challenges, taxonomy, and survey,” *ACM Comput. Surv.*, vol. 47, no. 1, Art. no. 7, pp. 1–47, May 2014, doi: 10.1145/2593512.
3. P. Notaro, J. Cardoso, and M. Gerndt, “A survey of AIOps methods for failure management,” *ACM Trans. Intell. Syst. Technol.*, vol. 12, no. 6, Art. no. 81, pp. 1–45, Nov. 2021, doi: 10.1145/3483424.
4. H. Xu *et al.*, “Donut: Unsupervised anomaly detection via variational auto-encoder for seasonal KPIs in web applications,” in *Proc. Web Conf. (WWW)*, 2018, pp. 187–196, doi: 10.1145/3178876.3185996.
5. M. Du, F. Li, G. Zheng, and V. Srikumar, “DeepLog: Anomaly detection and diagnosis from system logs through deep learning,” in *Proc. ACM SIGSAC Conf. Comput. Commun. Secur. (CCS)*, 2017, pp. 1285–1298.
6. M. Kim, R. Sumbaly, and S. Shah, “Root cause detection in a service-oriented architecture,” in *Proc. ACM SIGMETRICS*, 2013, pp. 93–104.
7. J. Thalheim *et al.*, “Sieve: Actionable insights from monitored metrics in distributed systems,” in *Proc. 18th ACM/IFIP/USENIX Middleware Conf.*, 2017, pp. 14–27, doi: 10.1145/3135974.3135977.
8. P. Wang *et al.*, “CloudRanger: Root cause identification for cloud native systems,” in *Proc. IEEE/ACM Int. Symp. Cluster, Cloud Grid Comput. (CCGRID)*, 2018, pp. 492–502, doi: 10.1109/CCGRID.2018.00076.
9. P. Chen, Y. Qi, and D. Hou, “CauseInfer: Automated end-to-end performance diagnosis with hierarchical causality graph in cloud environment,” *IEEE Trans. Services Comput.*, vol. 12, no. 2, pp. 214–230, Mar./Apr. 2019, doi: 10.1109/TSC.2016.2607739.
10. L. Wu, J. Tordsson, E. Elmroth, and O. Kao, “MicroRCA: Root cause localization of performance issues in microservices,” in *Proc. IEEE/IFIP Netw. Oper. Manage. Symp. (NOMS)*, 2020, pp. 1–9, doi: 10.1109/NOMS47738.2020.9110353.
11. A. Ikram *et al.*, “Root cause analysis of failures in microservices through causal discovery,” in *Proc. Adv. Neural Inf. Process. Syst. (NeurIPS)*, 2022.
12. B. Żurkowski and K. Zieliński, “Root cause analysis for cloud-native applications,” *IEEE Trans. Cloud Comput.*, vol. 12, no. 1, pp. 232–250, Jan.–Mar. 2024, doi: 10.1109/TCC.2024.3358823.
13. L. Zhang *et al.*, “A survey of AIOps in the era of large language models,” *arXiv preprint arXiv:2507.12472*, 2025, doi: 10.48550/arXiv.2507.12472.
14. E. B. Wilson, “Probable inference, the law of succession, and statistical inference,” *J. Amer. Statist. Assoc.*, vol. 22, no. 158, pp. 209–212, Jun. 1927, doi: 10.1080/01621459.1927.10502953.
