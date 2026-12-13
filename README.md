# Tiago Fonseca

AI Tech Lead, ML systems engineer and PhD researcher based in Porto, Portugal.

I lead applied AI systems from problem definition to live 24/7 operation, writing the core multi-agent reinforcement learning, mathematical optimisation, backend and job-orchestration code myself. I am finishing my PhD in Informatics Engineering at FEUP (University of Porto, thesis under review) and lead up to seven full-time researchers and engineers at the SoftCPS Research Group (ISEP and INESC TEC).

- **[Website](https://calofonseca.github.io/)** · **[CV (PDF)](https://github.com/calofonseca/calofonseca/blob/main/CV_Tiago_Fonseca.pdf)**
- [LinkedIn](https://www.linkedin.com/in/tiago-calof/)
- [Google Scholar](https://scholar.google.com/citations?user=NJ7znM0AAAAJ) (19 peer-reviewed publications, 287 citations)

---

## Featured Open Source & Systems

| Project | Role | Overview |
| --- | --- | --- |
| [**CityLearn**](https://github.com/citylearn-project/CityLearn) *(LF Energy · Linux Foundation)* | Lead Maintainer | Open-source Python simulation and RL benchmark for buildings, solar PV, batteries, EVs, dynamic pricing and grid flexibility (666 stars, 229 forks, 20,000+ six-month PyPI downloads). Authored EVLearn and led v3 across 21+ releases with strict non-leakage causality and 1,654 pytest checks. |
| [**Algorithms**](https://github.com/Soft-CPS-Research-Group/Algorithms) | Lead Author | PyTorch training, benchmarking and ONNX export suite for energy community controllers, including entity-token attention TI-MARL, MADDPG, MATD3, Transformer policies and weekly MILP oracles (390+ commits and 50+ pull requests in the past year). |
| [**Batuta**](https://github.com/Soft-CPS-Research-Group/batuta) ([docs](https://soft-cps-research-group.github.io/batuta/)) | Creator | Async Python, FastAPI, PostgreSQL and MCP job orchestrator scheduling and monitoring containerised PyTorch training and evaluation runs across Docker, Kubernetes, NVIDIA Blackwell GPUs and EuroHPC SLURM. |
| [**energAIze UI**](https://github.com/Soft-CPS-Research-Group/energaize_ui) | Lead Author | Apache-2.0 React 18 and TypeScript operations console for managing renewable energy communities, household equipment, forecasting pipelines, KPIs and AI training runs. |
| [**energAIze Inference**](https://github.com/Soft-CPS-Research-Group/energAIze_inference) & [**Fail-Safe**](https://github.com/Soft-CPS-Research-Group/energAIze_fail_safe) | Technical Lead | Production ONNX Runtime inference API and deterministic pre-dispatch safety checks with rule-based fallback used in live grid control. |
| **Private Production & Research Systems** *(35+ private repositories)* | Technical Lead | Private organisation repositories behind live OPEVA and 37-home DEMFLEX operations (980+ private contributions in the past year). Covers six Dockerised async FastAPI and PostgreSQL microservices, four RabbitMQ brokers, 27 live telemetry collectors, forecasting pipelines and partner integration services. |

---

## Live Deployments & Research

- **OPEVA (in production):** PyTorch multi-agent RL deployed with an EV-charging partner across an office (19 chargers, 446 kW), a solar-equipped factory, stationary batteries and nine homes, cutting average monthly electricity costs by **12.8%** and raising renewable energy use by about **7%**.
- **DEMFLEX (live pilot, 37 homes):** Reconfigurable entity-token attention **TI-MARL** running with zero-shot transfer across changing site equipment, ONNX Runtime serving, deterministic pre-dispatch checks and solar and demand forecasting services.
- **Causal benchmarking:** Built a 400-site multi-year synthetic renewable energy community generator in PyArrow and Parquet to evaluate RL policies against MPC, MILP and heuristic baselines under sensor faults and asset changes before rollout.

---

## Selected Publications

- **T. Fonseca**, L. L. Ferreira, A. Sousa, A. Mohammadi, Z. Nagy. *CityLearn v3: A Configurable Simulation and Evaluation Framework for Realistic Control Studies of Renewable Energy Communities.* Preprint, [arXiv:2609.21570](https://arxiv.org/abs/2609.21570), 2026.
- **T. Fonseca**, C. Sousa, R. Venâncio, P. Pires, R. Severino, P. Rodrigues, P. Paiva, L. L. Ferreira. *Control of Renewable Energy Communities using AI and Real-World Data.* IEEE ETFA, 2025.
- **T. Fonseca**, L. L. Ferreira, B. Cabral, R. Severino, K. Nweye, D. Ghose, Z. Nagy. *EVLearn: Extending the CityLearn Framework with Electric Vehicle Simulation.* Energy Informatics 8, 2025.
- **T. Fonseca**, L. L. Ferreira, B. Cabral, R. Severino, I. Praça. *EnergAIze: Multi Agent Deep Deterministic Policy Gradient for Vehicle-to-Grid Energy Management.* IEEE SmartGridComm, 2024.

---

## Core Stack

- **ML, RL & Optimisation:** Python 3.11+, PyTorch, Gymnasium, PettingZoo, Multi-Agent RL (TI-MARL), MPC / MILP baselines, ONNX Runtime, scikit-learn, PyArrow / Parquet.
- **Systems & Infrastructure:** async FastAPI, Pydantic v2, PostgreSQL, RabbitMQ, Docker (x86 / ARM64), Kubernetes (servers & NVIDIA Jetson), EuroHPC SLURM, MLflow, MCP servers, TypeScript / React, GitHub Actions CI/CD.
