# Games/Minecraft (MiniCraft)

## Description

MiniCraft is a Minecraft server running on the niployments Kubernetes cluster, providing a multiplayer gaming experience for the NI community. It uses the PaperMC server software (a high-performance fork of Spigot) and is configured with whitelist-enabled access control.

## Architecture and Software Structure

### How it works

- Deployed via a Helm chart in the `minicraft` namespace
- Runs a single Minecraft server pod (PaperMC version 26.1.2 for Minecraft 1.16.0)
- Uses Longhorn storage for persistent world data (`longhorn-locality-no-backup` storage class)
- Configured with:
  - Server name: "minicraft"
  - Game mode: survival
  - Message of the day: "Bem-vindos ao miNIcraft!"
  - Port: 30565
  - Online mode: false (allows offline/cracked clients)
  - Whitelist: enabled with a predefined list of players
- Resource limits: 4Gi memory limit, 2Gi memory request

### Dependencies

#### Internal dependencies

- **Longhorn Storage**: Provides persistent volume for Minecraft world data
- **Helm**: Used for deployment and management

#### External dependencies

-

## Deployment

### Prerequisites

- `kubectl` configured for target cluster
- Helm installed
- Longhorn installed and configured with `longhorn-locality-no-backup` storage class
- Sufficient resources available (at least 2Gi RAM request, 4Gi limit)

### Deploy in development

```bash
# Run the deploy script
./services/games/minicraft/deploy.sh
```

### Deploy in production

```bash
# Run the deploy script
./services/games/minicraft/deploy.sh
```

### Validate deployment

```bash
# Check namespace
kubectl get namespace minicraft

# Check Helm release
helm -n minicraft list

# Check pods
kubectl -n minicraft get pods
kubectl -n minicraft describe pod <minecraft-pod-name>

# Check logs
kubectl -n minicraft logs <minecraft-pod-name>

# Check services (to see how the server is exposed)
kubectl -n minicraft get services

# Check persistent volume claims
kubectl -n minicraft get pvc

# Check events for any scheduling issues
kubectl -n minicraft get events
```

## Usage

- Connect to the Minecraft server using 193.136.38.172:25565
- Since `onlineMode: false`, players can connect without Mojang authentication 
- Whitelist is enabled, so only players in the whitelist can join:
- Game mode: Survival

## Operations

### Monitoring and logs

- View server logs: `kubectl -n minicraft logs <minecraft-pod-name>`
- Monitor pod status: `kubectl -n minicraft get pods -w`
- Check restart counts and resource usage (CPU/Memory)
- Monitor server performance via logs (TPS, player count, etc.)
- Use K9s for easier monitori

### Whitelist management

To add a player to the whitelist, first connect to the Raspberry Pi over Tailscale, then open a shell in the Minecraft pod and run the server console command.

- Using `kubectl`:
  ```bash
  # Connect to the Raspberry Pi over Tailscale first
  kubectl -n minicraft exec -it <minecraft-pod-name> -- sh
  rcon-cli
  /whitelist add USER
  ```

- Using `k9s`:
  1. Open `k9s` and select the `minicraft` namespace.
  2. Enter the Minecraft pod and open a shell.
  3. Run `rcon-cli`.
  4. In the Minecraft admin console, run `/whitelist add USER`.

After adding the user, verify that they appear in the whitelist.

### Backups and recovery

- **World data**: Persisted in a Longhorn volume (PVC) mounted at `/data` in the container
- The volume uses the `longhorn-locality-no-backup` storage class witch dosn't have automatic backup enabled.
- For production/manual backups:
  >TODO: Add instructions for taking manual snapshots of the Longhorn volume or configuring automated backups

### Common issues and troubleshooting

- **Pod CrashLoopBackOff**: Check server logs with `kubectl logs`
  - Common causes: insufficient memory, storage issues, plugin/world corruption
- **Container killed due to OOMKilled**: Increase memory limits/resources in values.yaml
- **Connection refused/timeouts**:
  - Verify the server pod is running and ready
  - Check the service definition and endpoints
  - Verify network policies and firewalls allow traffic to port 30565
  - Confirm the server is listening on the correct port (check logs)
- **Whitelist issues**:
  - Verify the whitelist is correctly formatted in values.yaml or in the server console.

## References

- Code paths:
  - `niployments/services/games/minicraft/deploy.sh`
  - `niployments/services/games/minicraft/helm/minecraft/`
- Related wiki pages:
  - [[Services/Services-Index|Services Index]]
  - > TODO Longhorn Page
- Upstream documentation:
  - PaperMC: <https://papermc.io/>
  - Minecraft Server: <https://minecraft.net/en-us/download/server>
  - Helm: <https://helm.sh/docs/>
  - Longhorn: <https://longhorn.io/>
