# TEUP Website

## Description

The TEUP website serves `teup.pt`, `www.teup.pt` and `teup.niaefeup.pt`. It runs an nginx frontend and an API container that share an image volume.

**Scope:** production (`teup-website` namespace).

## Architecture and Software Structure

### How it works

The Deployment `teup-website` runs two containers:

| Container | Image | Port | Mounts |
|---|---|---|---|
| `teup-website-frontend` | `registry.niaefeup.pt/teup/website-frontend:main` | `80` | `teup-images-pvc` at `/usr/share/nginx/html/imagens` |
| `teup-website-api` | `registry.niaefeup.pt/teup/website-api:master` | `8000` | `teup-images-pvc` at `/app/images`, `teup-website-env` at `/app/.env` |

- **Strategy** is `Recreate`, required because the PVC is `ReadWriteOnce`.
- **Service** `teup-website-service`: ClusterIP, port `80` to target port `80`.
- **IngressRoute** `teup-website-https`: matches all three hostnames and uses the `teup-website-cert` TLS secret.
- **Certificate** is issued by the `letsencrypt-teup` ClusterIssuer for `teup.pt`, `www.teup.pt` and `teup.niaefeup.pt`.
- **Storage**: PVC `teup-images-pvc`, `5Gi`, `ReadWriteOnce`, StorageClass `longhorn-locality-no-backup-retain`.
- **Keel** annotations (`keel.sh/policy: force`) roll out new images automatically.
- Each container has limits of `256Mi` memory and `500m` CPU.

### Dependencies

#### Internal dependencies

- **Traefik**: routes all three hostnames to the Service.
- **cert-manager**: issues the certificate through `letsencrypt-teup`, which uses Cloudflare DNS01 for the `teup.pt` zone.
- **Harbor**: hosts both images and requires `harbor-pull-secret`.
- **Longhorn**: provides the shared image volume.
- **Keel**: image rollout automation.
- **ClusterSecret**: distributes `harbor-pull-secret` to `teup-website`.

#### External dependencies

- **DNS** for `teup.pt`, `www.teup.pt` and `teup.niaefeup.pt`.
- **Cloudflare** for the DNS01 challenge.
- **Let's Encrypt** for certificate issuance.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- `harbor-pull-secret` present in `teup-website`.
- The `teup-website-env` Secret with an `env` key for the API.
- DNS records for all three hostnames.

### Deploy in development

There is no deploy script. Apply the manifests in order:

```bash
cd services/teup/website
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-volume-claims.yaml
kubectl apply -f 02-secrets.yaml
kubectl apply -f 03-deployment.yaml
kubectl apply -f 04-certificates.yaml
kubectl apply -f 05-ingress-routes.yaml
```

### Deploy in production

The same manifests are used in production:

```bash
kubectl apply -f services/teup/website/
```

### Validate deployment

```bash
kubectl -n teup-website get deployment,pods,service,pvc
kubectl -n teup-website logs deploy/teup-website -c teup-website-api --tail=100
kubectl -n teup-website logs deploy/teup-website -c teup-website-frontend --tail=100
curl -sI https://teup.pt/
```

## Usage

- Public site at `https://teup.pt` and `https://www.teup.pt`.
- The NI hostname `https://teup.niaefeup.pt` serves the same site.
- Uploaded images are stored on the shared Longhorn volume and served by nginx.

## Operations

### Monitoring and logs

```bash
kubectl -n teup-website get pods -w
kubectl -n teup-website logs deploy/teup-website -c teup-website-api --tail=100
kubectl -n teup-website logs deploy/teup-website -c teup-website-frontend --tail=100
```

### Backups and recovery

The image PVC uses `longhorn-locality-no-backup-retain`, so it has no automatic backup. Follow the Longhorn backup guidance in [[Databases-and-Storage|Databases & Storage]] for manual backups.

### Common issues and troubleshooting

- **Pod stuck terminating or starting**: the `Recreate` strategy waits for the old pod to release the RWO volume. Check Longhorn attachment state if it takes too long.
- **Uploaded images missing**: confirm the PVC is bound and both containers mount `teup-images-pvc`.
- **API fails to start**: check that `teup-website-env` exists with the `env` key and that it is mounted at `/app/.env`.
- **Certificate not ready**: `letsencrypt-teup` uses DNS01 for `teup.pt`. Confirm the Cloudflare token and the DNS records.
- **`ImagePullBackOff`**: confirm `harbor-pull-secret` exists and Harbor is reachable.

## References

- Code path: `services/teup/website/`
- Related pages: [[Services/Services-Index|Services Index]], [[Databases-and-Storage|Databases & Storage]], [[Harbor-and-Keel-CICD|Harbor & Keel CI/CD]]
