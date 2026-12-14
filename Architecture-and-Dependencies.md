# Architecture & Service Dependencies

This document provides a comprehensive map of all services running in **NIployments**, how they interconnect, and the strict **topological deployment sequence** ("what we need to deploy first") required to bootstrap or maintain the cluster.

---

## 1. Deployment Roadmap ("What We Need to Deploy First")

When bootstrapping the cluster from scratch or recreating an environment, services **must be deployed in topological order** from Phase 0 to Phase 4. Deploying a phase out of order will result in CrashLoopBackOff pods, failing PVCs, or missing certificates.

```mermaid
flowchart LR
    P0["Phase 0: Base Networking & Foundation<br/>1st: CNI, Pod Network, CoreDNS"]
    P1["Phase 1: Core Cluster Primitives & Storage<br/>2nd: StorageClasses, Ingress, Certs, Secrets"]
    P2["Phase 2: Platform Operations & CI/CD<br/>3rd: Image Registry, Keel, Monitoring"]
    P3["Phase 3: Shared Stateful Databases<br/>4th: PostgreSQL HA, MongoDB, Valkey"]
    P4["Phase 4: Applications & Consumer Workloads<br/>5th: TTS, Início, Plausible, TEUP, AEFEUP, etc."]

    P0 --> P1 --> P2 --> P3 --> P4
```

---

### Phase 0: Base Networking & Cluster Foundation (Deploy 1st)
> **Goal**: Ensure pods can communicate, obtain IP addresses, resolve internal names, and route external traffic.

1. **Kubernetes Control Plane / Nodes**:
   - Provision nodes via RKE2 (or Kind in development).
2. **Cilium CNI & L2 Announcement** (`kube-system`):
   - **Why first**: Kubernetes cannot start any workload pods until the CNI is ready.
   - **Provides**: Pod-to-Pod network policies, BGP peering, and the external LoadBalancer IP pool (`172.28.0.0/16` in dev, `10.10.0.0/24` in production).
   - **Script**: `./services/cilium/deploy.sh`
3. **CoreDNS**:
   - **Provides**: Internal cluster service discovery (`<service>.<namespace>.svc.cluster.local`).

---

### Phase 1: Core Cluster Primitives & Storage (Deploy 2nd)
> **Goal**: Provide storage dynamic provisioners, ingress controllers, TLS certificate issuers, and cross-namespace secret synchronization.

1. **Longhorn Distributed Storage** (`longhorn-system`):
   - **Why now**: All stateful services (databases, image registry, logs) require a `StorageClass`.
   - **Provides**: Distributed block storage and StorageClasses (`longhorn-strict-local`, `longhorn-locality-retain`, `longhorn-locality-no-backup`). In dev, simulated via fake storage classes.
   - **Script**: `./services/storage/longhorn/deploy.sh <values-file>`
2. **Cert-Manager** (`cert-manager`):
   - **Why now**: Ingress routes need TLS certificates before accepting traffic.
   - **Provides**: ACME Let's Encrypt `ClusterIssuer` (`letsencrypt-production`, `letsencrypt-staging`) using Cloudflare DNS01 challenge solver.
   - **Script**: `./services/cert-manager/deploy.sh` (or `deploy-dev.sh`)
3. **Traefik Ingress Controller** (`kube-system`):
   - **Why now**: Applications expose HTTP/HTTPS endpoints via Traefik's `IngressRoute` CRD.
   - **Provides**: Reverse proxy, SSL termination, and routing for entrypoints `web` (:80) and `websecure` (:443).
   - **Script**: `./services/traefik/deploy.sh`
4. **ClusterSecret / Replicator** (`clustersecret` / `kube-system`):
   - **Why now**: Docker pull credentials (`harbor-pull-secret`) and wildcard certs must be replicated automatically across application namespaces.
   - **Script**: `./services/cluster-secret/deploy.sh` & `./services/replicator/deploy.sh`
