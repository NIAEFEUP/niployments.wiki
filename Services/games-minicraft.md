# Games/Minecraft (MiniCraft)

## Description

MiniCraft is a Minecraft server for the NI community. It runs the PaperMC server software on Kubernetes and uses a whitelist for access control.

**Scope:** production (`minicraft` namespace), with the same Helm chart usable on a development cluster.

## Architecture and Software Structure

### How it works

- **Helm chart** `services/games/minicraft/helm/minecraft`, release `minecraft`, namespace `minicraft`.
- **Deployment** `minicraft-server`: one replica using the `itzg/minecraft-server:latest` image with `TYPE=PAPER`, `VERSION=26.1.2`, survival mode, the MOTD "Bem-vindos ao miNIcraft!" and `ALLOW_FLIGHT=TRUE`.
- **Plugin**: SkinsRestorer is downloaded at startup from the upstream release URL.
- **Service** `minicraft-server`: ClusterIP on port `30565`, the server port inside the pod.
- **Traefik** `IngressRouteTCP` `minicraft-irtcp`: listens on the `minecraft` entrypoint (TCP `25565`) and forwards to service port `30565`.
- **Storage**: PVC `minicraft-data-pvc`, `6Gi`, `ReadWriteOnce`, StorageClass `longhorn-locality-no-backup`, mounted at `/data`.
- **Whitelist**: enabled, with the player list in `values.yaml`.
- **Probes**: readiness and liveness run `mc-monitor status` against `127.0.0.1:30565`.
- **Resources**: `2Gi` memory request, `4Gi` memory limit.

### Dependencies

#### Internal dependencies

- **Longhorn**: provides the world data volume.
- **Traefik**: exposes the TCP `minecraft` entrypoint on port `25565`.
- **Helm**: installs and upgrades the chart.

#### External dependencies

- **Public network access**: the cluster WAN address must accept TCP `25565`.

## Deployment

### Prerequisites

- `kubectl` configured for the target cluster.
- Helm installed.
- Longhorn installed with the `longhorn-locality-no-backup` StorageClass.
- At least `2Gi` of memory available for the pod.

### Deploy in development

```bash
cd services/games/minicraft
./deploy.sh
```

### Deploy in production

The same chart and script are used in production:

```bash
cd services/games/minicraft
./deploy.sh
```

The script runs `helm upgrade --install` and creates the namespace if needed.

### Validate deployment

```bash
kubectl get namespace minicraft
helm -n minicraft list
kubectl -n minicraft get deployment,pods,service,pvc
kubectl -n minicraft get ingressroutetcp
kubectl -n minicraft logs deploy/minicraft-server --tail=100
```

## Usage

- Connect to `193.136.38.172:25565` from a Minecraft client.
- `onlineMode: false`, so clients without Mojang authentication can join.
- The whitelist is enabled, so only listed players can join.
- Game mode is survival.

## Operations

### Monitoring and logs

```bash
kubectl -n minicraft logs deploy/minicraft-server --tail=100
kubectl -n minicraft get pods -w
```

Check restart counts and resource usage for memory pressure, and watch the logs for TPS or player count issues. k9s works well for this.

### Whitelist management

The live whitelist is set by the `WHITELIST` environment variable from `values.yaml`. To change it:

1. Edit `whitelist` in `values.yaml`.
2. Run `./deploy.sh` again.

For a one-off addition without redeploying, open a shell in the pod and use the server console:

```bash
kubectl -n minicraft exec -it deploy/minicraft-server -- rcon-cli
/whitelist add USER
```

The chart also contains a `minecraft-whitelist` ConfigMap with a shorter player list, but the Deployment does not mount it. The `WHITELIST` value is the source of truth.

### Backups and recovery

- World data is stored in the `minicraft-data-pvc` Longhorn volume at `/data`.
- The `longhorn-locality-no-backup` StorageClass does not take automatic backups.
- For manual backups, follow [[Databases-and-Storage|Databases & Storage]].

### Common issues and troubleshooting

- **CrashLoopBackOff**: check the logs. Common causes are insufficient memory, storage problems, or a corrupted world.
- **OOMKilled**: raise the memory limit in `values.yaml` and redeploy.
- **Connection refused or timeouts**: confirm the pod is ready, the Service has endpoints, the `minecraft` entrypoint is exposed on `25565`, and the firewall allows TCP `25565`.
- **Players cannot join**: confirm they are in the whitelist and that `enableWhitelist` is `true`.

## References

- Code paths:
  - `services/games/minicraft/deploy.sh`
  - `services/games/minicraft/helm/minecraft/`
- Related pages: [[Services/Services-Index|Services Index]], [[Databases-and-Storage|Databases & Storage]]
- Upstream: [PaperMC](https://papermc.io/), [Minecraft server](https://minecraft.net/en-us/download/server), [Helm](https://helm.sh/docs/), [Longhorn](https://longhorn.io/)
