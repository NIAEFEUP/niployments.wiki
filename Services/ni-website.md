# NI Website

## Description

The NI website is the main public website of NIAEFEUP. It is a stateless frontend served on `niaefeup.pt` and on the legacy `ni.fe.up.pt` address.

**Scope:** production (`ni-website` namespace).

## Architecture and Software Structure

### How it works

- **Deployment** `website-ni`: one replica using `registry.niaefeup.pt/niaefeup/website-niaefeup-frontend:master`.
- **Container port** `80`, with limits of `256Mi` memory and `500m` CPU.
- **Service** `website-ni-service`: ClusterIP, port `80` to target port `80`.
- **IngressRoute** `website-https`: serves `niaefeup.pt` with the `website-own-cert` TLS secret.
- **IngressRoute** `website-old-https`: serves `ni.fe.up.pt` with the shared `website-cert` TLS secret.
- **Certificate** `website-own-cert`: issued by the `letsencrypt-production` ClusterIssuer for `niaefeup.pt`.
- **Keel** annotations (`keel.sh/policy: force`) roll out new `master` images automatically.

### Dependencies

#### Internal dependencies

- **Traefik**: routes both hostnames to `website-ni-service`.
- **cert-manager**: issues `website-own-cert` and provides the shared `website-cert` used by the legacy host.
- **Harbor**: hosts the frontend image and requires `harbor-pull-secret`.
- **Keel**: image rollout automation.
- **ClusterSecret**: distributes `harbor-pull-secret` to `ni-website`.

#### External dependencies

- **DNS** for `niaefeup.pt` and `ni.fe.up.pt`.
- **Let's Encrypt** for certificate issuance.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- `harbor-pull-secret` present in `ni-website`.
- DNS records for both hostnames pointing at the cluster.
- The `website-cert` secret available for the legacy `ni.fe.up.pt` route.

### Deploy in development

```bash
./services/ni/website/deploy.sh
```

### Deploy in production

The same script is used in production:

```bash
./services/ni/website/deploy.sh
```

The script applies the namespace, Deployment, Certificate and IngressRoutes in order.

### Validate deployment

```bash
kubectl -n ni-website get deployment,pods,service
kubectl -n ni-website get ingressroute,certificate
kubectl -n ni-website logs deploy/website-ni --tail=100
curl -sI https://niaefeup.pt/
```

## Usage

- Public site at `https://niaefeup.pt`.
- Legacy address `https://ni.fe.up.pt` serves the same frontend.
- No authentication.

## Operations

### Monitoring and logs

```bash
kubectl -n ni-website get pods -w
kubectl -n ni-website logs deploy/website-ni --tail=100
```

### Backups and recovery

The service is stateless and has no PVC. Recovery only requires reapplying the manifests.

### Common issues and troubleshooting

- **Certificate not ready on `niaefeup.pt`**: check `kubectl -n ni-website describe certificate website-own-cert`.
- **TLS error only on `ni.fe.up.pt`**: the legacy route uses `website-cert`, not `website-own-cert`. Confirm that secret exists in `ni-website`.
- **`ImagePullBackOff`**: confirm `harbor-pull-secret` exists and Harbor is reachable.
- **Old version still serving**: check the Keel annotations and that a new `master` tag was pushed.

## References

- Code path: `services/ni/website/`
- Related pages: [[Services/Services-Index|Services Index]], [[Harbor-and-Keel-CICD|Harbor & Keel CI/CD]], [[Networking-and-Routers|Networking & Routers]]
