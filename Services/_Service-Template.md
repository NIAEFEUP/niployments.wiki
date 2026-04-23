# <Service Name>

## Description

- What this service is and the problem it solves.
- Scope in niployments (dev, prod, or both).

## Architecture and Software Structure

### How it works

- Main runtime components (pods, controllers, jobs, daemons).
- Key resources used (Deployments, StatefulSets, CRDs, Services, IngressRoutes, Secrets, PVCs).
- Data flow and control flow at a high level.

### Dependencies

#### Internal dependencies

- Other cluster services this depends on.
- Namespaces and cross-service integrations.

#### External dependencies

- External systems (DNS, Cloudflare, object storage, APIs, image registries, etc.).
- Credentials and secrets expected to exist (do not include secret values).

## Deployment

### Prerequisites

### Deploy in development

```bash
# Add commands used to deploy this service in the development cluster
```

### Deploy in production

```bash
# Add commands used to deploy this service in production
```

### Validate deployment

```bash
# Add health checks (kubectl get/describe/logs, endpoints, smoke checks)
```

## Usage

### Access

- Dashboard or endpoint URL.
- Authentication method and where credentials are managed.

### Basic workflows

- Most common actions operators/users perform with photos.
- Store images in `images/services/<service-name>/`.
```md
![Dashboard overview](../images/services/<service-name>/dashboard-overview.png)
```

## Operations

### Monitoring and logs

- Where to inspect logs and metrics.
- Useful commands and dashboards.

### Common issues and troubleshooting

- Known failures, symptoms, and fixes.

## References

- Code paths in this repository for this service.
- Related wiki pages.

## Ownership and review

- Last reviewed: `<YYYY-MM-DD>`
- Cluster scope: `<dev | prod | both>`
