# Cluster API Down: SELinux Policy Desync and Etcd Quorum Loss (2026-12-05)

| | |
|---|---|
| **Status** | Resolved |
| **Severity** | Critical |
| **Affected service** | Production RKE2 Kubernetes API (`niployments`) |
| **Environment** | Rocky Linux 9.7, RKE2 `v1.29.15+rke2r1` |

## Summary

On 2026-12-05 the production cluster became unreachable. `kubectl` and `k9s` failed to connect to the Kubernetes API: `10.10.0.4:6443` refused connections and the VIP endpoint `10.11.11.1:6443` reset TLS because HAProxy had no healthy backend.

Etcd lost quorum because `rke2-server` on `cluster2` and `cluster3`, and `rke2-agent` on `cluster4`, were crash-looping after a kernel SELinux policy went out of sync with the installed policy modules.

## Affected nodes

| Hostname | IP | Role | State during incident |
|---|---|---|---|
| `cluster1` | `10.10.0.4` | control-plane, etcd | Running, waiting for etcd quorum |
| `cluster2` | `10.10.0.5` | control-plane, etcd | `rke2-server` crash loop (`status=203/EXEC`) |
| `cluster3` | `10.10.0.6` | control-plane, etcd | `rke2-server` crash loop (`status=203/EXEC`) |
| `cluster4` | `10.10.0.7` | worker | `rke2-agent` crash loop (`status=203/EXEC`) |

## Root cause

1. Port `6443` was closed on all nodes. The RKE2 supervisor on port `9345` was reachable only on `cluster1`.
2. `cluster1` was stuck waiting for etcd and could not reach the other etcd members on port `2380`. Without two of three members, etcd had no quorum and `kube-apiserver` could not start.
3. On `cluster2`, `cluster3`, and `cluster4`, systemd failed to start RKE2 with `Failed to locate executable /usr/bin/rke2: Permission denied` (`status=203/EXEC`).
4. SELinux was `Enforcing`, and `/usr/bin/rke2` on those nodes had the wrong context (`unlabeled_t` instead of `container_runtime_exec_t`). Both `restorecon` and `chcon` failed with `Invalid argument`.
5. Relabeling the binary to `bin_t` let RKE2 start, but container creation then failed with `write /proc/self/attr/keycreate: invalid argument`, showing that the active kernel policy was missing the container policy types.

## Resolution

Run these steps on `cluster2` (`10.10.0.5`), `cluster3` (`10.10.0.6`), and `cluster4` (`10.10.0.7`):

```bash
# Rebuild and reload the SELinux policy into the kernel
sudo semodule -B

# Restore the expected context on the RKE2 binary
sudo restorecon -v /usr/bin/rke2

# Restart the RKE2 service
# On cluster2 and cluster3:
sudo systemctl restart --no-block rke2-server
# On cluster4:
sudo systemctl restart --no-block rke2-agent
```

## Verification

- `curl -sS -k --interface end0 https://10.11.11.1:6443/healthz` reached `kube-apiserver` behind the VIP and returned `401 Unauthorized`.
- `kubectl --server=https://10.10.0.4:6443 get nodes -o wide` listed all four nodes as `Ready`.
- `k9s -A` connected and listed all namespaces.

## Prevention

- Pin and coordinate OS and SELinux policy updates across all nodes. A policy module update can change the kernel policy without rebuilding the binary policy until `semodule -B` runs.
- After OS updates, verify the context of `/usr/bin/rke2` with `ls -Z` and `restorecon` before restarting RKE2.
- Keep etcd on at least three healthy control-plane nodes and monitor quorum.

## Related pages

- [[Cluster-Management|Cluster Management]]
- [[Automated-OS-Install|Automated OS Install]]
- [[Troubleshooting|Troubleshooting & PVC Recovery]]
- [[Incidents/Incidents-Index|Incident Reports]]
