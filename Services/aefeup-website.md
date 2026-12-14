# AEFEUP Website

## Description

The AEFEUP website is the public website of the Associação dos Estudantes da Faculdade de Engenharia da Universidade do Porto. It is a stateless web frontend served on `aefeup.pt` and `www.aefeup.pt`.

**Scope:** production (`website-ae` namespace), with the same manifests usable on a development cluster.

## Architecture and Software Structure

### How it works

- **Deployment** `website-ae`: one replica, no persistent storage.
- **Image** `registry.niaefeup.pt/niaefeup/website-ae:main`, pulled with the `harbor-pull-secret`. The container listens on port `3000`.
- **Service** `website-ae-service`: ClusterIP, port `80` to target port `3000`.
- **IngressRoute** `website-ae-https`: Traefik `websecure` entrypoint, matching `aefeup.pt` and `www.aefeup.pt`, TLS secret `website-ae-cert`.
- **Certificate** `website-ae-cert`: issued by the `letsencrypt-aefeup` ClusterIssuer (Let's Encrypt, DNS01 via Cloudflare).
- **Keel annotations** `keel.sh/policy: force` and `keel.sh/match-tag: true`: new `main` images roll out automatically.
- **Limits** `256Mi` memory and `500m` CPU.

### Dependencies

#### Internal dependencies

- **Traefik**: terminates TLS and routes both hostnames to `website-ae-service`.
- **cert-manager**: issues the `letsencrypt-aefeup` certificate and stores it in `website-ae-cert`.
- **Harbor**: hosts the `website-ae` image and requires `harbor-pull-secret` in the namespace.
- **Keel**: watches the Harbor tag and restarts the Deployment when `main` changes.
- **ClusterSecret**: distributes `harbor-pull-secret` from `image-registry` to `website-ae`.

#### External dependencies

- **DNS**: `aefeup.pt` and `www.aefeup.pt` must resolve to the cluster ingress.
- **Let's Encrypt and Cloudflare**: ACME DNS01 challenge for the certificate.
- **Harbor registry**: `registry.niaefeup.pt` must be reachable from the nodes.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- Traefik, cert-manager and the `letsencrypt-aefeup` ClusterIssuer installed.
- `harbor-pull-secret` present in `website-ae`.
- DNS records for `aefeup.pt` and `www.aefeup.pt` pointing at the cluster.

### Deploy in development

There is no deploy script. Apply the manifests in order:

```bash
cd services/aefeup/website
kubectl apply -f 00-namespace.yaml
kubectl apply -f 01-deployment.yaml
kubectl apply -f 02-certificates.yaml
kubectl apply -f 03-ingress-routes.yaml
```

### Deploy in production

The same manifests are used in production:

```bash
kubectl apply -f services/aefeup/website/
```

### Validate deployment

```bash
kubectl -n website-ae get deployment,pods,service
kubectl -n website-ae get ingressroute,certificate
kubectl -n website-ae describe certificate website-ae-cert
curl -sI https://aefeup.pt/
```

## Usage

- Public access at `https://aefeup.pt` and `https://www.aefeup.pt`.
- No authentication.
- To publish a change, push a new image tagged `main` to Harbor. Keel performs the rollout.

## Operations

### Monitoring and logs

```bash
kubectl -n website-ae logs deploy/website-ae --tail=100
kubectl -n website-ae get pods -w
```

### Backups and recovery

The service is stateless and has no PVC. Recovery only requires reapplying the manifests. Content and application data live outside this Deployment.

### Common issues and troubleshooting

- **Certificate not ready**: check `kubectl -n website-ae describe certificate website-ae-cert` and confirm the DNS01 challenge reached Cloudflare.
- **`ImagePullBackOff`**: confirm `harbor-pull-secret` exists in `website-ae` and that Harbor is reachable.
- **502 or 404 from Traefik**: confirm the Service has ready endpoints and the IngressRoute targets port `80`.
- **Old version still serving**: check the Keel annotations and whether the `main` tag was pushed.

## References

- Code path: `services/aefeup/website/`
- Related pages: [[Services/Services-Index|Services Index]], [[Harbor-and-Keel-CICD|Harbor & Keel CI/CD]], [[Networking-and-Routers|Networking & Routers]]
