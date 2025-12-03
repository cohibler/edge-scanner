# edge-scanner

`edge-scanner` is a portable, Raspberry Pi–based edge node that runs a set of containerized microservices to:

- Discover and profile nearby Wi-Fi networks
- Analyze findings for security weaknesses and anomalies
- Expose results via an API that can be visualized in a dashboard
- Demonstrate secure container and supply-chain practices

The goal of this project is to model a small, self-contained “tactical sensor” that can be deployed at the edge and managed like a modern cloud-native system.

---

## ✨ Features (Planned & Implemented)

- **Raspberry Pi 5 Edge Node**
  - Headless operation (no monitor required)
  - Runs from wall power or a USB-C battery bank

- **Microservices Architecture**
  - `wifi-scanner` – collects Wi-Fi scan data from a USB Wi-Fi adapter
  - `analyzer` – processes scan data for open networks, weak crypto, and anomalies
  - `api` – FastAPI service exposing system status and scan results
  - `container-security` – container image scanning (e.g., Trivy/Grype) *(planned)*

- **Security-Oriented Design**
  - Containers with minimal base images
  - Principle of least privilege for services *(planned)*
  - Supply-chain checks via image scanning *(planned)*

- **Developer-Friendly**
  - Docker/Docker Compose setup
  - Clear repo layout
  - Setup and operations documented in `/docs`

---

## 🧩 Architecture Overview

At a high level:

1. The **Raspberry Pi 5** runs a container runtime (Docker or containerd).
2. A USB Wi-Fi adapter (in monitor/scan mode) feeds data to the **`wifi-scanner`** microservice.
3. Scan results are passed to the **`analyzer`** microservice for processing.
4. The **`api`** service exposes a REST API to:
   - Check node health
   - Retrieve latest findings
5. A future UI or external system can consume that API for dashboards, alerts, or integration into a wider security platform.

An architecture diagram and threat model will live under [`/docs`](./docs) as the project matures.

---

## 🗂️ Repository Structure

Planned layout:

```text
edge-scanner/
├── microservices/
│   ├── wifi-scanner/        # Wi-Fi scanning logic and container
│   ├── analyzer/            # Analysis of scan results
│   ├── api/                 # FastAPI-based API surface
│   └── container-security/  # Image scanning and reporting (planned)
│
├── docs/
│   ├── setup-guide.md       # How to set up the Pi & run the stack
│   ├── architecture.md      # System design & data flows (planned)
│   └── threat-model.md      # Security and STRIDE-style analysis (planned)
│
├── scripts/
│   ├── pi-init.sh           # First-time Pi setup (planned)
│   ├── deploy.sh            # Helper for building/deploying containers (planned)
│   └── start-services.sh    # Helper for starting the stack (planned)
│
├── docker-compose.yml       # Orchestration for local & Pi environments (planned)
├── README.md
└── .gitignore
