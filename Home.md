# NIAEFEUP Infrastructure Wiki (`niployments`)

Welcome to the **niployments** wiki - documentation for NIAEFEUP's Kubernetes infrastructure, development environments, platform operations, and hosted services.

---

## Quick Start

### Developing & Testing Locally
1. Install required tools: [Dev Prerequisites & Tools](Dev-Prerequisites)
2. Spin up a local cluster (Vagrant Digital Twin or Kind): [Development Clusters](Development-Cluster)

### Operating Production
- Understand service dependencies & deployment order: [Architecture & Dependencies](Architecture-and-Dependencies)
- Manage nodes, RKE2, and kubeconfig access: [Cluster Management](Cluster-Management)
- Manage PostgreSQL / MongoDB or Longhorn storage: [Databases & Storage](Databases-and-Storage)
- Automate image builds & rollouts: [CI/CD (Harbor & Keel)](Harbor-and-Keel-CICD)
- Planned (production only, not deployed yet): [Secrets Management (Vault)](Secrets-Management)

### Services & Troubleshooting
- Browse all service runbooks: [Services Index](Services-Index)
- Recover PVCs or debug common issues: [Troubleshooting & PVC Recovery](Troubleshooting)
