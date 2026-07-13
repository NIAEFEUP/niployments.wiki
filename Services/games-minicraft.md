# Games/Minecraft (MiniCraft)

## Description

MiniCraft is a Minecraft server running on the niployments Kubernetes cluster, providing a multiplayer gaming experience for the NI community. It uses the [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server) Docker image with `java21` tag and is configured with whitelist-enabled access control. The server runs 15 server sided Fabric mods for performance optimization, memory efficiency, and quality-of-life improvements.

## Architecture and Software Structure

### How it works

Deployed via a Helm chart in the `minicraft` namespace. The chart creates 6 resource types that form the full deployment:

**PersistentVolumeClaim** (`00-volume-claim.yaml`)
- Name: `minicraft-data-pvc`
- Storage: 6Gi via Longhorn (`longhorn-locality-no-backup` storage class)
- Access mode: `ReadWriteOnce`
- Mounted at `/data` in the container: holds world data, player data, and server config

**ConfigMap** (`01-config.yaml`)
- Name: `minecraft-whitelist`
- Contains a hardcoded `whitelist.json` with pre-defined player UUIDs and names
- Mounted into the container and consumed by the `itzg/minecraft-server` image on startup

**Deployment** (`02-deployment.yaml`)
- Single replica (configurable via `minecraft.replicas`)
- Container image: `itzg/minecraft-server:java21`
- Security context: runs as user/group 1000 with `fsGroup: 1000`
- Termination grace period: 120s (`stopDelay` 60s + 60s buffer)
- Environment variables configured:

| Variable | Value | Purpose |
|---|---|---|
| `TYPE` | `FABRIC` | Server software type |
| `VERSION` | `1.20.1` | Minecraft version |
| `EULA` | `TRUE` | EULA acceptance |
| `GAMEMODE` | `survival` | Default game mode |
| `MOTD` | `Bem-vindos ao miNIcraft!` | Message of the day |
| `ALLOW_FLIGHT` | `TRUE` | Allow flying |
| `SERVER_PORT` | `30565` | Server port |
| `ONLINE_MODE` | `false` | Allow offline/cracked clients |
| `WHITELIST` | `**Player names**` | Comma-separated whitelisted players |
| `ENABLE_WHITELIST` | `true` | Enable whitelist |
| `STOP_SERVER_ANNOUNCE_DELAY` | `60` | Warning before shutdown (seconds) |
| `MODRINTH_PROJECTS` | `fabric-api,lithium,...` | Mods to install (comma-separated) |
| `MODRINTH_DOWNLOAD_DEPENDENCIES` | `required` | Auto-download mod dependencies |
| `MODRINTH_ALLOWED_VERSION_TYPE` | `release` | Only use release versions |

- Probes (all use `mc-monitor status -host 127.0.0.1 -port 30565`):
  - **startupProbe:** initialDelay=30s, failureThreshold=30, period=10s (allows up to 5min for server to start)
  - **readinessProbe:** initialDelay=10s, period=30s
  - **livenessProbe:** initialDelay=10s, period=30s
- Resource limits: 4Gi memory / 2 CPU; requests: 2Gi memory / 1 CPU

**Service** (`02-deployment.yaml`)
- Type: `ClusterIP`
- Port: `30565` -> targetPort: `minecraft` (named port)

**IngressRouteTCP** (`03-ingress-route.yaml`)
- Traefik CRD (`traefik.io/v1alpha1`)
- Entry point: `minecraft`
- Match rule: `ClientIP(\`0.0.0.0/0\`)` (all client IPs)
- Routes TCP traffic to the `minicraft-server` service on port 30565

**RBAC** (`04-rbac.yaml`)
- **ServiceAccount** `minicraft-restart-sa`: identity for the restart CronJob
- **Role** `minicraft-restart-role`: allows `get` and `patch` on the `minicraft-server` Deployment only
- **RoleBinding** `minicraft-restart-rb`: binds the SA to the Role

**CronJob** (`05-restart-cronjob.yaml`)
- Name: `minicraft-reboot`
- Schedule: `0 7 * * *` (daily at 07:00)
- Command: `kubectl rollout restart deployment/minicraft-server`
- Purpose: mitigates memory leaks and keeps server healthy by performing a daily rolling restart

### Installed Mods

All installed via Modrinth (auto-downloaded at container startup):