5. **External-DNS** (`external-dns`):
   - **Provides**: Automatic DNS record management on Cloudflare for hosts declared in IngressRoutes.
   - **Script**: `./services/external-dns/deploy.sh`
6. **NFS Provisioner** (`storage`):
   - **Provides**: The `niployments-hdd-nfs` StorageClass for high-capacity bulk file storage.

---

### Phase 2: Platform Operations & CI/CD (Deploy 3rd)
> **Goal**: Establish the internal image registry, deployment automation, and observability.

1. **Harbor Image Registry** (`image-registry`):
   - **Prerequisites**: Longhorn StorageClasses, Traefik IngressRoute, Cert-Manager TLS certificate.
   - **Provides**: Private container registry (`registry.niaefeup.pt`) hosting images for all NI applications.
   - **Script**: `./services/image-registry/deploy.sh` (or `deploy-dev.sh`)
2. **Harbor Pull Secret Replicator**:
   - **Prerequisites**: Harbor user/robot credentials and ClusterSecret operator.
   - **Provides**: `harbor-pull-secret` injected into `tts`, `inicio`, `website-ae`, `ni-website`, `plausible-ni`, etc.
   - **Manifest**: `./services/cluster-secret/01-harbor-pull-secret.yaml`
3. **Keel Operator** (`image-registry`):
   - **Prerequisites**: Harbor image registry, Kubernetes API.
   - **Provides**: Automatic rollout of updated pods when new images are pushed to Harbor (webhook listener or periodic poll).
4. **Monitoring Stack** (`monitoring`):
   - **Prerequisites**: Longhorn storage for Loki and Prometheus TSDB volumes.
   - **Provides**: Prometheus (metrics), Loki (log aggregator), and Grafana (dashboards).
   - **Script**: `./services/monitoring/deploy.sh`

---

### Phase 3: Shared Stateful Databases (Deploy 4th)
> **Goal**: Provision the persistent databases needed by user-facing applications.

1. **CloudNativePG (PostgreSQL HA)** (`pg`):
   - **Prerequisites**: Longhorn `storageClass: longhorn-strict-local-no-backup`, Cloudflare R2 backup credentials.
   - **Provides**: 3-instance PostgreSQL HA cluster (`cnpg-cluster-rw.pg.svc.cluster.local:5432`) with automated Barman backups to Cloudflare R2.
   - **Users & DBs created**:
     - `tts`, `tts-staging`, `tts-beta`
     - `inicio` & `inicio-staging`
     - `website-ae`
     - `plausible`
   - **Script**: `./services/databases/postgresql/deploy-cnpg-prod.sh` (or `deploy-cnpg-dev.sh`)
2. **MongoDB Community Cluster** (`mongodb`):
   - **Prerequisites**: Longhorn `storageClass: longhorn-locality-retain`.
   - **Provides**: 3-member MongoDB ReplicaSet (`mongodb-apps`) managed by MongoDB Community Operator.
3. **Valkey (Redis)** (`valkey`):
   - **Prerequisites**: Longhorn storage.
   - **Provides**: In-memory caching and Redis-compatible key-value store with Sentinel HA.
   - **Script**: `./services/databases/valkey/deploy.sh`

---

### Phase 4: Applications & Consumer Workloads (Deploy 5th)
> **Goal**: Deploy end-user services once all networking, storage, secrets, and databases are operational.

Each application in this phase can be deployed independently, provided Phase 0 through 3 prerequisites are satisfied.

