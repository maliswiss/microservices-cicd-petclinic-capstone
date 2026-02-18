# Lessons Learned

## What worked well

### Separation across dedicated servers
Splitting the platform into four servers — Jenkins (orchestrate), dev (build/
test), Nexus (store), Rancher (deploy) — kept each concern isolated. A problem
on the build server never touched the registry or the cluster.

### Terraform module per server
Each server has its own Terraform directory with its own variables and tfvars.
This made it possible to provision, change, or destroy one server without
touching the others.

### Nexus as a private registry
Storing built images and artifacts in Nexus meant the pipeline built each
artifact once and every deployment pulled the exact same one — no
"works-on-my-machine" drift between environments.

### Quality gate before deploy
Adding the SonarQube stage on the dev server meant code with quality issues was
caught before it ever reached the cluster.

### Rancher over raw kubectl
Rancher's management layer (UI, RBAC, cluster operations) made running the RKE
cluster far more approachable than raw kubectl for a multi-node setup.

---

## What didn't work the first time

### SSH key names hardcoded in tfvars
The `*.auto.tfvars` files had real key names (`mykey = "clarus"`).

**Fix:** Renamed to placeholders and moved the files to `*.auto.tfvars.example`;
the real tfvars are gitignored.

### IAM policies had branded names
The RKE IAM policy files were named `cw-rke-*`.

**Fix:** Renamed to neutral `petclinic-rke-*` and updated references.

### Everything coupled at first
An early attempt put Jenkins, Nexus, and the build tools on one server. It
worked but was fragile — one reboot took everything down.

**Fix:** Split into dedicated servers, each provisioned separately.

### Rebuilding between environments
Initially each environment rebuilt the artifact, risking subtle differences.

**Fix:** Build once, push to Nexus, deploy that exact image everywhere.

---

## What I'd do differently

### GitOps with Argo CD / Fleet
Instead of Jenkins pushing to the cluster, a GitOps controller (Argo CD, or
Rancher Fleet) would pull desired state from git — more auditable and
self-healing.

### Remote Terraform state
Each server uses local state. A shared remote backend (S3 + DynamoDB lock)
would let a team collaborate safely.

### Secrets in a vault
SSH keys and credentials should live in HashiCorp Vault or AWS Secrets Manager,
injected at deploy time, rather than in tfvars (even gitignored ones).

### Helm for the microservices
Deploying PetClinic's microservices via a Helm chart (like the Kubernetes
project in this portfolio) would make the deployment templated and versioned.

### Consolidate the Terraform
Four separate modules share a lot of boilerplate. A root module with
sub-modules and shared variables would reduce duplication.

---

## Surprises

### The tools compose naturally
Each tool from the earlier projects (Docker, Terraform, Jenkins, Kubernetes)
slotted into this platform with a clear role. The capstone made their
relationships obvious in a way that learning them separately didn't.

### Nexus is more than a registry
Beyond Docker images, Nexus hosts Maven artifacts, npm packages, and more — a
single artifact hub for the whole pipeline.

### Rancher abstracts a lot
Standing up an RKE cluster and managing it through Rancher hid much of the
raw Kubernetes node-bootstrapping complexity.

### Server roles map to pipeline stages
Each server corresponds to a phase of delivery — build (dev), store (Nexus),
deploy (Rancher), orchestrate (Jenkins). The architecture *is* the pipeline.

---

## Skills practiced

- [x] End-to-end CI/CD platform design
- [x] Multi-server Terraform provisioning (4 modules)
- [x] Jenkins pipeline orchestration
- [x] Nexus artifact repository + Docker registry
- [x] Rancher / RKE Kubernetes management
- [x] SonarQube code-quality gate
- [x] Spring PetClinic microservices deployment
- [x] RKE IAM role design (control-plane / etcd-worker)
- [x] Artifact promotion (build once, deploy many)
- [x] Separation of concerns across infrastructure
