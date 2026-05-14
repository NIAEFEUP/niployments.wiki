# AEFEUP Website

## Description

The AEFEUP website is the official public-facing website for the Associação dos Estudantes da Faculdade de Engenharia da Universidade do Porto (AEFEUP). It serves as an informational portal for students, faculty, and visitors to access information about the student association's activities, events, and resources.

## Architecture and Software Structure

### How it works

- Deployed as a Kubernetes Deployment in the `website-ae` namespace
- Uses cert-manager for automatic TLS certificate provisioning
- Exposed via Traefik IngressRoute for HTTP access

### Dependencies

#### Internal dependencies

- **cert-manager**: Provides TLS certificates for HTTPS endpoints
- **Traefik**: Ingress controller for external access

#### External dependencies

-  

## Deployment

### Prerequisites

- `kubectl` configured for target cluster
- cert-manager installed and operational in cluster
- Traefik installed and configured as ingress controller

### Deploy in development

```bash
# Apply namespace
kubectl apply -f 00-namespace.yaml

# Apply deployment
kubectl apply -f 01-deployment.yaml

# Apply certificates
kubectl apply -f 02-certificates.yaml

# Apply ingress routes
kubectl apply -f 03-ingress-routes.yaml
```

### Deploy in production

Same as development - uses identical manifests.

### Validate deployment

```bash
# Check namespace
kubectl get namespace website-ae

# Check deployment
kubectl -n website-ae get deployments
kubectl -n website-ae describe deployments

# Check pods
kubectl -n website-ae get pods
kubectl -n website-ae logs <pod-name>

# Check services
kubectl -n website-ae get services

# Check ingress routes
kubectl -n website-ae get ingressroutes

# Check certificates
kubectl -n website-ae get certificates
kubectl -n website-ae describe certificates
```

## Usage

- Access via configured domain (<www.aefeup.pt>) with HTTPS
- No authentication needed

## Operations

### Monitoring and logs

- View application logs: `kubectl -n website-ae logs <pod-name>`
- Monitor pod status: `kubectl -n website-ae get pods -w`
- Can all be done using K9s for easier monitoring

### Backups and recovery

- Recovery involves reapplying manifests if cluster state is lost

### Common issues and troubleshooting

> Note: add more specific troubleshooting steps as you encounter issues in production

## References

- Code paths: `niployments/services/aefeup/website/`
- Related wiki pages: [[Services/Services-Index|Services Index]], [[Automated-Service-Deployment]] (for cert-manager and Traefik details)
