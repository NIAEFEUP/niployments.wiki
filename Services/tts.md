# TTS (Horários FEUP)

## Description

TTS is the NI service for FEUP class schedules (horários). It serves the schedule browser at `tts.niaefeup.pt` and keeps the schedule data in PostgreSQL.

**Scope:** production, plus `tts-staging` and `tts-beta` environments.

## Architecture and Software Structure

### How it works

Each environment has a frontend and a backend Deployment:

| Environment | Namespace | Frontend | Backend | Host |
|---|---|---|---|---|
| Production | `tts` | `tts-frontend-deployment`, `tts-fe:main` | `tts-backend-deployment`, `tts-be:main` | `tts.niaefeup.pt` |
| Staging | `tts-staging` | `tts-staging-frontend-deployment`, `tts-fe:develop` | `tts-staging-backend-deployment`, `tts-be:develop` | `tts-staging.niaefeup.pt` |
| Beta | `tts-beta` | `tts-beta-frontend-deployment`, `tts-fe:beta` | `tts-beta-backend-deployment`, `tts-be:beta` | `tts-staging.niaefeup.pt` |

- **Frontend** listens on port `80` and is exposed through a ClusterIP Service on port `80`.
- **Backend** listens on port `8000` in production and staging, and port `3000` in beta. Its Service maps port `80` to the container port.
- **Traefik** routes `/api` to the backend after stripping the `/api` prefix, and everything else to the frontend.
- **`ni.fe.up.pt/tts`** is redirected to `https://tts.niaefeup.pt` with a `redirectRegex` middleware.
- **Certificates** are issued by the `letsencrypt-production` ClusterIssuer.
- **Keel** annotations (`keel.sh/policy: force`) roll out new images automatically.

Production and staging use `128Mi` memory and `500m` CPU limits. Beta uses `512Mi` and `1000m`, with requests of `128Mi` and `100m`.

### Dependencies

#### Internal dependencies

- **Traefik**: IngressRoute, `/api` strip middleware and the `ni.fe.up.pt/tts` redirect.
- **cert-manager**: TLS certificates from `letsencrypt-production`.
- **CloudNativePG**: PostgreSQL roles `tts`, `tts-staging` and `tts-beta`.
- **Harbor**: hosts the `tts-fe` and `tts-be` images and provides `harbor-pull-secret`.
- **Keel**: image rollout automation.

#### External dependencies

- **DNS** for `tts.niaefeup.pt`, `tts-staging.niaefeup.pt` and `ni.fe.up.pt`.
- **Let's Encrypt** for certificate issuance.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- `harbor-pull-secret` present in the namespace.
- The matching PostgreSQL role and database created in the `pg` cluster.
- The application Secret for the target environment.

### Deploy in development

Use the staging or beta script:

```bash
./services/ni/tts/deploy-staging.sh
./services/ni/tts/deploy-monorepo.sh
```

### Deploy in production

```bash
./services/ni/tts/deploy-production.sh
```

Each script applies the namespace, Secret, Deployments, Certificate and IngressRoute for its environment.

### Validate deployment

```bash
kubectl -n tts get deployment,service,pods,ingressroute,certificate
kubectl -n tts logs deploy/tts-backend-deployment --tail=100
kubectl -n tts logs deploy/tts-frontend-deployment --tail=100
curl -sI https://tts.niaefeup.pt/
```

## Usage

- Open `https://tts.niaefeup.pt`.
- The old `https://ni.fe.up.pt/tts` address redirects to the primary domain.
- API calls go to `/api` on the same host.

## Operations

### Scrappers

The schedule data is refreshed by CronJobs in the `tts` namespace:

- `automated-scrapper`: schedule `0 */6 * * *`.
- `class-vacancies-scrapper`: schedule `0 */1 * * *`.

Staging has its own `automated-scrapper` in `tts-staging`. Apply them with:

```bash
kubectl apply -f services/ni/scrapper/01_secrets.yaml
kubectl apply -f services/ni/scrapper/03_cron.yaml
kubectl apply -f services/ni/scrapper/05_vacancies-cron.yaml
```

The CronJob comments and schedule expressions do not always agree. Check the `schedule` field before relying on a comment.

### Monitoring and logs

```bash
kubectl -n tts get pods -w
kubectl -n tts logs deploy/tts-backend-deployment --tail=100
kubectl -n tts get jobs,cronjobs
```

### Backups and recovery

Schedule data lives in PostgreSQL, so recovery follows [[Databases-and-Storage|Databases & Storage]]. The app Deployments are stateless and can be reapplied from the manifests.

### Common issues and troubleshooting

- **Backend crash loop with database errors**: verify `DATABASE_URL` in the environment Secret matches the role password in the `pg` namespace.
- **Staging and beta conflict**: both manifests publish on `tts-staging.niaefeup.pt`. Deploy only one of them at a time, or give beta a separate hostname.
- **`ImagePullBackOff`**: confirm `harbor-pull-secret` exists and Harbor is reachable.
- **Certificate not ready**: check the Certificate and the DNS record for the host.
- **Redirect loop on `ni.fe.up.pt/tts`**: check the `tts-redirect-to-primary` middleware and the TLS secret used by the secondary route.

## References

- Code paths:
  - `services/ni/tts/production/`
  - `services/ni/tts/staging/`
  - `services/ni/tts/beta/`
  - `services/ni/scrapper/`
- Related pages: [[Services/Services-Index|Services Index]], [[Databases-and-Storage|Databases & Storage]], [[Harbor-and-Keel-CICD|Harbor & Keel CI/CD]]
