# Cluster Management

Day-to-day operations for the production RKE2 cluster (`niployments`).

> [!NOTE]
> Looking to create a new database? See [[Databases-and-Storage|Databases & Storage]].

---

## Cluster Topology

| Hostname | IP | Role | Service |
|---|---|---|---|
| `cluster1` | `10.10.0.4` | Control plane + etcd | `rke2-server` |
| `cluster2` | `10.10.0.5` | Control plane + etcd | `rke2-server` |
| `cluster3` | `10.10.0.6` | Control plane + etcd | `rke2-server` |
| `cluster4` | `10.10.0.7` | Worker | `rke2-agent` |

- **Cluster API VIP**: `10.11.11.1:6443` (HAProxy / Keepalived on routers `10.10.0.2` and `10.10.0.3`)
- **RKE2 Supervisor port**: `9345`

---

## SSH Access to Nodes

Cluster nodes use the `ni` user and the generated `~/.ssh/new_key` key:

```sh
ssh -i ~/.ssh/new_key ni@10.10.0.4
```

---

## Kubeconfig & `kubectl` / `k9s`

To fetch the kubeconfig from a control-plane node (inside the cluster network):

```sh
export NODE_IP="10.10.0.4"
mkdir -p "$HOME/.kube"
ssh -i ~/.ssh/new_key "ni@$NODE_IP" "sudo cat /etc/rancher/rke2/rke2.yaml" \
  | yq ".clusters[0].cluster.server=\"https://$NODE_IP:6443\"" > ~/.kube/config
```

To switch the kubeconfig endpoint between a specific node and the cluster VIP:

```sh
kubectl config set-cluster default --server=https://10.11.11.1:6443
```

Common cluster checks:

```sh
kubectl get nodes -o wide
kubectl get pods -A | grep -vE 'Running|Completed'
k9s -A
```

---

## RKE2 & Etcd Health Checks

On a control-plane node (`cluster1` to `cluster3`):

```sh
sudo systemctl status rke2-server --no-pager
sudo journalctl -u rke2-server -n 60 --no-pager
sudo /var/lib/rancher/rke2/bin/crictl -r unix:///run/k3s/containerd/containerd.sock ps -a
```

On a worker node (`cluster4`):

```sh
sudo systemctl status rke2-agent --no-pager
sudo journalctl -u rke2-agent -n 60 --no-pager
```

> [!IMPORTANT]
> A 3-node etcd cluster requires at least **2 of 3** control-plane nodes running `rke2-server` to maintain quorum. If `kube-apiserver` (`6443`) is down while `9345` is open on one node, check `rke2-server` and `etcd` logs on all three control-plane nodes.