| Mod | Purpose |
|---|---|
| [fabric-api](https://modrinth.com/mod/fabric-api) | Core Fabric modding API (required dependency) |
| [lithium](https://modrinth.com/mod/lithium) | General gameplay optimization (physics, AI, block ticking) |
| [skinrestorer](https://modrinth.com/mod/skinrestorer) | Restores player skins on offline-mode servers |
| [servercore](https://modrinth.com/mod/servercore) | Server-side performance optimizations |
| [modernfix](https://modrinth.com/mod/modernfix) | Fixes performance issues on modern Java versions |
| [ferritecore](https://modrinth.com/mod/ferritecore) | Reduces RAM usage (memory optimization) |
| [memoryleakfix](https://modrinth.com/mod/memoryleakfix) | Patches common memory leak sources |
| [chunky](https://modrinth.com/mod/chunky) | Pre-generates chunks to reduce lag during exploration |
| [c2me](https://modrinth.com/mod/c2me) | Concurrent chunk management engine (threaded chunk loading) |
| [krypton](https://modrinth.com/mod/krypton) | Networking stack optimization (reduces bandwidth/CPU) |
| [vmp](https://modrinth.com/mod/vmp) | Entity/redstone/activation optimization |
| [clumps](https://modrinth.com/mod/clumps) | Groups XP orbs to reduce lag |
| [letmedespawn](https://modrinth.com/mod/letmedespawn) | Helps mobs despawn correctly, preventing entity buildup |
| [get-it-together-drops](https://modrinth.com/mod/get-it-together-drops) | Groups dropped items into stacks |
| [spark](https://modrinth.com/mod/spark) | Performance profiler, TPS monitor, memory inspector |

### Dependencies

#### Internal dependencies

- **Longhorn Storage**: Provides persistent volume for Minecraft world data
- **Helm**: Deployment and release management
- **Traefik**: IngressRouteTCP CRD for external TCP routing
- **RBAC**: ServiceAccount + Role + RoleBinding for the restart CronJob

#### External dependencies

- **itzg/minecraft-server Docker image**: The base container image ([docs](https://github.com/itzg/docker-minecraft-server))
- **Modrinth**: Fabric mod distribution platform

## Deployment

### Prerequisites

- `kubectl` configured for target cluster
- Helm installed
- Longhorn installed with `longhorn-locality-no-backup` storage class
- Traefik installed with a `minecraft` entry point configured
- Sufficient resources (2Gi RAM request, 4Gi limit, 6Gi PVC)

### Deploy in development

```bash
./services/games/minicraft/deploy.sh
```

This runs `helm upgrade --install minecraft helm/minecraft --namespace minicraft --create-namespace`.

To override values for development (e.g. different version or resources):

```bash
helm upgrade --install minecraft helm/minecraft \
  --namespace minicraft --create-namespace \
  --set minecraft.version=1.20.1 \
  --set resources.requests.memory=4Gi
```

### Deploy in production

```bash
./services/games/minicraft/deploy.sh
```

This runs `helm upgrade --install minecraft helm/minecraft --namespace minicraft --create-namespace`.

To override values for development (e.g. different version or resources):

```bash
helm upgrade --install minecraft helm/minecraft \
  --namespace minicraft --create-namespace \
  --set minecraft.version=1.20.1 \
  --set resources.requests.memory=4Gi
```

### Validate deployment

```bash
# Check namespace and Helm release
kubectl get namespace minicraft
helm -n minicraft list

# Check pods
kubectl -n minicraft get pods
kubectl -n minicraft describe pod <minecraft-pod-name>

# Check logs
kubectl -n minicraft logs <minecraft-pod-name>

# Check services and ingress
kubectl -n minicraft get services
kubectl -n minicraft get ingressroutetcp

# Check PVC and events
kubectl -n minicraft get pvc
kubectl -n minicraft get events

# Check CronJob and job history
kubectl -n minicraft get cronjobs,jobs

# Verify deployed values
helm -n minicraft get values minecraft
```

## Usage

- Connect to the Minecraft server using `<external-ip>:<port>` (ask cluster admin for the current address)
- Since `onlineMode: false`, players can connect without Mojang authentication
- Whitelist is enabled, so only players in the whitelist can join:
- Game mode: Survival
- Use spark for server diagnostics: connect via rcon and run `/spark` commands

## Operations

### Whitelist management

The whitelist is configured at deployment time via `values.yaml` (key `minecraft.whitelist`). Player's UUIDs need to be backed up for their storage to save. There are two ways to add players:

**Declarative (preferred)**: Edit `minecraft.whitelist` in `values.yaml` and redeploy:

```bash
# Add the new username to the comma-separated list, then:
helm upgrade --install minecraft helm/minecraft --namespace minicraft
```

**Ad-hoc (via rcon-cli)**: Add a player without redeploying:

```bash
# Connect to the cluster, then:
kubectl -n minicraft exec -it <minecraft-pod-name> -- sh
rcon-cli
/whitelist add <username>
```

Verify the player appears:

```bash
rcon-cli
/whitelist list
```

### Restart and stop

**Manual restart:**

```bash
kubectl -n minicraft rollout restart deployment/minicraft-server
```

**Scheduled restart:** The `minicraft-reboot` CronJob runs daily at 07:00. To change the schedule, edit `restart.schedule` in `values.yaml` and redeploy.

The server sends a shutdown warning (`stopDelay`: 60s) before stopping, giving players time to log out safely.

### Configuration changes

All server settings are in `values.yaml`. After editing, redeploy:

```bash
helm upgrade --install minecraft helm/minecraft --namespace minicraft
```

Common changes include: Minecraft version, game mode, MOTD, mod list, resource limits, and restart schedule.

### Backups and recovery

World data is persisted in the `minicraft-data-pvc` Longhorn volume.

**Manual backup (Longhorn snapshot):**

```bash
kubectl annotate pvc minicraft-data-pvc \
  longhorn.io/snapshot-$(date +%Y%m%d-%H%M%S)=manual \
  -n minicraft
```

Or via the Longhorn UI:
1. Open Longhorn dashboard
2. Find the `minicraft-data-pvc` volume
3. Click **Take Snapshot**
4. Label the snapshot with a meaningful name

**Restore from snapshot:** Can be done via the Longhorn UI by creating a new PVC from a snapshot, or by reverting the volume to a snapshot state.

### Monitoring and logs

```bash
# View server logs
kubectl -n minicraft logs <minecraft-pod-name>

# Follow logs
kubectl -n minicraft logs -f <minecraft-pod-name>

# Monitor pod status
kubectl -n minicraft get pods -w

# Check resource usage
kubectl -n minicraft top pod

# Use spark profiler (via rcon)
kubectl -n minicraft exec -it <minecraft-pod-name> -- rcon-cli
/spark health
/spark tps
/spark profiler start
```

Use K9s for easier monitoring across all resources in the `minicraft` namespace.

### Common issues and troubleshooting

- **Pod CrashLoopBackOff**: Check server logs with `kubectl logs`. Common causes: insufficient memory, storage issues, mod conflicts, world corruption.
- **OOMKilled**: Increase memory limits/requests in `values.yaml` -> `resources.limits.memory`.
- **Connection refused/timeouts**:
  - Verify the pod is running and ready (`kubectl -n minicraft get pods`)
  - Check the service endpoints (`kubectl -n minicraft get endpoints`)
  - Verify the Traefik IngressRouteTCP is configured and the `minecraft` entry point exists
  - Confirm the server is listening on port 30565 (check logs for `Starting Minecraft server on *:30565`)
- **Probe failures**: If the pod is running but not ready, check `mc-monitor` connectivity. The probe runs against `127.0.0.1:30565` : if the server port differs from probes, update `minecraft.port`.
- **CronJob not executing**: Check the CronJob and associated Jobs (`kubectl -n minicraft get jobs`). Verify the ServiceAccount has correct RBAC permissions.
- **Mod issues on version change**: When changing `minecraft.version`, make sure the Modrinth mods support that version. Check pod logs for mod compatibility errors.

## References

- Code paths:
  - `niployments/services/games/minicraft/deploy.sh`
  - `niployments/services/games/minicraft/helm/minecraft/`
- Related wiki pages:
  - [[Services/Services-Index|Services Index]]
  - > TODO Longhorn Page
- Upstream documentation:
  - itzg/minecraft-server: <https://github.com/itzg/docker-minecraft-server>
  - Fabric MC: <https://fabricmc.net/>
  - Modrinth: <https://modrinth.com/>
  - mc-monitor: <https://github.com/itzg/mc-monitor>
  - Traefik IngressRouteTCP: <https://doc.traefik.io/traefik/routing/providers/kubernetes-crd/#kind-ingressroutetcp>
  - Helm: <https://helm.sh/docs/>
  - Longhorn: <https://longhorn.io/>
