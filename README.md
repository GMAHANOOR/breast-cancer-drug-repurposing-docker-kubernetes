# Breast Cancer Drug Repurposing Tool — Docker & Kubernetes

Containerised deployment of a breast-cancer drug-repurposing application using Docker, Docker Compose and Kubernetes. The application code and the Docker deployment are kept in separate folders.

**Author:** Maha Noor Gulzar, BS Bioinformatics, COMSATS University Islamabad  
**Licence:** All Rights Reserved — publicly viewable for educational/portfolio purposes only; no permission to use or copy the code.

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
├── LICENSE               # All Rights Reserved
└── .gitignore
```

No datasets, secrets or credentials are included.

## Project

The Gradio application analyses breast-cancer gene-expression data and drug evidence using real datasets and APIs, including TCGA-BRCA, METABRIC, PRISM, STRING and L2S2. It includes differential-expression analysis, reversing-drug results, evidence/integrated scoring, ML/DL graphs where labelled data are provided, and a loading/progress bar in the safe v5.2 notebook.

### Alternative options

If an API, dataset download or module does not work, the user can provide data through **Alternative options** by uploading a file, specifying a local path, or entering a direct URL, then selecting **Apply & retry**. Unavailable components remain shown as missing with the reason; fake or placeholder results are not used.

### Known limitation

Hetionet AI link prediction may show **NOT AVAILABLE** if the Hetionet edges file download is invalid/missing. Upload valid Hetionet nodes + edges through Alternative options to enable it. This does not affect the Docker/Kubernetes deployment.

## Verified results (20 Dec 2026, MacBook Air, Docker Desktop)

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

## Run with Docker

From the repository root:

```bash
docker build -f docker/Dockerfile -t breast-cancer-drug-tool:1.0 .
docker run -d --name breast-cancer-drug-tool -p 7860:7860 -v breast-cancer-data:/app/data breast-cancer-drug-tool:1.0
```

Open http://localhost:7860

## Run with Docker Compose

```bash
docker compose -f docker/docker-compose.yml up -d --build
docker compose -f docker/docker-compose.yml ps
```

Open http://localhost:7860

## Run with Kubernetes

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

## Licence

All Rights Reserved. See [LICENSE](LICENSE). Publicly viewable for educational/portfolio purposes only; no permission is granted to use, copy, modify or distribute this code without prior written permission.
