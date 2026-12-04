# Firefly III

## Description

[Firefly III](https://www.firefly-iii.org/) is a self hosted personal finance manager. NIFEUP uses it to manage its bank account: recording transactions, organising spending into budgets and categories, and keeping an overview of the balance over time.

The instance is configured in Portuguese (`pt_PT`) with the `Europe/Lisbon` timezone.

**Scope:** production, served at `https://firefly.nifeup.com`. It can also be deployed to the development cluster for testing.

## Architecture and Software Structure

### How it works

Firefly III is installed with the upstream Helm chart [`firefly-iii/firefly-iii`](https://github.com/firefly-iii/kubernetes) (chart `1.10.2`, app `6.7.9`). The chart's own Ingress is disabled; the service is exposed through a Traefik `IngressRoute` and a cert-manager `Certificate` that live in this repository, like every other service.

Everything lives in the `firefly` namespace, except the database, which lives in the shared CloudNativePG cluster in the `pg` namespace.

**Runtime components**

| Component | Kind | Name | Notes |
|---|---|---|---|
| Firefly III app | Deployment | `firefly-iii` | 1 replica, listens on `8080`. Probes hit `/health`. |
| Recurring tasks | CronJob | `firefly-iii-cronjob` | **Disabled by default.** See [Cron job](#cron-job-recurring-tasks). |

**Key resources**

| Resource | Name | Source | Purpose |
|---|---|---|---|
| Namespace | `firefly` | `00-namespace.yaml` | |
| Secret | `firefly-secrets` | `01-secrets.yaml` | `APP_KEY`, `DB_PASSWORD` (and `STATIC_CRON_TOKEN` if the cron job is on). Loaded into the pod as environment variables. |
| Certificate | `firefly-cert` | `02-certificates.yaml` | Let's Encrypt certificate for `firefly.nifeup.com`. |
| IngressRoute | `firefly-https` | `03-ingress-routes.yaml` | Routes `firefly.nifeup.com` on the `websecure` entrypoint to the service. |
| Service | `firefly-iii` | Helm chart | ClusterIP, port `80` to container port `8080`. |
| ConfigMap | `firefly-iii` | Helm chart | Non secret config from `config.env` in `values.yaml`. |
| PVC | `firefly-iii` | Helm chart | 1Gi, `longhorn-locality-retain`, holds uploaded attachments. |

### Data flow

```
Browser
  │ HTTPS
  ▼
Cloudflare (proxied, nifeup.com)
  ▼
Traefik  (websecure, TLS from secret firefly-cert)
  │ IngressRoute firefly-https
  ▼
Service firefly-iii:80 ──► Pod firefly-iii:8080
                              │            │
                              │            └─► PVC firefly-iii (attachments)
                              ▼
                 cnpg-cluster-rw.pg.svc.cluster.local:5432
                 database firefly, role firefly

CronJob firefly-iii-cronjob (optional, daily 03:00)
  └─► curl http://firefly-iii:80/api/v1/cron/<STATIC_CRON_TOKEN>
```

All application data is in Postgres. The only thing on disk is attachments.

### Dependencies

#### Internal dependencies

- **CloudNativePG** (`pg` namespace): the `firefly` role is declared in `services/databases/postgresql/cnpg-cluster.yaml`, with its password in the `firefly-secret` secret (`cnpg-secrets.yaml`).
- **Traefik**: serves the IngressRoute.
- **cert-manager**: issues the certificate through the `letsencrypt-production` ClusterIssuer.
- **external-dns**: creates the `firefly.nifeup.com` record. `--domain-filter=nifeup.com` was added to `services/external-dns/values.yaml` for this.
- **Longhorn**: provides the `longhorn-locality-retain` storage class.

#### External dependencies

- **Cloudflare**: DNS for `nifeup.com`.
- **Let's Encrypt**: TLS certificate.
- **Docker Hub**: images `fireflyiii/core` and `curlimages/curl` (cron job).
- **Helm repository**: `https://firefly-iii.github.io/kubernetes`.

**Secrets expected to exist** (never commit real values; the repo keeps `<FILL-IN>`):

| Secret | Namespace | Keys | Rules |
|---|---|---|---|
| `firefly-secrets` | `firefly` | `APP_KEY` | Exactly 32 characters. Set it once and don't change it. |
| | | `DB_PASSWORD` | Same value as `password` in `firefly-secret`. |
| | | `STATIC_CRON_TOKEN` | Only for the cron job. Exactly 32 characters. |
| `firefly-secret` | `pg` | `username: firefly`, `password` | Used by CNPG to set the role's password. |

To generate a 32 character value:

```bash
LC_ALL=C tr -dc 'A-Za-z0-9' </dev/urandom | head -c 32; echo
```

## Deployment

### Prerequisites

1. Traefik, cert-manager, external-dns and Longhorn are deployed.
2. The CNPG cluster is running with the `firefly` role. If the role was added after the cluster already existed:
   ```bash
   kubectl apply -f services/databases/postgresql/cnpg-secrets.yaml -n pg
   kubectl apply -f services/databases/postgresql/cnpg-cluster.yaml -n pg
   ```
3. The `firefly` database exists. The role has `createdb: false`, so create it once on the primary:
   ```bash
   PRIMARY=$(kubectl get pods -n pg -l cnpg.io/instanceRole=primary -o name)
   kubectl exec -n pg -it "$PRIMARY" -- psql -c 'CREATE DATABASE firefly OWNER firefly;'
   ```
4. `services/firefly/01-secrets.yaml` and the `firefly-secret` entry in `cnpg-secrets.yaml` are filled in locally. `./check_secrets.sh` lists any file still containing `<FILL-IN>`.

### Deploy in development

```bash
# From the repository root, with the kind cluster already up
kubectl apply -f services/storage/longhorn/storageClasses/fakeDevClasses
./services/databases/postgresql/deploy-cnpg-dev.sh
# create the database as in Prerequisites, step 3
./services/firefly/deploy.sh
sudo dev/update-dev-hosts.sh firefly.nifeup.com
```

When you are done, run `sudo dev/update-dev-hosts.sh --remove` so your machine stops sending the real domain to the dev cluster.

### Deploy in production

```bash
./services/firefly/deploy.sh
```

The script applies the namespace, secrets, certificate and IngressRoute, then runs `helm upgrade --install`. It is safe to run again for upgrades or config changes.

Changes to `firefly-secrets` are only read when the pod starts, so restart after editing it:

```bash
kubectl rollout restart deployment/firefly-iii -n firefly
```

### Validate deployment

```bash
helm -n firefly list
kubectl get all,pvc,ingressroute -n firefly
kubectl get certificate -n firefly
kubectl logs -n firefly deploy/firefly-iii --tail=100
curl -sI https://firefly.nifeup.com/health
```

## Usage

### Access

- **URL:** `https://firefly.nifeup.com`
- **Authentication:** Firefly's own accounts (email and password), stored in its database. They are not managed in the cluster or in this repository.

### Basic workflows

- Record transactions on the bank account (withdrawals, deposits, transfers), with receipts or invoices attached.
- Organise spending with budgets and categories.
- Set up recurring transactions for regular payments. **These only work if the cron job is enabled.**
- Check reports for monthly and yearly overviews.

## Operations

### Cron job (recurring tasks)

Some Firefly features run on a timer, and they only run when something calls Firefly's cron endpoint. In our deploy **nothing does by default** (`cronjob.enabled: false` in `values.yaml`).

**What it does.** Each run, Firefly:

- creates the transactions for any **recurring transactions** due that day;
- refills **auto budgets** at the start of each budget period;
- sends **bill reminders**.

Without it, manual bookkeeping works normally; those features just never happen. If nobody uses them, leaving it off is fine.

**How it works here.** When enabled, the chart creates the CronJob `firefly-iii-cronjob`. Every day at 03:00 it starts a small `curl` pod that calls `http://firefly-iii:80/api/v1/cron/<token>` inside the cluster. Firefly checks the token against its own `STATIC_CRON_TOKEN`, and both read it from `firefly-secrets`.

**How to turn it on**

1. Add a 32 character `STATIC_CRON_TOKEN` to `services/firefly/01-secrets.yaml` (locally only):
   ```yaml
   stringData:
     APP_KEY: <FILL-IN>
     DB_PASSWORD: <FILL-IN>
     STATIC_CRON_TOKEN: <FILL-IN>
   ```
2. In `services/firefly/values.yaml`, set `cronjob.enabled: true`. The secret name and key are already configured. Leave `cronjob.auth.token` empty; the chart refuses to render if both are set.
3. Deploy and restart so the app loads the token:
   ```bash
   ./services/firefly/deploy.sh
   kubectl rollout restart deployment/firefly-iii -n firefly
   ```
4. Trigger one run by hand to check it works:
   ```bash
   kubectl create job -n firefly --from=cronjob/firefly-iii-cronjob firefly-cron-manual
   kubectl logs -n firefly job/firefly-cron-manual
   kubectl delete job -n firefly firefly-cron-manual
   ```

The schedule (`0 3 * * *`) is evaluated in UTC, so it runs at 03:00 or 04:00 Lisbon time. To turn it off, set `enabled: false` and redeploy.

### Monitoring and logs

```bash
kubectl logs -n firefly deploy/firefly-iii -f
kubectl get events -n firefly --sort-by=.lastTimestamp
kubectl get jobs -n firefly          # cron job runs
```

### Backups

- **Database:** covered by the CloudNativePG backups (see [Databases and Storage](Databases-and-Storage)).
- **Attachments:** the `longhorn-locality-retain` volume is backed up by the Longhorn `cf-backup` recurring job, and its `Retain` policy keeps the data if the PVC is deleted.

### Common issues and troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Pod not Ready, logs show `password authentication failed for user "firefly"` | `DB_PASSWORD` doesn't match `firefly-secret` in `pg` | Make both equal, apply both secrets, restart the deployment. |
| Logs show `database "firefly" does not exist` | Database never created | Run step 3 of [Prerequisites](#prerequisites). |
| PVC stuck in `Pending` (dev) | Longhorn classes don't exist in kind | `kubectl apply -f services/storage/longhorn/storageClasses/fakeDevClasses` |
| Certificate not Ready | cert-manager couldn't issue it | `kubectl describe certificate firefly-cert -n firefly` |
| Cron job pod fails (curl exit code 22) | Token mismatch, usually the app wasn't restarted after adding `STATIC_CRON_TOKEN` | Restart the deployment and trigger a manual run. |
| No `firefly-iii-cronjob` after enabling | Deploy not rerun | Rerun `deploy.sh`. |
| Secret changes have no effect | Env vars are only read at startup | `kubectl rollout restart deployment/firefly-iii -n firefly` |

## References

**Code paths**

- `services/firefly/`: deploy script, Helm values and manifests.
- `services/databases/postgresql/cnpg-cluster.yaml`, `cnpg-secrets.yaml`: the `firefly` Postgres role.
- `services/external-dns/values.yaml`: `nifeup.com` domain filter.

**Related wiki pages**

- [Services Index](Services-Index)
- [Databases and Storage](Databases-and-Storage)
- [Secrets Management](Secrets-Management)
- [Development Cluster](Development-Cluster)

**Upstream**

- Firefly III docs: https://docs.firefly-iii.org/
- Helm chart: https://github.com/firefly-iii/kubernetes
