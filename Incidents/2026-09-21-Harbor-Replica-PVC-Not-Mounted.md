# Harbor Replica PVC Not Mounted (2026-09-21)

| | |
|---|---|
| **Status** | Resolved |
| **Severity** | High |
| **Affected service** | Harbor Registry (`harbor-registry` deployment in `image-registry`) |
| **Storage** | Longhorn, StorageClass `longhorn-locality-no-backup`, access mode `ReadWriteOnce` |
| **Reported by** | Filipe Esteves |

## Summary

After applying Helm updates to the Harbor repository, the `harbor-registry` rollout stalled. The new pod stayed in `ContainerCreating` with a `FailedAttachVolume` warning, and registry manifest push and pull requests returned HTTP 500 with `Err: 13` (permission denied) while trying to write under `/storage/docker/registry/v2/`.

## Root cause

The deployment used a `RollingUpdate` strategy while its PVC (`harbor-registry`) uses `ReadWriteOnce`.

1. The new pod was scheduled on `cluster3` while the old pod was still running on `cluster2`, which still held the Longhorn volume.
2. The Kubernetes `attachdetach-controller` refused to attach the volume to the new pod, producing a `Multi-Attach error`.
3. The overlapping pods then tried to use the registry storage at the same time, which surfaced as filesystem `EACCES` (`Err: 13`) errors.

## Resolution

Release the volume by stopping all pods of the deployment, then start one pod again:

```bash
kubectl scale deployment harbor-registry -n image-registry --replicas=0
# wait for Longhorn to detach the volume
kubectl scale deployment harbor-registry -n image-registry --replicas=1
```

The new pod attached and mounted the PVC normally. No image data was lost, because the PVC lifecycle is independent of the pod (`persistence.resourcePolicy: keep` in the Helm values).

The same operation can be done in k9s: open `:deployments`, select `harbor-registry`, scale to 0, wait, then scale back to 1.

## Prevention

1. Set the registry update strategy to `Recreate` so old pods terminate before new ones claim the volume:

   ```yaml
   # harbor-default-values.yaml
   updateStrategy:
     type: Recreate
   ```

2. Set an explicit security context so Kubernetes fixes volume ownership on mount:

   ```yaml
   registry:
     podSecurityContext:
       fsGroup: 10000
       runAsUser: 10000
   ```

3. Review Longhorn detach timeout and the pod deletion policy for node-down cases so stale locks are released faster.
4. Long term, move registry storage to an S3-compatible backend. RWO block storage keeps Harbor at a single replica and adds downtime on every update.

## Related pages

- [[Harbor-and-Keel-CICD|Harbor & Keel CI/CD]]
- [[Databases-and-Storage|Databases & Storage]]
- [[Troubleshooting|Troubleshooting & PVC Recovery]]
- [[Incidents/Incidents-Index|Incident Reports]]
