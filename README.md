# Breast Cancer Drug Repurposing Tool — Docker & Kubernetes

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Docker](https://img.shields.io/badge/Docker-Container-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-Deployment-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)

A breast-cancer drug-repurposing web application, containerised with Docker, Docker Compose and Kubernetes. Upload matched normal and tumour gene-expression files, and the app finds differentially expressed genes, looks up drugs that may reverse that expression pattern, and scores the supporting evidence — using real datasets and APIs only, with no demo or fake data. The application code and the Docker deployment are kept in separate folders.

**Author:** Maha Noor Gulzar, BS Bioinformatics, COMSATS University Islamabad  
**License:** MIT — everyone is free to use, copy and modify this code; see [LICENSE](LICENSE).

> **Research and learning only.** Drug-repurposing results are hypotheses for further study, not medical advice or treatment recommendations.

## Workflow

![End-to-end workflow](assets/workflow.svg)

## Architecture

![Deployment architecture](assets/architecture.svg)

## Repository structure

```text
.
├── app/                  # Application code (separate from Docker)
│   ├── app.py            # Gradio application (v5.2, port 7860)
│   ├── requirements.txt  # Python dependencies
│   └── notebook/
│       └── Breast_Cancer_Drug_Repurposing_v5_2_GUI.ipynb
├── docker/               # Docker deployment (separate from app)
│   ├── Dockerfile
│   ├── docker-compose.yml
│   └── .dockerignore
├── kubernetes/           # Kubernetes deployment
│   ├── deployment.yaml
│   └── service.yaml
├── assets/
│   ├── workflow.svg
│   └── architecture.svg
├── README.md
├── LICENSE               # MIT License
└── .gitignore
```

No datasets, secrets or credentials are included.

## Project

The Gradio application analyses breast-cancer gene-expression data and drug evidence using real datasets and APIs, including TCGA-BRCA, METABRIC, PRISM, STRING and L2S2. It includes differential-expression analysis, reversing-drug results, evidence/integrated scoring, ML/DL graphs where labelled data are provided, and a loading/progress bar in the safe v5.2 notebook.

### Alternative options

If an API, dataset download or module does not work, the user can provide data through **Alternative options** by uploading a file, specifying a local path, or entering a direct URL, then selecting **Apply & retry**. Unavailable components remain shown as missing with the reason; fake or placeholder results are not used.

### Known limitation

Hetionet AI link prediction may show **NOT AVAILABLE** if the Hetionet edges file download is invalid/missing. Upload valid Hetionet nodes + edges through Alternative options to enable it. This does not affect the Docker/Kubernetes deployment.

## How the App Works

The app is a Gradio web interface (`app/app.py`, also available as the shareable notebook `app/notebook/Breast_Cancer_Drug_Repurposing_v5_2_GUI.ipynb`). It runs on port **7860**. Step by step:

1. **Upload your data.** On the first screen, upload a matched pair of gene-expression files under **My own Normal / Tumor files** — one Normal file and one Tumor file from the same dataset (for example the matched GSE25066-Normal + GSE25066-Tumor pair). Do not mix files from different datasets, and use gene symbols, not probe IDs.
2. **Add alternative data first (optional, before running).** If an API or download cannot connect, scroll to **Alternative options** on the same screen and add backup data — for example an L2S2 reverse-drugs TSV file, and/or Hetionet nodes + edges files — by upload, local path or direct URL. Then press **Apply alternatives & retry**. This must be done **before** pressing Run analysis, because Run analysis moves you to the next step. Alternatives are optional backups; you do not need all of them.
3. **Run analysis.** Press **Run analysis**. The app validates the files, computes differentially expressed genes (DEGs) between Normal and Tumor, and shows the volcano plot and DEG table (downloadable as `deg_results.csv`). A loading/progress bar shows the current step, percentage and elapsed time, so you can see how much is done.
4. **Analyse the drug.** On the next screen, press **Analyse the drug**. The app queries real sources — including the L2S2 API for drugs that reverse the up/down DEG pattern, plus evidence sources such as ChEMBL, STRING, Open Targets, PubChem and PRISM where available — and combines them into an evidence / integrated score for each candidate drug. This step calls several APIs per drug, so it can take a few minutes; watch the progress bar.
5. **Read the outputs.** You get reversing-drug candidates with their evidence and integrated scores, supporting graphs, and downloadable result files. ML/DL model graphs are produced **only if** real labelled data are provided. Any component that cannot run is shown as missing / NOT AVAILABLE **with the reason** — never as a placeholder or fake result. No demo, simulation or invented data are used anywhere in the app.
6. **If something fails, use the alternative route.** Upload the file, give a local path, or paste a direct URL in **Alternative options**, press **Apply alternatives & retry**, then run again. For example, Hetionet AI link prediction shows NOT AVAILABLE if the Hetionet edges download is invalid; uploading valid Hetionet nodes + edges through Alternative options enables it.

### What the app uses

- **Datasets / APIs (real data only):** TCGA-BRCA, METABRIC, PRISM, STRING and L2S2, with ChEMBL, Open Targets and PubChem evidence lookups.
- **Analysis:** differential-expression analysis (DEG), reversing-drug lookup, evidence/integrated scoring, and ML/DL graphs where labelled data are provided.
- **Interface:** Gradio, with a loading/progress bar in the safe v5.2 notebook.

## 1. Environment

Clone the repository and install the Python dependencies (Python 3.11):

```bash
git clone https://github.com/GMAHANOOR/breast-cancer-drug-repurposing-docker-kubernetes.git
cd breast-cancer-drug-repurposing-docker-kubernetes
pip install -r app/requirements.txt
python app/app.py
```

Then open http://localhost:7860. You can also open `app/notebook/Breast_Cancer_Drug_Repurposing_v5_2_GUI.ipynb` in Google Colab and run all cells; in a fresh Colab session, re-upload your data files (and any L2S2 TSV / Hetionet files) before running. For a containerised setup, use Docker, Docker Compose or Kubernetes below — no local Python install needed.

## 2. Run / Deploy

## Results — Verified Deployment (20 Dec 2026, MacBook Air, Docker Desktop)

- Docker image `breast-cancer-drug-tool:1.0` built successfully.
- Container ran and the app opened at `http://localhost:7860`.
- Datasets loaded in the container: TCGA-BRCA 1106 tumour / 113 normal, METABRIC 1979 patients, PRISM 489 cell lines / 1448 compounds, STRING 16,201 proteins / 236,930 links.
- Docker Compose deployment verified with `docker compose ps`.
- Kubernetes (Docker Desktop) node `desktop-control-plane` reached **Ready** (v1.36.1).
- Deployment and NodePort Service applied; pod reached **1/1 Ready** and the app was accessed through the Kubernetes Service (NodePort 30086 / port-forward).
- Scaling test: deployment scaled to **3 replicas**, three pods Running, then scaled back to 1.
- Self-healing test: pod deleted and Kubernetes automatically created a replacement Running pod.
- Resource fix for dataset loading: Docker memory raised to 10 GiB, pod memory request 2Gi / limit 6Gi, with a startupProbe allowing time for initial downloads.

Full deployment evidence was verified with 28 numbered screenshots covering the Docker, Docker Compose and Kubernetes runs.

### Run with Docker

From the repository root:

```bash
docker build -f docker/Dockerfile -t breast-cancer-drug-tool:1.0 .
docker run -d --name breast-cancer-drug-tool -p 7860:7860 -v breast-cancer-data:/app/data breast-cancer-drug-tool:1.0
```

Open http://localhost:7860

#### Run with Docker Compose

```bash
docker compose -f docker/docker-compose.yml up -d --build
docker compose -f docker/docker-compose.yml ps
```

Open http://localhost:7860

### Run with Kubernetes

```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl apply -f kubernetes/service.yaml
kubectl get pods
kubectl get services
```

Open http://localhost:30086 or use `kubectl port-forward service/breast-cancer-service 7860:7860`.

Scaling and self-healing:

```bash
kubectl scale deployment breast-cancer-deployment --replicas=3
kubectl get pods
kubectl scale deployment breast-cancer-deployment --replicas=1
kubectl delete pod <pod-name>
kubectl get pods -w
```

## 3. Dataset

No datasets are stored in this repository. At runtime the app downloads or connects to real public sources — TCGA-BRCA, METABRIC, PRISM, STRING and L2S2 — or uses the matched Normal/Tumor files you upload yourself. If a download or API cannot connect, provide the data through **Alternative options** (upload, local path or direct URL, then **Apply alternatives & retry**). Missing components are shown as missing with the reason; fake or placeholder results are never substituted.

## 4. Citation

If you use this code, please cite this repository and the original dataset/API sources (TCGA-BRCA, METABRIC, PRISM, STRING, L2S2, ChEMBL, Open Targets, PubChem) according to their own citation guidelines. There is no associated paper for this project.

```text
Maha Noor Gulzar (2026). Breast Cancer Drug Repurposing Tool — Docker & Kubernetes.
GitHub: https://github.com/GMAHANOOR/breast-cancer-drug-repurposing-docker-kubernetes
```

## License

This project is licensed under the **MIT License** — everyone is free to use, copy, modify, merge, publish, distribute, sublicense and/or sell copies of the software, provided the copyright and permission notices are included. The software is provided "as is", without warranty of any kind. See [LICENSE](LICENSE) for the full text.

Copyright (c) 2026 Maha Noor Gulzar.