| Application | Namespace | Data / Storage Dependency | Ingress / Host | Image Source |
| :--- | :--- | :--- | :--- | :--- |
| **TTS (Horários FEUP)** | `tts` / `tts-staging` / `tts-beta` | PostgreSQL (`tts`, `tts-staging`, `tts-beta`), Harbor pull secret | `tts.niaefeup.pt`, `tts-staging.niaefeup.pt`, `ni.fe.up.pt/tts` | `registry.niaefeup.pt/niaefeup/tts-be`, `tts-fe` |
| **TTS Scrappers** | `tts` / `tts-staging` | PostgreSQL, Harbor pull secret | None (CronJobs) | `registry.niaefeup.pt/niaefeup/uporto-schedule-scrapper` |
| **Plausible Analytics** | `plausible-ni` | Longhorn PVC (`plausible-events-db-no-backup`), PostgreSQL (`plausible`) | `plausible.niaefeup.pt` | `ghcr.io/plausible/community-edition`, ClickHouse |
| **Início Portal & WS** | `inicio` / `inicio-staging` | PostgreSQL (`inicio`, `inicio-staging`), Harbor pull secret | `inicio.niaefeup.pt`, `inicio-staging.niaefeup.pt` | `registry.niaefeup.pt/niaefeup/inicio`, `inicio-ws` |
| **AEFEUP Website** | `website-ae` | Harbor pull secret | `aefeup.pt`, `www.aefeup.pt` | `registry.niaefeup.pt/niaefeup/website-ae` |
| **NI Website** | `ni-website` | Harbor pull secret, Cert-Manager TLS | `niaefeup.pt`, `ni.fe.up.pt` | `registry.niaefeup.pt/niaefeup/website-niaefeup-frontend` |
| **TEUP Website** | `teup-website` | Longhorn PVC (`teup-images-pvc`), Harbor pull secret | `teup.pt`, `www.teup.pt`, `teup.niaefeup.pt` | `registry.niaefeup.pt/teup/website-frontend`, `website-api` |
| **MiniCraft** | `minicraft` | Longhorn PVC (`minicraft-data-pvc`, `longhorn-locality-no-backup`) | Traefik TCP `25565` to Service port `30565` | `itzg/minecraft-server`, `helm/minecraft` |

---

## 2. Dependency & Blast Radius Analysis

Understanding dependencies is critical for evaluating outages and maintenance windows:

### What happens if a core component fails?

| Component | Failure Impact (Blast Radius) | Workaround / Recovery |
| :--- | :--- | :--- |
| **PostgreSQL (`cnpg-cluster`)** | **CRITICAL**: Outage for TTS, Início, and Plausible. | CNPG automatically promotes healthy replica. Disaster recovery restores Barman backups from Cloudflare R2. |
| **Longhorn Storage** | **CRITICAL**: Pods using persistent volumes (databases, Harbor, Loki, Minecraft) enter I/O hang or CrashLoop. Stateless apps remain running in memory until pod restart. | Check Longhorn UI, verify iSCSI daemon and disk mounts on physical nodes. |
| **Traefik Ingress** | **HIGH**: External traffic cannot reach any web service (`*.niaefeup.pt`). Internal pod communication via Service IPs remains unaffected. | Verify Traefik pods in `kube-system` and Cilium LoadBalancer IP assignment. |
| **Harbor Image Registry** | **MEDIUM**: Running pods continue unaffected. However, new deployments, pod restarts on new nodes, and Keel auto-updates cannot pull images. | Fix Harbor deployment or temporarily point image pull secret to backup registry. |
| **Keel Operator** | **LOW**: Auto-deployment of new image tags pauses. Existing workloads continue running normally. | Manual deployments with `kubectl set image` or restart Keel pod. |
| **Cert-Manager** | **LOW (short term)**: Existing certificates remain valid until expiry. New certificates or renewals will fail. | Check Cloudflare API token secret and ACME issuer logs. |

---

## 3. Related Documentation

- [[Harbor-and-Keel-CICD|CI/CD (Harbor & Keel)]]: How Keel and Harbor manage image lifecycles.
- [[Databases-and-Storage|Databases & Storage]]: PostgreSQL (CNPG), MongoDB, Longhorn configuration, and creating new databases.
- [[Dev-Prerequisites|Dev Prerequisites & Tools]] & [[Development-Cluster|Development Clusters]]: Local environment prerequisites and development cluster guide.
- [[Services/Services-Index|Services Index]]: Per-service runbooks and operational checklists.
