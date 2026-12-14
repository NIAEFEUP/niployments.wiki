# NIAEFEUP Infrastructure Wiki (`niployments`)

Welcome to the **niployments** wiki - documentation for NIAEFEUP's Kubernetes infrastructure, development environments, platform operations, and hosted services.

---

## Quick Start

### Developing & Testing Locally
1. Install required tools: [[Dev-Prerequisites|Dev Prerequisites & Tools]]
2. Spin up a local cluster (Vagrant Digital Twin or Kind): [[Development-Cluster|Development Clusters]]

### Operating Production
- Understand service dependencies & deployment order: [[Architecture-and-Dependencies|Architecture & Dependencies]]
- Manage nodes, RKE2, and kubeconfig access: [[Cluster-Management|Cluster Management]]
- Manage PostgreSQL / MongoDB or Longhorn storage: [[Databases-and-Storage|Databases & Storage]]
- Automate image builds & rollouts: [[Harbor-and-Keel-CICD|CI/CD (Harbor & Keel)]]
- Planned (production only, not deployed yet): [[Secrets-Management|Secrets Management (Vault)]]

### Services & Troubleshooting
- Browse all service runbooks: [[Services/Services-Index|Services Index]]
- Recover PVCs or debug common issues: [[Troubleshooting|Troubleshooting & PVC Recovery]]
