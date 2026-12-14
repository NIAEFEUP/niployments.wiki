# PostgreSQL Replica Read-Only Filesystem (2026-06-09)

| | |
|---|---|
| **Status** | Resolved |
| **Severity** | High |
| **Affected service** | CloudNativePG replica pod `cnpg-cluster-7` in namespace `pg` |
| **Node** | `cluster3` |
| **Storage** | Longhorn |
| **Reported by** | Filipe Esteves |

## Summary

The PostgreSQL replica pod `cnpg-cluster-7` entered a crash loop with:

```text
open /var/lib/postgresql/data/pgdata/standby.signal: read-only file system
```

The Longhorn UI still reported the volume as Healthy, but the pod could not write to disk, so replication for that replica stopped.

<p align="center">
  <img src="../images/incidents/longhorn-volume-healthy.png" alt="Longhorn volume for cnpg-cluster-7 shown as Healthy" width="900" />
</p>

## Root cause

The Linux kernel on `cluster3` remounted the Longhorn block device (`sdi`) read-only to protect data after the EXT4 journal aborted:

```text
EXT4-fs (sdi): Remounting filesystem read-only
EXT4-fs error (device sdi) in ext4_setattr:5704: Journal has aborted
```

An aborted journal means the block device stopped responding mid-write. Likely triggers on `cluster3` were CPU starvation of the Longhorn engine pod, a brief network interruption to the other replicas, or disk I/O saturation.

These messages can be checked on the node with:

```bash
dmesg -T | grep -E -i "read-only|ext4|xfs|remount"
```

## Resolution

Deleting the pod forced Kubernetes to recreate it with a fresh volume mount:

```bash
kubectl delete pod cnpg-cluster-7 -n pg
```

The same action can be done in k9s by highlighting the pod and pressing `Ctrl-D`. The pod started and the filesystem was writable again.

## Prevention

- Increase the Longhorn engine replica timeout from 8 to 15 seconds to tolerate short network blips.
- Assign the `system-cluster-critical` priority class to Longhorn system pods so they survive resource pressure.
- Throttle CloudNativePG backup and restore bandwidth to avoid saturating disk I/O.

## Related pages

- [[Databases-and-Storage|Databases & Storage]]
- [[Cluster-Management|Cluster Management]]
- [[Troubleshooting|Troubleshooting & PVC Recovery]]
- [[Incidents/Incidents-Index|Incident Reports]]
