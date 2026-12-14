# Plausible Analytics

## Description

Plausible is the self-hosted, privacy-friendly analytics service used by NI sites. The dashboard is served at `plausible.niaefeup.pt`.

**Scope:** production (`plausible-ni` namespace).

## Architecture and Software Structure

### How it works

- **Plausible** Deployment: `ghcr.io/plausible/community-edition:v2.1.0`, port `8000`, Service `plausible` on port `80`.
- **ClickHouse** Deployment: `clickhouse/clickhouse-server:24.3.3.102-alpine`, port `8123`, Service `plausible-events-db`.
- **Storage**: PVC `plausible-events-db-no-backup`, `15Gi`, `ReadWriteOnce`, StorageClass `longhorn-locality-no-backup-retain`.
- **Configuration** comes from the `plausible-config` ConfigMap: `BASE_URL`, invite-only registration, Gmail SMTP and the ClickHouse URL.
- **Secrets** come from `plausible-secret`: `SECRET_KEY_BASE`, SMTP credentials, `MAILER_EMAIL`, `DATABASE_URL` and `TOTP_VAULT_KEY`.
- **IngressRoute** `website-https` serves `plausible.niaefeup.pt` with the `website-cert` TLS secret.
- **Certificate** is issued by the `letsencrypt-production` ClusterIssuer.

Plausible runs database creation and migrations on startup before starting the server.

### Dependencies

#### Internal dependencies

- **CloudNativePG**: PostgreSQL role `plausible` through `DATABASE_URL`.
- **Longhorn**: hosts the ClickHouse events volume.
- **Traefik**: exposes the dashboard.
- **cert-manager**: issues the TLS certificate.

#### External dependencies

- **DNS** for `plausible.niaefeup.pt`.
- **Let's Encrypt** for certificate issuance.
- **SMTP (Gmail)**: outgoing mail for invitations and reports.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- The `plausible` PostgreSQL role and database created in the `pg` cluster.
- `plausible-secret` filled in with the database URL, secret key, SMTP credentials and TOTP key.

### Deploy in development

There is no deploy script. Apply the manifests in order:

```bash
cd services/ni/plausible
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-volume-claims.yaml
kubectl apply -f 02-secrets.yaml
kubectl apply -f 03-config-map.yaml
kubectl apply -f 04-deployment-clickhouse.yaml
kubectl apply -f 05-deployment-plausible.yaml
kubectl apply -f 06-certificates.yaml
kubectl apply -f 07-ingress-routes.yaml
```

### Deploy in production

The same manifests are used in production:

```bash
kubectl apply -f services/ni/plausible/
```

### Validate deployment

```bash
kubectl -n plausible-ni get deployment,service,pods,pvc
kubectl -n plausible-ni logs deploy/clickhouse --tail=100
kubectl -n plausible-ni logs deploy/plausible --tail=100
curl -sI https://plausible.niaefeup.pt/
```

## Usage

- Open `https://plausible.niaefeup.pt`.
- Registration is invite-only.
- Add the site snippet to the NI sites that should be tracked.

## Operations

### Monitoring and logs

```bash
kubectl -n plausible-ni get pods -w
kubectl -n plausible-ni logs deploy/plausible --tail=100
kubectl -n plausible-ni logs deploy/clickhouse --tail=100
```

### Backups and recovery

The ClickHouse PVC uses `longhorn-locality-no-backup-retain`, so it is not backed up automatically. Keep a manual backup process for analytics data, and keep the PostgreSQL database covered by the CNPG backups.

### Common issues and troubleshooting

- **Plausible restarts during startup**: ClickHouse may still be starting. Check the ClickHouse pod and Service endpoints.
- **Database migration errors**: confirm `DATABASE_URL` matches the `plausible` role in `pg`.
- **Events not recorded**: check the site snippet, ClickHouse logs and the `CLICKHOUSE_DATABASE_URL` value.
- **Mail not delivered**: check the SMTP settings in `plausible-config` and the credentials in `plausible-secret`.
- **Image updates**: the Deployments have no Keel annotations, so updates are manual.

## References

- Code path: `services/ni/plausible/`
- Related pages: [[Services/Services-Index|Services Index]], [[Databases-and-Storage|Databases & Storage]]
- Upstream: [Plausible Community Edition](https://github.com/plausible/community-edition), [ClickHouse](https://clickhouse.com/docs)
