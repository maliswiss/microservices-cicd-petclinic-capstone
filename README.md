# 🚀 Microservices CI/CD Capstone — Spring PetClinic on Rancher/RKE

> **The capstone: a complete CI/CD platform for the Spring PetClinic microservices application. Jenkins orchestrates build → test → code-quality → package → registry → deploy, using Nexus as the artifact/Docker registry and Rancher/RKE as the Kubernetes platform — every server provisioned with Terraform.**

[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![Rancher](https://img.shields.io/badge/Rancher-0075A8?style=flat-square&logo=rancher&logoColor=white)](https://www.rancher.com/)
[![Kubernetes](https://img.shields.io/badge/RKE-326CE5?style=flat-square&logo=kubernetes&logoColor=white)](https://rke.docs.rancher.com/)
[![Nexus](https://img.shields.io/badge/Nexus-1B1C30?style=flat-square&logo=sonatype&logoColor=white)](https://www.sonatype.com/products/nexus-repository)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)](https://www.terraform.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)

---

## 📖 Engineering Notes — MALI GIBB Informatik HF

This is the **capstone** — it brings together every tool from the earlier
projects (Docker, Ansible, Terraform, Jenkins, Kubernetes) into one coherent
platform. The application is **Spring PetClinic**, decomposed into
microservices, and the goal is a full continuous-delivery pipeline that takes a
git push all the way to a running deployment on a managed Kubernetes cluster.

The platform spans **four dedicated, Terraform-provisioned servers**:
- a **Jenkins server** that orchestrates the pipeline,
- a **dev server** for build/test/code-quality (SonarQube),
- a **Nexus server** acting as artifact repository and Docker registry,
- a **Rancher** control plane managing an **RKE** Kubernetes cluster where the
  microservices actually run.

The engineering value is in **how the pieces connect** — the separation of
concerns across servers, the flow of artifacts from build to registry to
cluster, and the fact that the entire platform is reproducible from Terraform
code.

### 🧩 Understanding the Architecture (the mental model)

Think of the whole platform as an **automated publishing house that prints and
distributes a book**.

- **Jenkins** is the *editor-in-chief*. Nothing moves without their say-so;
  they coordinate every department in the right order and halt the press if
  anything is wrong.
- **The dev server (build + SonarQube)** is the *proofreading and quality
  desk* — it compiles the manuscript (Maven build), checks it reads correctly
  (tests), and runs it past the style editor (SonarQube) before anything is
  printed.
- **Docker packaging** is the *printing press* — it turns the approved
  manuscript into identical, sealed copies (container images) that look the
  same no matter where they're opened.
- **Nexus** is the *warehouse and distribution centre* — every printed copy
  (artifact / image) is catalogued and stored, ready to be shipped to any store
  on demand.
- **Rancher** is the *regional distribution manager* — it oversees all the
  bookstores (the Kubernetes cluster), deciding which store gets which copies
  and keeping the shelves stocked.
- **The RKE cluster** is the *network of bookstores* where customers actually
  pick up the book (where the PetClinic microservices serve real users).
- **Terraform** is the *construction firm* that built every building in this
  chain — the editor's office, the quality desk, the warehouse, the manager's
  HQ — all from one set of blueprints, so the entire operation can be rebuilt
  identically anywhere.

The payoff: an author (developer) submits a manuscript (git push), and without
further human effort, a proofread, quality-checked, printed, warehoused, and
distributed book (a deployed, tested microservice) reaches the stores —
repeatably, with a quality gate at every step.

### 🎯 Project Goals

- Build a **full CI/CD platform** for a microservices application
- Provision **four dedicated servers** entirely with Terraform
- Orchestrate **build → test → quality → package → publish → deploy** in Jenkins
- Use **Nexus** as the artifact repository and Docker registry
- Manage Kubernetes with **Rancher / RKE**
- Enforce **code-quality gates** (SonarQube) before deployment

### 🛠️ What I Built

| Server / component | Technology | Role |
|--------------------|-----------|------|
| **Jenkins server** | Jenkins + Terraform | Pipeline orchestration |
| **Dev server** | Maven + SonarQube | Build, test, code quality |
| **Nexus server** | Sonatype Nexus | Artifact repo + Docker registry |
| **Rancher server** | Rancher | Kubernetes cluster management |
| **RKE cluster** | Rancher Kubernetes Engine | Runs the microservices |
| **Infrastructure** | Terraform (per server) | Reproducible provisioning |
| **IAM policies** | JSON | RKE control-plane + etcd/worker roles |

### 🧠 Key Technical Learnings

- **Separation of concerns across servers** — Jenkins orchestrates, the dev
  server builds, Nexus stores, Rancher deploys; each does one job
- **Artifact promotion** — build once, store in Nexus, deploy that exact
  artifact; never rebuild between environments
- **Nexus as a Docker registry** — a private registry keeps images close and
  under control instead of relying on a public one
- **Rancher vs raw kubectl** — Rancher adds a management layer (UI, RBAC,
  multi-cluster) over plain Kubernetes
- **RKE IAM roles** — the control-plane and etcd/worker nodes need distinct IAM
  policies (least privilege per node role)
- **Terraform per server** — each server has its own Terraform module with its
  own variables, keeping the platform modular

### 🧩 Problems I Solved

| Problem | Root Cause | Solution |
|---------|-----------|----------|
| SSH key names hardcoded in tfvars | Personal key name in source | Renamed to placeholder, moved tfvars to `.example` (gitignored) |
| IAM policy files carried project-specific names | Branded resource names | Renamed to neutral `petclinic-rke-*` |
| Servers tightly coupled | Everything on one box | Split into four Terraform-provisioned servers, one role each |
| Rebuilding artifacts per environment | No central registry | Nexus stores artifacts once; deploys pull the same image |
| No quality gate before deploy | Tests only | Added SonarQube code-quality stage on the dev server |
| Cluster management by hand | Raw kubectl | Rancher provides managed cluster operations |

---

## 🗂️ Repository Structure

```
microservices-cicd-petclinic-capstone/
│
├── 📁 jenkins-server/          ← Terraform for the Jenkins orchestrator
│   ├── jenkins-server.tf
│   ├── jenkins_variables.tf
│   ├── jenkins.auto.tfvars.example
│   └── jenkinsdata.sh
│
├── 📁 nexus-server/            ← Terraform for the Nexus registry
│   ├── nexus-server.tf
│   ├── nexus-vars.tf
│   └── nexus.auto.tfvars.example
│
├── 📁 rancher-server/          ← Terraform + IAM for Rancher/RKE
│   ├── rancher.tf
│   ├── secgr.tf
│   ├── variable.tf
│   ├── rancherdata.sh
│   ├── petclinic-rke-controlplane-policy.json
│   └── petclinic-rke-etcd-worker-policy.json
│
├── 📁 dev-server/              ← Terraform for the build/test server
│   ├── dev-server.tf
│   ├── dev-variable.tf
│   ├── dev.auto.tfvars.example
│   └── petclinicserver-userdata.sh
│
├── 📁 architecture/
│   ├── capstone-architecture.dot / .png / .svg   ← Graphviz diagrams
│   └── pipeline-stages.dot / .png / .svg
│
├── 📁 docs/
│   └── lessons-learned.md
│
├── 📁 screenshots/
│   └── README.md
│
├── 📄 .gitignore
├── 📄 LICENSE
└── 📄 README.md
```

---

## 🏗️ Full Platform Architecture

![Capstone Architecture](./architecture/capstone-architecture.png)

```mermaid
graph TB
    Dev[Developer] --> Jenkins[Jenkins Server]
    Jenkins --> DevSrv[Dev Server: build/test/SonarQube]
    Jenkins --> Nexus[Nexus: registry]
    Jenkins --> Rancher[Rancher]
    Nexus --> RKE[RKE cluster: PetClinic]
    Rancher --> RKE
    User[End user] --> RKE
```

> Diagrams authored as **Graphviz DOT** (`architecture/*.dot`), rendered to PNG/SVG.

---

## 🔁 Pipeline Stages

![Pipeline Stages](./architecture/pipeline-stages.png)

build → unit test → code quality (SonarQube) → package (Docker) → push (Nexus)
→ deploy (RKE) → smoke test.

---

## 🔐 Secret Management

No real secrets are committed.

| Item | How it's handled |
|------|------------------|
| SSH key names | Placeholders in `*.auto.tfvars.example`; real `*.auto.tfvars` gitignored |
| AWS access | EC2 **instance IAM roles** (control-plane / etcd-worker policies), not keys |
| Registry / SonarQube credentials | Jenkins **credential store**, referenced by ID |
| Terraform state | Gitignored; for teams, a remote encrypted backend |

The committed `.tfvars.example` files contain only placeholder values
(`mykey = "your-key-name"`). The `.gitignore` blocks `*.auto.tfvars`,
`*.tfstate`, `*.pem`, `*.key`, `.env`, and cloud credentials.

---

## ⚡ Quick Start

Each server is its own Terraform module. Provision in order:

```bash
# 1. Nexus (registry)
cd nexus-server && cp nexus.auto.tfvars.example nexus.auto.tfvars  # edit key name
terraform init && terraform apply

# 2. Rancher (then create the RKE cluster via Rancher UI)
cd ../rancher-server && terraform init && terraform apply

# 3. Dev + Jenkins servers
cd ../dev-server     && terraform init && terraform apply
cd ../jenkins-server && terraform init && terraform apply
```

Then configure the Jenkins pipeline to build PetClinic, push to Nexus, and
deploy to the RKE cluster.

See [`docs/lessons-learned.md`](./docs/lessons-learned.md) for the deeper notes.

---

## 📜 Course Context

- **Topic:** End-to-end microservices CI/CD platform (capstone)
- **Programme:** HF Informatik (Plattformentwicklung) @ GIBB Bern
- **Workshop:** DevOps practical training — final project

---

## 👤 Author

**MALI GIBB Informatik HF**
HF Informatik (Plattformentwicklung) @ GIBB Bern

---

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](./LICENSE) file for details.

---

> **Important note:** AI tools were used to support parts of the documentation and boilerplate, as is common in modern development workflows. All content has been reviewed, verified, and any unclear sections were worked through for full understanding.
