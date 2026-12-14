# Início

## Description

Início is the NI portal served at `inicio.niaefeup.pt`. It runs a web frontend plus a companion WebSocket service, with a separate staging environment.

**Scope:** production (`inicio`) and staging (`inicio-staging`).

## Architecture and Software Structure

### How it works

Each environment runs two Deployments:

| Component | Image | Port | Service |
|---|---|---|---|
| Frontend | `registry.niaefeup.pt/niaefeup/inicio:main` | `3000` | `inicio-service` (80 to 3000) |
| WebSocket | `registry.niaefeup.pt/niaefeup/inicio-ws:main` | `1234` | `inicio-ws-service` (80 to 1234) |

- **Traefik** sends requests with the `/ws` prefix to the WebSocket service after stripping `/ws`, and all other requests to the frontend.
- **Certificates** are issued by the `letsencrypt-production` ClusterIssuer.
- **Keel** annotations (`keel.sh/policy: force`) roll out new images automatically.
- Both containers use `500Mi` memory and `500m` CPU limits.

The staging environment uses the same layout with the `develop` image tags and the `inicio-staging` namespace.

### Dependencies

#### Internal dependencies

- **Traefik**: IngressRoute and `/ws` strip middleware.
- **cert-manager**: TLS certificates from `letsencrypt-production`.
- **CloudNativePG**: PostgreSQL roles `inicio` and `inicio-staging`.
- **Harbor**: hosts the `inicio` and `inicio-ws` images and requires `harbor-pull-secret`.
- **Keel**: image rollout automation.
- **ClusterSecret**: distributes `harbor-pull-secret` to both namespaces.

#### External dependencies

- **DNS** for `inicio.niaefeup.pt` and `inicio-staging.niaefeup.pt`.
- **Let's Encrypt** for certificate issuance.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- `harbor-pull-secret` present in the namespace.
- The database role and application Secret created for the environment.

### Deploy in development

There is no deploy script. Apply the staging manifests in order:

```bash
cd services/ni/inicio/staging
kubectl apply -f 00-namespace.yaml
kubectl apply -f 04-secrets.yaml
kubectl apply -f 01-inicio.yaml
kubectl apply -f 02-certificates.yaml
kubectl apply -f 03-ingress-routes.yaml
```

### Deploy in production

```bash
cd services/ni/inicio
kubectl apply -f 00-namespace.yaml
kubectl apply -f 04-secrets.yaml
kubectl apply -f 01-inicio.yaml
kubectl apply -f 02-certificates.yaml
kubectl apply -f 03-ingress-routes.yaml
```

### Validate deployment

```bash
kubectl -n inicio get deployment,service,pods,ingressroute,certificate
kubectl -n inicio logs deploy/inicio --tail=100
kubectl -n inicio logs deploy/inicio-ws --tail=100
curl -sI https://inicio.niaefeup.pt/
```

## Usage

- Open `https://inicio.niaefeup.pt`.
- WebSocket clients connect through the `/ws` path on the same host.
- Staging is available at `https://inicio-staging.niaefeup.pt`.

## Operations

### Monitoring and logs

```bash
kubectl -n inicio get pods -w
kubectl -n inicio logs deploy/inicio --tail=100
kubectl -n inicio logs deploy/inicio-ws --tail=100
```

### Backups and recovery

Application data lives in PostgreSQL. The Deployments themselves are stateless, so recovery means reapplying the manifests and the environment Secret.

### Common issues and troubleshooting

- **WebSocket connection fails**: confirm the `/ws` route, the `strip-ws` middleware and the `inicio-ws` Service endpoints.
- **Frontend loads but realtime features fail**: check `inicio-ws-secret` and the WebSocket logs.
- **Database authentication error**: verify the Secret for the environment matches the `inicio` or `inicio-staging` role in `pg`.
- **`ImagePullBackOff`**: confirm `harbor-pull-secret` exists and Harbor is reachable.

## References

- Code paths:
  - `services/ni/inicio/`
  - `services/ni/inicio/staging/`
- Related pages: [[Services/Services-Index|Services Index]], [[Databases-and-Storage|Databases & Storage]], [[Harbor-and-Keel-CICD|Harbor & Keel CI/CD]]
