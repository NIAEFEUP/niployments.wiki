# Development Cluster

The Development Cluster is a way to ease the development and test NIployments-revamp effectvely. It uses **Vagrant** to standardize the deployment of VMs across platforms and providers.

## How to run the cluster

1. Install [Vagrant](https://developer.hashicorp.com/vagrant/downloads)
2. Install a virtualization provider. You can use [Virtualbox](https://www.virtualbox.org/) (Windows/Linux/macOS) or libvirt (Linux only, but more performant than Virtualbox).
3. Edit **dev-cluster.yaml** to suit your pc configuration. You can adjust RAM for each node, the number of nodes, and networking (**important if you are using libvirt**)
4. Run the cluster with `vagrant up` (take a coffee, it can take a while for the first time). In order to stop it, you can run `vagrant halt`

You can SSH to each node in the cluster, including the router, doing `vagrant ssh cluster<n>`, being **n** the node number (So if you have 3 nodes, you can access cluster1, cluster2 and cluster3). In order to access the router you can do `vagrant ssh router`.

In order to delete the cluster you can run `vagrant destroy -f`. 

## Changing development cluster configuration

If you wish to change the default development cluster configuration, you must copy the `dev-cluster.yaml` into `local-dev-cluster.yaml` and make your changes there. 

## Network cluster topology 
Vagrant requires that eth0 on the guest VM is configured for NAT for SSH (it uses ssh, for provisioning and ease of access to the VM itself).

![network-dev-topology drawio](https://github.com/NIAEFEUP/niployments-revamp/assets/24589619/aabd0589-0142-49a2-bcf7-0ee452f0ef8e)

Right now, the router runs on _Debian 10_ and the nodes runs on _Ubuntu 22.04_ (but temporarily until we decide a suitable OS for the cluster) 

## Development

All development and customization to the development cluster is done on the **Vagrantfile** in **Ruby**
